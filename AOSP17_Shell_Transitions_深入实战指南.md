# AOSP 17 Shell Transitions 窗口转场动画深入实战指南

> 适用范围：AOSP 17 / Android 17 窗口管理与 WM Shell 学习、源码分析和系统定制开发。  
> 重点内容：Shell Transitions 架构、Core 与 Shell 通信、Transition 生命周期、TransitionInfo / Change / Leash、SurfaceControl 动画、Handler 调度、Merge、分屏案例、自定义动画以及常见故障排查。

---

## 目录

1. [学习目标与核心认识](#1-学习目标与核心认识)
2. [整体架构：WindowManager Core 与 WM Shell](#2-整体架构windowmanager-core-与-wm-shell)
3. [关键源码目录与类](#3-关键源码目录与类)
4. [Shell 如何注册 Transition Player](#4-shell-如何注册-transition-player)
5. [一次转场的完整执行链路](#5-一次转场的完整执行链路)
6. [TransitionInfo、Change、Root 与 Leash](#6-transitioninfochange-root-与-leash)
7. [Transitions 的调度、Track 与生命周期](#7-transitions-的调度track-与生命周期)
8. [DefaultTransitionHandler 如何执行动画](#8-defaulttransitionhandler-如何执行动画)
9. [StartTransaction 与 FinishTransaction](#9-starttransaction-与-finishtransaction)
10. [实战一：实现自定义 App 进入动画](#10-实战一实现自定义-app-进入动画)
11. [实战二：分屏转场的实现思路](#11-实战二分屏转场的实现思路)
12. [Transition Merge 与取消处理](#12-transition-merge-与取消处理)
13. [实战排障：卡住、黑屏、位置异常](#13-实战排障卡住黑屏位置异常)
14. [ADB、日志与 Perfetto 调试](#14-adb日志与-perfetto-调试)
15. [源码阅读路线与练习建议](#15-源码阅读路线与练习建议)
16. [核心概念速查表](#16-核心概念速查表)

---

## 1. 学习目标与核心认识

先建立一个重要认识：

**Shell Transitions 并不是简单地把原来 WindowManager 中的窗口动画搬到 SystemUI，而是把窗口状态管理、转场组织和动画执行拆分成相互协作的职责。**

在 AOSP 17 中，App 启动、退出、分屏、画中画（PiP）、自由窗口和桌面模式等场景，都可能通过 Transition 机制组织窗口变化，再由 WM Shell 中合适的 Handler 执行动画。

理解这套机制后，可以进一步分析以下问题：

- Activity 已经启动，为什么画面还没有显示？
- 一次 Transition 为什么可能包含多个 WindowContainer？
- `TransitionInfo`、`Change` 和 `Leash` 分别是什么？
- 为什么转场同时涉及 StartTransaction 和 FinishTransaction？
- Shell 如何选择 Default、Split、PiP 或 Remote Handler？
- 如何定制一个新的窗口动画？
- 为什么动画结束后会出现黑屏、窗口跳动、位置偏移或 Surface 层级异常？

### 1.1 一句话理解

- **WCT（WindowContainerTransaction）**：描述要对窗口容器执行哪些状态操作。
- **Transition**：把一组相关的窗口变化组织成一次转场。
- **TransitionInfo**：Core 整理后交给 Shell 的转场变化描述。
- **Leash**：Shell 在动画期间控制的 SurfaceControl。
- **TransitionHandler**：负责判断和执行某类转场动画的处理器。

### 1.2 最重要的职责边界

**WindowManager Core 负责窗口状态和转场事实；WM Shell 负责转场调度与视觉动画。**

例如启动 App 时：

1. Launcher 发起 Activity 启动请求。
2. ATMS / WMS 推进 Activity 和 Task 状态变化。
3. TransitionController 创建并收集本次转场涉及的容器。
4. Core 准备转场数据和 Surface 事务。
5. Shell 收到转场信息，并选择 Handler。
6. Handler 操作 Leash，执行动画。
7. 动画完成后，Shell 应用结束事务并通知 Core 完成转场。

动画通常操作 Surface 层级及其显示属性，不意味着每一帧都要让 Activity 的 View 树重新测量、布局和绘制。

---

## 2. 整体架构：WindowManager Core 与 WM Shell

### 2.1 总体架构图

```mermaid
flowchart TD
    A[App / Launcher / SystemUI] -->|启动、退出、分屏等| B[ATMS / WindowManager Core]
    B --> C[TransitionController / Transition]
    C -->|ITransitionPlayer Binder| D[WM Shell: Transitions]
    D --> E[Handler 选择与调度]
    E --> F[Default / Split / PiP / Keyguard / Remote Handler]
    F --> G[SurfaceControl.Transaction]
    G --> H[SurfaceFlinger]
    H --> I[显示设备]
```

可以把系统分成三个主要层次：

| 层次 | 代表模块 | 主要职责 |
|---|---|---|
| 应用与系统 UI | App、Launcher、SystemUI | 发起用户操作、显示系统界面 |
| WindowManager Core | ATMS、WMS、TransitionController、Transition | 管理窗口状态、收集变化、构造转场数据 |
| WM Shell | Transitions、各类 TransitionHandler | 调度转场并执行具体动画 |
| 图形系统 | SurfaceControl、SurfaceFlinger | 接收 Surface 事务、合成图层并显示 |

### 2.2 SystemUI、WM Shell 与 Shell Transitions 的关系

这几个概念容易混淆：

| 名称 | 含义 | 主要职责 |
|---|---|---|
| SystemUI | 系统 UI 应用 | 状态栏、导航栏、通知、锁屏等 |
| WM Shell | WindowManager Shell 模块 | 分屏、PiP、自由窗口、桌面模式和转场等窗口体验 |
| Shell Transitions | WM Shell 中的转场子系统 | 转场生命周期、Handler 分发、排队、合并与完成 |
| `Transitions` | Shell 中的具体调度类 | 管理 Transition 和 Handler |
| `TransitionHandler` | 动画处理接口 | 接管并执行某类 Transition |

在 AOSP 的常见集成方式中，WM Shell 是运行在 SystemUI 进程内的一组模块，并通过 ShellInit、ShellController 等机制初始化。它不是一个与 SystemUI 并列的独立 Framework 系统服务。

厂商分支可能改变进程组织、初始化或依赖注入方式，分析设备源码时应以实际分支为准。

### 2.3 Core 与 Shell 的通信边界

Core 与 Shell 的关键通信接口是 `ITransitionPlayer`。从概念上看，主要有两类通知：

- `requestStartTransition(...)`：告知 Shell 有转场请求，Shell 可以根据 Request 判断是否由某个 Handler 优先接管。
- `onTransitionReady(...)`：Core 已经整理好本次转场数据，通知 Shell 可以进入动画调度阶段。

这两个回调的作用不同，不能混为一谈。

---

## 3. 关键源码目录与类

### 3.1 Framework 公共接口

```text
frameworks/base/core/java/android/window/
├── WindowOrganizer.java
├── ITransitionPlayer.aidl
├── TransitionInfo.java
├── TransitionRequestInfo.java
├── WindowContainerTransaction.java
└── RemoteTransition.java
```

主要用途：

- `WindowOrganizer`：Shell 与 WindowManager Core 交互的客户端入口。
- `ITransitionPlayer`：Core 回调 Shell 的 Binder 接口。
- `TransitionInfo`：描述本次转场中各个容器的变化。
- `TransitionRequestInfo`：描述转场请求的初始上下文。
- `WindowContainerTransaction`：窗口容器操作集合。
- `RemoteTransition`：描述远程转场相关信息。

### 3.2 system_server：WindowManager Core

```text
frameworks/base/services/core/java/com/android/server/wm/
├── WindowOrganizerController.java
├── TransitionController.java
├── Transition.java
└── TransitionTracer.java
```

主要职责：

- `WindowOrganizerController`：WindowOrganizer 的系统服务端，实现注册 Player、执行 WCT 等入口。
- `TransitionController`：管理 Transition 创建、收集、请求和完成。
- `Transition`：表示一次具体转场，收集参与者并生成转场数据。
- `TransitionTracer`：转场追踪和调试支持。

### 3.3 WM Shell

```text
frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/
├── transition/
│   ├── Transitions.java
│   ├── DefaultTransitionHandler.java
│   ├── DefaultSurfaceAnimator.java
│   ├── RemoteTransitionHandler.java
│   └── ...
├── splitscreen/
│   ├── StageCoordinator.java
│   └── SplitScreenController.java
└── pip/
```

重点理解：

- `Transitions.java`：Shell 转场调度中心。
- `DefaultTransitionHandler.java`：默认窗口动画处理器。
- `DefaultSurfaceAnimator.java`：将动画进度转成 Surface 属性变化。
- `RemoteTransitionHandler.java`：处理远程转场。
- `StageCoordinator.java`：组织分屏 Stage、Task 和相关状态变化。

---

## 4. Shell 如何注册 Transition Player

Shell 必须先向 WindowManager Core 注册 Player，Core 才能在需要时回调 Shell。

### 4.1 初始化入口

在 `Transitions` 中可以关注以下成员：

```java
private final WindowOrganizer mOrganizer;
private final TransitionPlayerImpl mPlayerImpl;
private final DefaultTransitionHandler mDefaultTransitionHandler;
private final RemoteTransitionHandler mRemoteTransitionHandler;
```

构造过程中会准备 Player 和各类 Handler，并通过 `ShellInit.addInitCallback(...)` 注册初始化回调。

简化理解：

```java
private void onInit() {
    // 在需要 Shell Transitions 的配置下共享事务队列
    mOrganizer.shareTransactionQueue();

    // 注册 Shell Transition Player
    mOrganizer.registerTransitionPlayer(mPlayerImpl);
}
```

> 注意：以上为说明初始化意图的简化片段。具体条件判断、初始化顺序和字段组织，应以目标 Android 17 分支中的 `Transitions.onInit()` 为准。

### 4.2 为什么需要共享 Transaction Queue

WM Core 和 WM Shell 都可能需要对转场涉及的 Surface 进行事务操作。共享事务队列有助于协调双方 Transaction 的提交时序，减少相互独立提交造成的状态竞争。

应结合当前分支中的 `WindowOrganizer.shareTransactionQueue()` 和 Surface transaction apply token 实现阅读，不要把它简单理解为“两个模块共用同一个 Java Transaction 对象”。

### 4.3 注册 Player 的 Binder 调用链

```text
WM Shell
  |
  | WindowOrganizer.registerTransitionPlayer(player)
  v
WindowOrganizer
  |
  | Binder IPC
  v
WindowOrganizerController
  |
  v
TransitionController
  |
  v
保存 / 更新 Transition Player
```

`WindowOrganizer` 中的调用形态可以概括为：

```java
public void registerTransitionPlayer(ITransitionPlayer player) {
    getWindowOrganizerController()
            .registerTransitionPlayer(player);
}
```

注册成功后，system_server 就持有能够回调 Shell 的 Player 接口。

---

## 5. 一次转场的完整执行链路

以用户从 Launcher 点击图标启动 App 为例。这里聚焦转场链路，不展开 Activity 启动的全部细节。

### 5.1 Core 创建 Transition 并开始收集

Core 可以通过 TransitionController 创建一次 Transition。概念上类似：

```java
Transition transition =
        createTransition(TRANSIT_OPEN, flags);
```

随后进入收集阶段。Core 在相关窗口操作发生时，将对应的 WindowContainer 纳入本次 Transition 的参与者集合。

概念流程：

```text
TransitionController
        |
        | createTransition()
        v
new Transition(...)
        |
        v
进入 Collecting 阶段
        |
        v
收集 Task / Activity / Display 等变化参与者
```

一个 Transition 不一定只包含一个 Activity。它可能同时包含前台窗口退出、新窗口进入、Task Bounds 变化、父子容器关系变化等多个 Change。

### 5.2 Request 阶段：通知 Shell 有转场请求

Core 需要 Shell 参与时，可以通过 TransitionController 的请求流程，构造 `TransitionRequestInfo` 并调用 Player 的 `requestStartTransition(...)`。

示意代码：

```java
TransitionRequestInfo request = ...;

mTransitionPlayer.requestStartTransition(
        transition.getToken(),
        request);
```

`TransitionRequestInfo` 主要提供请求上下文，例如：

- 转场类型；
- 启动相关 Task 信息；
- 是否关联 RemoteTransition；
- 是否包含 DisplayChange 等特殊上下文。

此时 Shell 收到的主要是“这次请求是什么”，还不是完整的 Change 列表和最终动画数据。

### 5.3 Shell 收到 Request

`Transitions` 中有实现 `ITransitionPlayer.Stub` 的内部 Player。Binder 回调通常会切换到 Shell 主执行器，再进入 Shell 的转场调度逻辑。

伪代码：

```java
private class TransitionPlayerImpl extends ITransitionPlayer.Stub {
    @Override
    public void requestStartTransition(
            IBinder token,
            TransitionRequestInfo request) {
        mMainExecutor.execute(() ->
                Transitions.this.requestStartTransition(
                        token, request));
    }
}
```

此处需要区分两个接口：

- `handleRequest()`：Handler 判断是否愿意接管请求，可返回额外 WCT。
- `startAnimation()`：拿到 Ready 阶段数据后，真正开始动画。

### 5.4 Handler 的 Request 认领机制

`TransitionHandler` 具有 `handleRequest(...)` 方法。Shell 会按 Handler 调度优先级尝试调用它。

典型签名：

```java
WindowContainerTransaction handleRequest(
        IBinder transition,
        TransitionRequestInfo request);
```

返回值含义：

- 返回 `null`：当前 Handler 不在 Request 阶段认领本次转场，后续仍可能参与 Ready 阶段的普通动画分发。
- 返回非 `null` 的 WCT：当前 Handler 表示愿意接管该请求，并可以附带需要 Core 执行的窗口操作。

Shell 会记录被选中的 Handler，使它在后续正式执行阶段获得优先处理机会。

**`handleRequest()` 不等于 `startAnimation()`。** 前者偏向请求判断和操作准备，后者才是动画执行入口。

### 5.5 Core 完成收集并进入 Ready

当本次转场所需的同步条件满足后，Core 会进入 Transition 的事务就绪处理。应重点跟踪：

```text
TransitionController
    |
    v
Transition
    |
    v
onTransactionReady(...)
    |
    +--> 计算参与动画的目标
    |
    +--> 生成 TransitionInfo / Change
    |
    +--> 构建 FinishTransaction
    |
    v
ITransitionPlayer.onTransitionReady(...)
```

关键工作包括：

1. 依据收集到的参与者和变化计算最终动画目标。
2. 生成 `TransitionInfo`，将 Core 中的窗口状态变化描述给 Shell。
3. 准备动画开始需要的 Surface transaction。
4. 构建转场完成后用于恢复最终 Surface 层级与属性的 FinishTransaction。
5. 通过 `ITransitionPlayer.onTransitionReady(...)` 通知 Shell。

`onTransitionReady()` 才是 Shell 拿到完整转场数据、进入动画调度阶段的关键边界。

### 5.6 Request 与 Ready 的区别

| 阶段 | 主要接口 | 主要信息 | 解决的问题 |
|---|---|---|---|
| Request | `requestStartTransition()` | `TransitionRequestInfo` | 这是什么转场？哪个 Handler 可能负责？ |
| Ready | `onTransitionReady()` | `TransitionInfo` 和事务 | 具体有哪些窗口变化？现在如何执行动画？ |

完整调用链简图：

```mermaid
sequenceDiagram
    participant App as App / Launcher
    participant Core as system_server: TransitionController
    participant Player as ITransitionPlayer
    participant Shell as WM Shell: Transitions
    participant Handler as TransitionHandler

    App->>Core: 发起窗口操作
    Core->>Core: 创建 Transition / 收集参与者
    Core->>Player: requestStartTransition(token, request)
    Player->>Shell: Request 回调
    Shell->>Handler: handleRequest()
    Core->>Core: 等待收集与同步条件满足
    Core->>Player: onTransitionReady(token, info, startT, finishT)
    Player->>Shell: Ready 回调
    Shell->>Handler: startAnimation()
    Handler->>Handler: 操作 Leash / Surface
    Handler->>Shell: finishCallback()
    Shell->>Core: finishTransition()
```

---

## 6. TransitionInfo、Change、Root 与 Leash

`TransitionInfo` 是 Shell 动画开发最核心的数据结构之一。可以把它理解为：Core 将一次转场中各个 WindowContainer 的变化整理成一份可供 Shell 使用的数据描述。

### 6.1 TransitionInfo 的常用读取接口

```java
info.getType();
info.getFlags();
info.getChanges();
info.getRootCount();
info.getRoot(index);
```

其中：

- `getType()`：本次转场的全局类型。
- `getFlags()`：本次转场的附加标志。
- `getChanges()`：本次转场所包含的容器变化列表。
- `getRootCount()` / `getRoot(index)`：本次转场的根层级信息。

### 6.2 TransitionInfo.Change

一个 Change 描述某个 WindowContainer 在本次转场中的变化。下面列出常见字段的概念含义，具体字段可见目标分支的 `TransitionInfo.java`：

| 字段 / getter | 含义 | 常见用途 |
|---|---|---|
| `getContainer()` | 对应的 WindowContainer Token | 确认动画对象 |
| `getParent()` | 变化后的父容器 | 分析容器关系 |
| `getLeash()` | 动画控制用 SurfaceControl | 实际执行动画 |
| `getMode()` | 本 Change 的变化模式 | 判断 OPEN / CLOSE / CHANGE 等 |
| `getFlags()` | Change 的附加属性 | 判断特殊场景 |
| `getStartAbsBounds()` | 转场前绝对 Bounds | 计算动画起点 |
| `getEndAbsBounds()` | 转场后绝对 Bounds | 计算动画终点 |
| `getEndRelOffset()` | 结束状态相对偏移 | 计算局部位置 |
| `getTaskInfo()` | 相关 Task 信息（若有） | 获取 Task / Activity / windowingMode 上下文 |

注意：表格中的字段名用于帮助定位；实际开发应通过目标分支的公开 getter 访问，不要假定所有内部字段都可以直接读取。

### 6.3 Transition Type 与 Change Mode 不是一个概念

常见 Change Mode 包括：

```java
TRANSIT_NONE
TRANSIT_OPEN
TRANSIT_CLOSE
TRANSIT_TO_FRONT
TRANSIT_TO_BACK
TRANSIT_CHANGE
```

需要严格区分：

- `info.getType()`：描述整个 Transition 的类型。
- `change.getMode()`：描述某个 Change 自身的变化类型。

例如，一次全局 OPEN 转场中，可能同时出现：

```text
Change A：OPEN       新窗口进入
Change B：CLOSE      原窗口退出
Change C：CHANGE     现有窗口发生 Bounds / 状态变化
```

因此，不应该只根据全局 `info.getType()` 就对所有 Change 使用同一种动画。

### 6.4 Root Leash 与 Change Leash

**Root Leash**：通过 `info.getRoot(index)` 获取的转场根节点 Leash，用于组织参与转场的 Surface 层级。

**Change Leash**：通过 `change.getLeash()` 获取的具体变化目标的动画控制对象。

概念层级：

```text
Transition Root Leash
    |
    +-- Task A Leash
    |      |
    |      +-- Activity A1 Surface
    |      +-- Activity A2 Surface
    |
    +-- Task B Leash
           |
           +-- Activity B Surface
```

为什么不直接逐帧修改 Activity 原始 Surface？

因为 Shell 需要一个可控的动画层级，可以在转场期间调整：

- Position / Matrix；
- Alpha；
- Crop；
- Layer；
- CornerRadius / Shadow；
- Parent / Reparent 关系。

动画完成后，再通过结束事务恢复窗口正常的 Surface 层级和最终状态。

### 6.5 为什么需要 `TransitionInfo.isIndependent()`

假设层级为：

```text
Task A
  ├── Activity A1
  └── Activity A2
```

如果 Task A 作为整体执行缩放动画，其子 Activity 已经会跟随父容器运动。如果再对 A1、A2 各自执行同样的缩放，变换可能叠加，造成位置和缩放错误。

因此 Handler 通常需要检查：

```java
if (!TransitionInfo.isIndependent(change, info)) {
    continue;
}
```

它用于判断 Change 是否适合作为独立动画目标。自定义 Handler 时，不应无条件遍历所有 Change 并逐个执行动画。

---

## 7. Transitions 的调度、Track 与生命周期

Core 将 Ready 数据交给 Shell 后，真正的调度中心是 `Transitions.java`。

### 7.1 需要重点阅读的方法

```text
onTransitionReady()
dispatchReady()
processReadyQueue()
playTransition()
dispatchTransition()
onFinish()
```

它们共同负责 Ready 接收、排队、Handler 选择、动画启动和完成收尾。

### 7.2 ActiveTransition

`Transitions` 内部会维护代表活动转场的对象。不同分支字段可能略有差异，常见信息包括：

| 字段概念 | 作用 |
|---|---|
| Token | 唯一标识一次 Transition |
| Handler | 当前负责处理本次动画的 Handler |
| TransitionInfo | 本次转场数据 |
| StartTransaction | 动画开始前应用的 Surface 事务 |
| FinishTransaction | 动画结束后应用的 Surface 事务 |
| Merged transitions | 已合并到当前活动转场的其他转场 |

调试时不能只看 Animator，还要关注 ActiveTransition 当前处于什么调度状态、被哪个 Handler 接管、持有哪一组事务。

### 7.3 生命周期概念

可以先用以下阶段理解 Shell 的调度过程：

```text
PENDING -> READY -> ACTIVE -> FINISHED
                \-> MERGED
```

- **PENDING**：Core 已创建转场，Shell 可能已收到 Request，但还未拿到可播放的 Ready 数据。
- **READY**：Shell 已收到 `TransitionInfo` 和相关事务。
- **ACTIVE**：转场由某个 Handler 正式执行。
- **MERGED**：转场被并入另一个正在处理的转场。
- **FINISHED**：转场动画和收尾完成。
- **ABORTED / CONSUMED**：转场被取消或被消费，需要进行相应清理。

具体状态表示和实现细节应以 `Transitions.java` 当前分支为准。

### 7.4 Handler 的选择机制

常见调度思路如下：

1. 如果 Request 阶段已由特定 Handler 认领，Ready 后优先交给该 Handler。
2. 否则进入普通 Handler 分发流程。
3. Shell 按注册列表的优先级尝试调用 `startAnimation()`。
4. Handler 返回 `true` 表示接管；返回 `false` 表示不处理，继续尝试其他 Handler。

示意代码：

```java
for (int i = mHandlers.size() - 1; i >= 0; --i) {
    TransitionHandler handler = mHandlers.get(i);
    boolean consumed = handler.startAnimation(...);
    if (consumed) {
        return handler;
    }
}
```

**注册顺序会影响分发优先级。** 如果自定义 Handler 需要优先于默认 Handler，应先确认目标分支 `addHandler()` 和 `dispatchTransition()` 的遍历方向，再决定注册位置。

### 7.5 Track 与多个 Transition 并发

Shell 并不是全局只能执行一个窗口动画。调度机制会使用 Track 等结构来管理可能并行或相互冲突的 Transition。

可以把 Track 理解为动画调度轨道：

- 同一 Track 上的转场需要按调度规则避免冲突。
- 已经有 ActiveTransition 时，新 Ready 转场可能排队或尝试 Merge。
- 不同 Track 在满足条件时可以同时执行。
- 涉及多个轨道或共享窗口资源的转场，可能需要同步处理。

例如快速切换 App：

```text
A：桌面 -> App A
B：App A -> App B
C：App B -> App C
```

如果 A 尚未结束，B 又 Ready，Shell 需要判断能否合并、是否等待，以及如何防止多个动画同时竞争同一组 Surface。

---

## 8. DefaultTransitionHandler 如何执行动画

### 8.1 入口与参数

重点源码：

```text
frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/transition/DefaultTransitionHandler.java
```

核心入口形态：

```java
boolean startAnimation(
        IBinder transition,
        TransitionInfo info,
        SurfaceControl.Transaction startTransaction,
        SurfaceControl.Transaction finishTransaction,
        Transitions.TransitionFinishCallback finishCallback);
```

参数含义：

| 参数 | 含义 |
|---|---|
| `transition` | 本次转场 Token |
| `info` | 转场窗口变化描述 |
| `startTransaction` | 动画开始前应用的 Surface 事务 |
| `finishTransaction` | 动画结束后恢复最终 Surface 状态的事务 |
| `finishCallback` | 通知 Transitions 动画处理完成 |

这两个 Transaction 是 Core / 转场流程准备后传入的，不应把它们理解为 Handler 任意创建的两个普通事务。

### 8.2 并非每次 Transition 都需要动画

某些转场属于无动画、只改变顺序或带特殊不可见标志的情况。Handler 可能直接应用 Start / Finish Transaction 并完成回调，而不是创建 Animator。

所以“Transition 已经发生”不等于“屏幕一定播放了视觉动画”。

### 8.3 遍历 Change 并加载 Animation

典型思路：

```java
for (int i = info.getChanges().size() - 1; i >= 0; --i) {
    TransitionInfo.Change change = info.getChanges().get(i);

    if (!TransitionInfo.isIndependent(change, info)) {
        continue;
    }

    Animation animation = loadAnimation(
            /* type, info, change, options 等上下文 */);

    // 为该 Change 创建 Surface 动画
}
```

`loadAnimation()` 会根据多种条件选择动画，例如：

- 全局 Transition Type；
- Change Mode；
- Activity 进入还是退出；
- Wallpaper 是否参与；
- Task / WindowingMode；
- 是否有自定义 AnimationOptions；
- 是否属于特殊锁屏、旋转或其他场景。

因此不能将 `TRANSIT_OPEN` 简化理解为“所有窗口都播放同一个进入动画”。

### 8.4 DefaultSurfaceAnimator 与逐帧 Surface 更新

重点源码：

```text
DefaultSurfaceAnimator.java
```

它负责将动画进度转成 SurfaceControl 属性更新。概念流程：

```text
ValueAnimator / Choreographer
        |
        v
计算动画进度 fraction
        |
        v
计算 Transformation / Matrix / Alpha
        |
        v
SurfaceControl.Transaction
        |
        +--> setMatrix()
        +--> setAlpha()
        +--> setPosition()
        +--> setCrop() / setWindowCrop()
        +--> 其他 Surface 属性
        |
        v
apply()
        |
        v
SurfaceFlinger
```

简化示例：

```java
animator.addUpdateListener(animation -> {
    float fraction = animation.getAnimatedFraction();
    float scale = startScale + (1f - startScale) * fraction;

    transaction.setMatrix(
            leash,
            scale, 0f,
            0f, scale);

    transaction.setAlpha(leash, fraction);
    transaction.apply();
});
```

真实实现还需要考虑 Vsync / FrameTimeline、事务复用、坐标系、动画位置、Crop、圆角、阴影和线程执行器等因素。

### 8.5 Shell 动画不是每帧重新绘制 Activity

普通 Surface 动画的关键是修改 Surface 的变换属性，而不是每一帧都触发 Activity 完整的 View 测量、布局和绘制。

例如 App 从小窗口放大到全屏时，Shell 可以在动画期间改变其 Leash 的 Matrix、Position、Alpha 和 Crop，让 SurfaceFlinger 按更新后的图层属性合成画面。

这不代表 App 永远不需要绘制新内容：窗口尺寸变化、配置变化或内容更新仍可能导致 App 自身重新布局和绘制；这里只是在解释转场动画逐帧更新的主要路径。

---

## 9. StartTransaction 与 FinishTransaction

这是理解窗口转场能否正确收尾的关键。

### 9.1 三个阶段

```text
StartTransaction
      |
      v
动画运行期间：Handler 控制 Leash
      |
      v
FinishTransaction
```

- **StartTransaction**：建立 Core 为动画准备的起始 Surface 状态。
- **动画过程**：Shell 在 Leash 上执行逐帧变换。
- **FinishTransaction**：恢复最终窗口层级和目标 Surface 状态。

### 9.2 为什么需要 FinishTransaction

转场期间 Shell 可能临时调整：

- Leash 的 Parent；
- Position / Matrix；
- Alpha；
- Layer；
- Crop；
- CornerRadius / Shadow 等。

动画结束之后必须恢复正常窗口 Surface 层级，否则下一次窗口操作可能在错误的父子层级或属性基础上继续执行。

Core 构建 FinishTransaction 时，可能涉及以下类型的恢复操作（仅为概念示意，具体以当前分支实现为准）：

```java
transaction.reparent(targetLeash, originalParent);
transaction.setLayer(targetLeash, finalLayer);
transaction.setAlpha(targetLeash, 1f);
transaction.setCornerRadius(targetLeash, 0f);
transaction.setShadowRadius(targetLeash, 0f);
```

因此：

**动画结束不只是把 Matrix 恢复到单位矩阵，还需要让 Core 规定的窗口 Surface 层级、位置和最终属性得到正确落实。**

### 9.3 正常结束回调

Default Handler 在所有相关 Animator 完成后，通知 Shell 的 `Transitions`。Shell 随后应用完成事务，并通过 WindowOrganizer / Binder 通知 Core 完成 Transition。

概念链路：

```text
DefaultTransitionHandler
       |
       | 所有动画结束
       v
finishCallback
       |
       v
Transitions.onFinish()
       |
       +--> 应用 FinishTransaction
       |
       v
WindowOrganizer.finishTransition()
       |
       | Binder
       v
WindowOrganizerController
       |
       v
TransitionController.finishTransition()
```

不要在自定义 Handler 尚未正确停止动画、尚未完成清理时提前调用完成回调。

---

## 10. 实战一：实现自定义 App 进入动画

目标：App 进入时从约 0.85 倍缩放、透明状态逐渐过渡到最终全屏状态。这里演示如何接入 WM Shell，而不是修改 App 的 View 动画。

### 10.1 实现方案

```text
Transitions
    |
    v
MyAppTransitionHandler
    |
    v
筛选感兴趣的 TransitionInfo.Change
    |
    v
获取 change.getLeash()
    |
    v
应用起始状态
    |
    v
ValueAnimator 更新 Matrix / Alpha / Position
    |
    v
全部动画结束
    |
    v
finishCallback
```

### 10.2 Handler 的基本骨架

```java
public class MyAppTransitionHandler
        implements Transitions.TransitionHandler {

    @Override
    public WindowContainerTransaction handleRequest(
            IBinder transition,
            TransitionRequestInfo request) {
        // 不在 Request 阶段认领时返回 null。
        return null;
    }

    @Override
    public boolean startAnimation(
            IBinder transition,
            TransitionInfo info,
            SurfaceControl.Transaction startT,
            SurfaceControl.Transaction finishT,
            Transitions.TransitionFinishCallback finishCallback) {
        // 检查本 Handler 是否支持本次转场。
        // 支持并接管时返回 true；不支持时返回 false。
        return false;
    }

    @Override
    public void mergeAnimation(
            IBinder transition,
            TransitionInfo info,
            SurfaceControl.Transaction transaction,
            IBinder mergeTarget,
            Transitions.TransitionFinishCallback finishCallback) {
        // 根据业务决定如何合并；不能简单忽略。
    }

    @Override
    public void onTransitionConsumed(
            IBinder transition,
            boolean aborted,
            SurfaceControl.Transaction finishT) {
        // 取消或被合并时停止 Animator、清理状态。
    }
}
```

> 说明：这是接口结构示意。目标 Android 17 分支中 `TransitionHandler` 的方法签名、默认方法和依赖注入方式应以本地源码为准。

### 10.3 注册 Handler

需要在 WM Shell 的依赖注入和初始化流程中获取 `Transitions` 实例，并注册自定义 Handler。概念上：

```java
shellInit.addInitCallback(() -> {
    transitions.addHandler(myAppTransitionHandler);
}, myAppTransitionHandler);
```

需要注意 `mHandlers` 的遍历方向。若分发从列表尾部向前遍历，则后注册的 Handler 往往拥有更高的尝试优先级。必须以目标分支的 `addHandler()` 与 `dispatchTransition()` 实际实现为准。

### 10.4 动画目标筛选

示例筛选条件：

- 全局 Transition 类型为 OPEN；
- Change Mode 为 OPEN；
- Change 是独立动画目标；
- Change 对应普通 Task；
- Leash 有效。

```java
if (info.getType() != WindowManager.TRANSIT_OPEN) {
    return false;
}

ArrayList<TransitionInfo.Change> targets = new ArrayList<>();

for (TransitionInfo.Change change : info.getChanges()) {
    if (change.getMode() != WindowManager.TRANSIT_OPEN) {
        continue;
    }
    if (!TransitionInfo.isIndependent(change, info)) {
        continue;
    }
    if (change.getTaskInfo() == null) {
        continue;
    }
    if (change.getLeash() == null || !change.getLeash().isValid()) {
        continue;
    }
    targets.add(change);
}

if (targets.isEmpty()) {
    return false;
}
```

这只是简单筛选示例。产品代码还要过滤不希望自定义的窗口类型、特殊 Task、桌面/分屏场景、透明窗口、锁屏和远程转场等情况。

### 10.5 缩放与 Alpha 动画的数学模型

设最终窗口大小为 `W × H`，以窗口中心为缩放锚点：

\[
C_x = \frac{W}{2}, \qquad C_y = \frac{H}{2}
\]

初始缩放比例：

\[
S_0 = 0.85
\]

动画过程：

\[
S(t) = S_0 + (1-S_0)f(t)
\]

其中 `t` 为归一化时间，范围为 0 到 1。一个简单的 Ease-Out 插值函数为：

\[
f(t) = 1-(1-t)^3
\]

逐帧将 `S(t)` 应用到 Leash Matrix，并同步更新 Alpha。

### 10.6 简化动画代码示例

下面只展示动画算法，不是可直接合入产品分支的完整实现：

```java
// 假设 leash、transaction、finishCallback 已经准备好。
final float startScale = 0.85f;
final ValueAnimator animator = ValueAnimator.ofFloat(0f, 1f);
animator.setDuration(300);

animator.addUpdateListener(a -> {
    float fraction = a.getAnimatedFraction();
    float scale = startScale + (1f - startScale) * fraction;

    transaction.setAlpha(leash, fraction);
    transaction.setMatrix(
            leash,
            scale, 0f,
            0f, scale);
    transaction.apply();
});

animator.addListener(new AnimatorListenerAdapter() {
    @Override
    public void onAnimationEnd(Animator animation) {
        // 不应自行破坏 Core 提供的最终层级恢复事务。
        // 完成清理后通知 Transitions。
        finishCallback.onTransitionFinished(null);
    }
});

animator.start();
```

### 10.7 合入产品分支前必须补齐的事项

1. **坐标和锚点**：矩阵缩放默认不等于围绕窗口中心缩放，需要结合 Root Offset、目标 Bounds 和 Position 进行坐标换算。
2. **事务管理**：优先遵循 Shell 现有的 TransactionPool、TransactionQueue 和 Executor 设计，避免频繁创建 Native Transaction。
3. **线程约束**：动画创建、更新和清理必须符合对应 Shell Executor / 主线程的要求。
4. **取消处理**：在 `onTransitionConsumed()` 中停止 Animator，避免继续访问失效 Leash。
5. **Merge 处理**：处理新 Transition 合并到当前动画的情况。
6. **完成回调**：确保每次被接管的 Transition 恰好完成一次，不遗漏、不重复。
7. **最终状态恢复**：正确应用 Core 提供的 FinishTransaction，不要只把 Alpha 和 Matrix 设回默认值。
8. **复杂窗口场景**：覆盖透明窗口、旋转、Insets、分屏、Freeform、锁屏以及多显示屏等情况。

---

## 11. 实战二：分屏转场的实现思路

分屏是理解 WCT 与 Shell Transition 配合的典型案例，尤其适合平板和折叠屏定制开发。

### 11.1 核心源码

```text
frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/
├── StageCoordinator.java
└── SplitScreenController.java
```

分屏不是简单地把两个 Activity 的宽度各改成一半。它通常涉及：

- 创建或激活 MainStage；
- 创建或激活 SideStage；
- 将 Task 放入相应 Stage；
- 设置 Stage RootTask Bounds；
- 配置 Divider 位置；
- 调整相关窗口模式和容器状态；
- 将这些变化纳入同一次 Transition。

### 11.2 WCT 表达窗口状态变化

概念示例：

```java
WindowContainerTransaction wct =
        new WindowContainerTransaction();

wct.reparent(taskToken, sideStageToken, true);
wct.setBounds(mainStageToken, mainBounds);
wct.setBounds(sideStageToken, sideBounds);
```

这段只是说明 WCT 的表达能力，实际分屏流程会根据入口、Stage 状态和目标 Task 构造更完整的 WCT。

**WCT 是窗口操作指令集合，不是动画本身。**

### 11.3 Shell 主动发起 Transition

对于由 Shell 主导的窗口操作，可以通过 `Transitions.startTransition(...)` 将 WCT 与指定 Handler 关联起来。概念上：

```java
IBinder token = transitions.startTransition(
        transitionType,
        wct,
        handler);
```

这与 Core 主动发起请求的路径有所区别：

| 发起方 | 常见入口 | 典型业务 |
|---|---|---|
| Core | `requestStartTransition()` 等 | Activity 启动、窗口关闭、系统状态变化 |
| Shell | `startTransition()` | 分屏、PiP 或其他由 Shell 主导的窗口操作 |

具体由谁发起，取决于业务入口和当前分支实现，不应只根据场景名称机械判断。

### 11.4 为什么分屏需要专门的动画逻辑

进入分屏可能同时发生：

```text
App A：全屏 -> 分屏 Bounds
App B：新进入 SideStage
Divider：出现并移动到目标位置
MainStage / SideStage：RootTask 状态变化
```

如果只对 App B 执行普通 OPEN 动画，而没有协调 App A、Divider 和 Stage Bounds，就可能出现：

- 两个窗口不同步；
- Divider 与窗口边界不一致；
- 动画中间出现黑边；
- 动画结束后窗口 Bounds 跳变；
- Surface 最终位置与 WMS 计算结果不一致。

因此应将 `StageCoordinator`、WCT、Transition Handler 和 Surface 动画作为一个完整业务链路分析。

### 11.5 折叠屏场景的关注点

折叠屏展开和折叠可能涉及 Display / Configuration / Task Bounds 等多层变化。分析时重点观察：

- DisplayChange 及屏幕旋转信息；
- `TRANSIT_CHANGE` 相关 Change；
- Start / End Bounds；
- WindowingMode；
- Root Leash 与 Change Leash 的偏移关系；
- 最终 WMS Bounds 与动画结束 Surface 状态是否一致。

这类问题常见症状是窗口动画结束瞬间跳动、内容被裁剪、窗口位置偏移或尺寸不匹配。

---

## 12. Transition Merge 与取消处理

### 12.1 为什么需要 Merge

假设当前正在执行：

```text
Transition A：桌面 -> App A
```

此时又发生：

```text
Transition B：App A -> App B
```

Shell 需要判断 B 应该等待 A 完成，还是能安全地合并到 A。合理合并可以减少排队和视觉断层，但不能把所有转场简单拼接起来。

### 12.2 `mergeAnimation()`

Handler 可以实现类似接口：

```java
void mergeAnimation(
        IBinder transition,
        TransitionInfo info,
        SurfaceControl.Transaction transaction,
        IBinder mergeTarget,
        Transitions.TransitionFinishCallback finishCallback);
```

参数含义：

| 参数 | 含义 |
|---|---|
| `transition` | 新到来的 Transition |
| `info` | 新 Transition 的变化信息 |
| `transaction` | 新 Transition 相关的 Surface 事务 |
| `mergeTarget` | 希望合并到的活动 Transition |
| `finishCallback` | 通知调度器该合并转场已被处理 |

是否可以合并，取决于 Handler 对窗口目标和 Surface 冲突的判断。

需要考虑：

- 新旧 Change 是否影响同一个 Task / Leash；
- Bounds 是否冲突；
- 父子 Surface 层级是否正在被调整；
- FinishTransaction 是否需要协调；
- 当前 Animator 是否要结束、重定向或继续运行；
- 合并后的完成回调由谁管理。

### 12.3 不要把 Merge 理解成简单追加 Animator

Merge 不是无条件把新 Animator 加到旧 Animator 列表。错误合并可能导致旧动画与新窗口目标冲突，甚至让一个 Leash 被两个逻辑同时控制。

某些默认动画路径会选择结束或快速完成已有动画，再推进后续 Transition；更复杂的 Handler 则可能实现专门的状态合并策略。应直接查看当前 Android 17 分支对应 Handler 的实现。

### 12.4 `onTransitionConsumed()` 的作用

当一个已经被 Handler 接管的 Transition 被取消或被合并时，Handler 需要收到消费通知并清理资源。

典型需要清理的内容：

- 停止相关 Animator；
- 清理按 Token 保存的动画状态；
- 停止后续 Surface 更新；
- 处理 Leash 有效性；
- 避免重复调用完成回调。

建议自定义 Handler 维护类似结构：

```java
Map<IBinder, ArrayList<Animator>> mAnimations;
```

并保证正常结束、取消和合并都能正确释放对应状态。

**调用 TransitionFinishCallback 之后，不应再继续修改本次转场的 Surface。**

---

## 13. 实战排障：卡住、黑屏、位置异常

### 13.1 App 已启动但窗口一直没有显示

先确认卡在哪个阶段：

| 现象 | 优先检查 |
|---|---|
| 一直 PENDING | Core 是否创建 Transition；Request 是否正确；参与者收集是否开始 |
| 一直没有 READY | Transition 收集是否完成；同步条件是否满足；相关 Sync 是否回调 |
| 已 READY，但没有 ACTIVE | Ready Queue、Track 是否被阻塞；Handler 是否接管 |
| ACTIVE 但画面不动 | Animator 是否启动；Leash 是否有效；事务是否 apply |
| 动画结束但窗口未恢复 | FinishCallback、FinishTransaction、Core finish 路径 |
| 转场完成但画面异常 | WCT 最终状态、Bounds、Parent / Reparent 与 Surface 属性 |

建议从 Core 的事务 Ready 入口开始追踪，例如 `Transition.onTransactionReady(...)`，确认同步条件是否已经满足。

### 13.2 转场中黑屏

按以下顺序检查。

**第一，StartTransaction 是否正确应用。**

确认 Handler 对 StartTransaction 的使用符合既有调度流程，未接管转场时不要擅自吞掉事务。

**第二，Leash 是否有效且可见。**

检查：

```java
change.getLeash() != null
change.getLeash().isValid()
```

并结合 Layer Trace 或 SurfaceFlinger 状态检查可见性、Alpha 和层级。

**第三，Crop 是否正确。**

检查：

```java
transaction.setCrop(leash, cropRect);
transaction.setWindowCrop(leash, width, height);
```

重点核对 Crop 的宽高和坐标空间，避免把 Display 绝对坐标误当成局部坐标。

**第四，Reparent 是否正确。**

检查 Leash 是否被挂到了正确的 Root Leash / Parent 下，以及结束事务是否恢复了原本应该存在的父子关系。

### 13.3 动画结束后窗口位置异常

重点读取并对比：

```java
change.getStartAbsBounds();
change.getEndAbsBounds();
change.getEndRelOffset();
change.getParent();
change.getLastParent();
```

三个 Bounds / Offset 概念不能混淆：

- StartAbsBounds：转场前的绝对 Bounds；
- EndAbsBounds：转场后的绝对 Bounds；
- EndRelOffset：结束状态下相对于父容器的偏移。

假设 Display 的绝对坐标从 `(0, 0)` 开始，但 Task / Root Leash 有自己的局部坐标原点，就不能直接把 Display 绝对坐标作为 Task Leash 的局部 Position。

常见症状：

- 窗口缩放后整体偏移；
- 动画结束瞬间跳一下；
- 分屏两侧边界不齐；
- 折叠屏展开后窗口内容位置错误。

### 13.4 动画无法结束

重点检查：

```java
finishCallback.onTransitionFinished(...);
```

以及多动画聚合逻辑。

例如一个 Transition 含有多个 Animator，只要其中一个没有正确结束，整体 Transition 就可能一直无法完成。

建议为每个动画记录：

```text
transitionToken
change / leash
animationStarted
animationEnded
animationCancelled
remainingAnimationCount
finishCallbackInvoked
```

同时检查取消与 Merge 路径是否遗漏清理。

### 13.5 常见排障思路归纳

| 问题 | 第一检查点 | 第二检查点 |
|---|---|---|
| 没有动画 | Handler 是否接管 | Animation 是否被判定为无动画 |
| 黑屏 | StartTransaction / Leash 可见性 | Crop / Parent / Layer |
| 位置偏移 | Start / End Bounds | Root Offset / 局部坐标换算 |
| 卡在 Active | Animator 是否全部结束 | finishCallback 是否调用 |
| 后续动画不执行 | Track / Ready Queue | Merge / finish 流程 |
| 结束后异常 | FinishTransaction | WCT 最终窗口状态 |

---

## 14. ADB、日志与 Perfetto 调试

### 14.1 检查 Shell Transition 开关

可以先查看设备属性：

```bash
adb shell getprop persist.wm.debug.shell_transit
adb shell getprop persist.wm.debug.shell_transit_rotate
```

常见 AOSP 实现会通过系统属性控制 Shell Transitions 或相关旋转动画功能。属性默认值、是否可动态修改以及读取时机，都应以当前分支对应源码为准。若属性在类静态初始化时读取，修改属性后不代表运行中的对象会自动刷新配置。

### 14.2 查看 WindowManager 状态

```bash
adb shell dumpsys window
```

重点关注：

- DisplayContent / DisplayArea；
- WindowContainer 层级；
- Task 状态和 Bounds；
- Activity 可见性；
- 窗口模式和相关转场状态。

### 14.3 查看 Activity / Task

```bash
adb shell dumpsys activity activities
```

确认：

- 当前 Resumed Activity；
- Task 顺序；
- Activity 是否已启动；
- 当前可见窗口和任务状态。

### 14.4 查看 Surface 层级

```bash
adb shell dumpsys SurfaceFlinger --list
```

可以辅助确认：

- Activity 对应的 Surface；
- Task 或容器相关 Surface；
- 临时转场 Surface 是否仍存在；
- 图层名称和父子关系是否异常。

SurfaceFlinger Layer 名称不一定与 Java 中 Leash 的变量名一一对应，需要结合创建位置、Layer Trace 和源码分析。

### 14.5 日志建议

Core 侧重点关注 WindowManager Transition 相关 ProtoLog / Log。Shell 侧重点关注 WM Shell Transitions 相关日志组。

建议在关键节点打印：

```text
Transition Token
Transition Type / Flags
Transition State
Transition Track
Change Count
Change Mode
Container Token
Start Bounds / End Bounds
Root Leash / Change Leash
Selected Handler
StartTransaction / FinishTransaction
Animator Started / Ended
FinishCallback
```

定位时可以按下面思路：

- Core 已准备 Ready，但 Shell 没收到：检查 Binder Player 注册和回调；
- Shell 收到 Ready，但没有进入播放：检查 Pending / Ready Queue、Track 和分发；
- Handler 已接管但画面不动：检查 Animator、Executor 和 Surface Transaction；
- 动画结束后仍异常：检查 FinishTransaction 与 Core finish。

### 14.6 Perfetto

Perfetto 适合分析：

- Activity 启动耗时；
- Transition Ready 延迟；
- 动画开始和结束时间；
- Surface Transaction 提交时序；
- CPU 调度延迟；
- SystemUI 主线程是否阻塞；
- SurfaceFlinger 合成和帧呈现情况。

建议根据设备支持情况关注以下轨迹类别：

```text
am
wm
gfx
view
sched
freq
binder_driver
surfaceflinger
```

还可以结合 AOSP Transition Tracer 记录的转场信息，进一步分析每个 Transition 的状态和时间线。具体追踪入口和开关应以当前分支实现为准。

---

## 15. 源码阅读路线与练习建议

建议先从 Shell 调度端建立概念，再反向追踪 Core。这样能先理解“Shell 收到了什么、要做什么”，再理解“Core 为什么准备这些数据”。

### 15.1 推荐阅读顺序

| 顺序 | 文件 | 重点方法 / 内容 | 学习目标 |
|---|---|---|---|
| 1 | `Transitions.java` | `onInit()`、`onTransitionReady()`、`processReadyQueue()`、`playTransition()`、`dispatchTransition()`、`onFinish()` | 理解 Shell 调度 |
| 2 | `DefaultTransitionHandler.java` | `startAnimation()`、`loadAnimation()`、`mergeAnimation()` | 理解默认动画策略 |
| 3 | `DefaultSurfaceAnimator.java` | `buildSurfaceAnimation()`、动画更新和事务提交 | 理解逐帧 Surface 更新 |
| 4 | `TransitionInfo.java` | Change、Root、Mode、Bounds、Leash、`isIndependent()` | 理解动画输入数据 |
| 5 | `TransitionController.java` | 创建、请求、完成转场 | 理解 Core 管理逻辑 |
| 6 | `Transition.java` | 收集参与者、Ready、Info 生成、FinishTransaction | 理解转场数据从何而来 |
| 7 | `WindowOrganizer.java` / `ITransitionPlayer.aidl` | 注册、请求、Ready、finish Binder 通信 | 理解跨进程边界 |
| 8 | `StageCoordinator.java` | WCT、Stage 状态和分屏 Transition | 用真实业务串联全链路 |

### 15.2 建议完成的三个练习

**练习一：App 启动动画定制**

- 新建一个自定义 `TransitionHandler`；
- 只接管普通 App OPEN；
- 通过 Leash 实现缩放、Alpha 和位置变化；
- 正确处理取消、Merge 和 FinishTransaction。

**练习二：分屏进入与退出动画**

- 跟踪 `StageCoordinator`；
- 找到 WCT 的构造和提交位置；
- 跟踪 Transition 的发起方式；
- 对照两个 Stage、Divider 和 Task 的 Change；
- 检查动画结束后的 Bounds 与 Surface 状态。

**练习三：折叠屏展开 / 折叠转场**

- 研究 DisplayChange 和 `TRANSIT_CHANGE`；
- 对比 Start / End Bounds；
- 跟踪 Rotation、WindowingMode 和 Task Bounds；
- 检查 Root Offset 和 Leash 坐标关系；
- 复现并定位动画结束后尺寸、位置或裁剪异常。

### 15.3 调试时建议建立的日志表

| 字段 | 用途 |
|---|---|
| Transition Token | 关联 Core 与 Shell 日志 |
| Request 时间 | 判断请求何时进入 Shell |
| Ready 时间 | 判断 Core 收集和同步耗时 |
| Handler 名称 | 确认谁实际接管 |
| Track | 判断是否因调度而等待 |
| Change Token / Mode | 确认动画对象和变化类型 |
| Start / End Bounds | 分析位置和大小 |
| Leash ID / Parent | 分析 Surface 层级 |
| Animator 起止时间 | 分析动画是否卡住 |
| FinishCallback 时间 | 确认 Shell 是否完成 |
| FinishTransaction | 确认最终状态是否恢复 |

---

## 16. 核心概念速查表

| 概念 | 应该如何理解 | 常见误区 |
|---|---|---|
| WCT | 对窗口容器执行的操作集合 | 把 WCT 当作动画 |
| Transition | 一组相关窗口变化的组织单元 | 认为一次 Transition 只有一个 Activity |
| TransitionRequestInfo | 请求阶段的转场上下文 | 把它当成完整动画数据 |
| TransitionInfo | Ready 阶段提供给 Shell 的变化描述 | 把它当成 Animator |
| Change | 一个 WindowContainer 的具体变化 | 对所有 Change 都独立执行动画 |
| Root Leash | 转场根层级的动画控制对象 | 与 Change Leash 混淆 |
| Change Leash | 具体变化目标的动画控制对象 | 当作 Activity View |
| StartTransaction | 动画开始前准备 Surface 状态 | 忽略它或重复应用 |
| FinishTransaction | 恢复最终 Surface 层级和状态 | 认为只需 Alpha 设为 1 |
| TransitionHandler | 认领和执行特定转场的处理器 | 忘记取消和 Merge 生命周期 |
| Track | 管理转场调度与冲突的轨道 | 认为全系统只能同时运行一个动画 |
| Merge | 将新转场并入已有转场的协调机制 | 简单把 Animator 追加到列表 |

---

## 总结

理解 Shell Transitions 的关键，不是只找到 `DefaultTransitionHandler`，而是能从用户操作一路追踪到 Core 创建 Transition、收集 WindowContainer、生成 TransitionInfo、通知 Shell、调度 Handler、操作 Leash，再到 FinishTransaction 和 Core 完成回调。

完整主链路可以记为：

```text
用户操作
  -> WindowManager Core 创建 / 收集 Transition
  -> Request 阶段通知 Shell
  -> Core 完成收集并生成 TransitionInfo
  -> Ready 阶段通知 Shell
  -> Transitions 调度 Track 与 Handler
  -> Handler 操作 Leash 执行动画
  -> finishCallback
  -> 应用 FinishTransaction
  -> WindowOrganizer.finishTransition()
  -> TransitionController 完成收尾
```

真正掌握 Shell Transitions 的标志是：能够独立实现一个 Handler，并且正确处理窗口层级、坐标、动画合并、取消、资源清理和 FinishTransaction，而不只是让一个简单的 ValueAnimator 播放起来。

> **源码版本提醒**：本文按 AOSP 17 / Android 17 的 Shell Transitions 架构整理。厂商分支可能有额外补丁、接口变更或模块拆分。涉及方法签名、属性开关、Handler 注册顺序和内部字段时，请以本地 manifest 固定的源码版本为准。示例代码以解释流程为目的，不能未经适配直接视为可合入产品分支的完整实现。
