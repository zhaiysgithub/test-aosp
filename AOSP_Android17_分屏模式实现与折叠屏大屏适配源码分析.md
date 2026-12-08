# AOSP Android 17 分屏模式实现与折叠屏 / 大屏适配源码分析

> **源码基线：Android 17 QPR2 AOSP release branch**  
> **整理日期：2026-12-08**  
> **适用范围：AOSP Framework / WindowManager Shell / SystemUI / Launcher3**  
> **说明：本文所说的“大屏”包括平板、横屏大屏，以及折叠屏完全展开后的大屏状态。用户问题中的“阔叠屏”按“阔屏/大屏设备”理解。

---

## 0. 版本基线与分析边界

截至 2026-12-08，Android 17 QPR2 已发布到 AOSP，SDK/API 级别为 37.2；AOSP 官方 `android-latest-release` manifest 指向 `android17-qpr2-release`。因此本文把 **`android17-qpr2-release` 作为最新稳定发布源码分支**。

需要区分两个容易混淆的版本标识：

| 项目 | 值 | 说明 |
|---|---|---|
| Android 大版本 | Android 17 | API 37 |
| 最新季度平台更新 | Android 17 QPR2 | API 37.2，26Q4 |
| 最新发布源码分支 | `android17-qpr2-release` | 当前分析主线 |
| Android 17 基础版本公开 Build tag | `android-17.0.0_r2` | Build Numbers 页面所列的 Android 17 tag；不要直接把它等同于 QPR2 分支快照 |
| Android 17 基础版本公开 Build ID | `CP4A.261205.010` | 与上述 tag 对应的官方 Build Numbers 记录 |

官方版本信息：

- [Android 17 QPR2 发布到 AOSP](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp?hl=en)
- [Android Build Numbers / Tags](https://source.android.com/docs/setup/reference/build-numbers)
- [AOSP 最新发布 manifest](https://android.googlesource.com/platform/manifest/+/refs/heads/android-latest-release/default.xml)

**本文分析对象是系统级分屏**：两个独立 App Task 由系统组织到两个 Stage 中。文中也会解释折叠屏 App 内部的双栏 / Activity Embedding，但它属于另一套机制，不应和系统级分屏混为一谈。

> 源码阅读提示：Android 17 QPR2 的分支可能继续有代码演进。下文以 Android 17 分屏模块的类职责和调用链为主，代码链接统一指向 `android17-qpr2-release` 分支路径；部分 Gitiles 搜索结果展示的是相邻 AOSP 提交中的同一实现片段。实际逐行跟踪时，应以本地同步的 QPR2 分支文件为准，不要把历史行号当作稳定 API。

---

## 1. 先从用户操作理解：系统到底如何进入分屏

### 1.1 手机上的典型操作

以 Pixel / AOSP Launcher 风格的最近任务界面为例：

1. 先打开第一个 App，例如浏览器。
2. 从屏幕底部上滑并停顿，进入最近任务（Recents / Overview）。
3. 找到浏览器任务卡片，点击卡片上方的 App 图标或对应菜单。
4. 选择 **“分屏 / Split screen”**。
5. 系统进入“选择第二个 App”的状态。
6. 在最近任务列表、Launcher 或 App 列表中选择第二个 App，例如邮件。
7. 系统把浏览器和邮件分别放进两个分屏区域，并展示中间的 Divider（分隔条）。

Android 12L 及以后，最近任务界面也可以直接显示 Split 操作入口；具体按钮摆放、菜单文字和是否支持拖拽，由 Launcher / OEM UI 决定。

官方用户操作参考：[Pixel 手机同时使用两个 App](https://support.google.com/pixelphone/answer/7444033)；[Android 多窗口模式说明](https://developer.android.com/develop/ui/views/layout/support-multi-window-mode)。

### 1.2 平板和展开态折叠屏上的典型操作

大屏设备的交互入口通常更多，但底层目标一样：**选定两个 Task，并将其分别放入两个 Stage**。

常见入口包括：

- 从 Recents / Overview 的 App 卡片菜单选择 Split screen。
- 在最近任务界面将一个 App 卡片拖到屏幕左侧、右侧或指定分屏投放区，再选择另一个 App。
- 从大屏底部 Taskbar 长按或拖动 App 图标到屏幕一侧，再选择另一侧 App。
- 从 Launcher 的 App 图标快捷菜单发起“分屏选择”，再选择第二个 App。

以上入口不是 Android Framework 对外承诺的统一 UI；OEM 可以改造 Launcher、Taskbar、手势和菜单。源码分析时应把 Launcher 交互当作“发起请求的前端”，真正负责 Task 归属与窗口边界的是 WindowManager Shell。

### 1.3 分屏后可以进行哪些操作

| 用户操作 | 系统效果 |
|---|---|
| 拖动中间 Divider | 调整两个 Stage 的比例与边界 |
| 点击某一侧 | 对应 Stage 获得焦点，输入事件进入该侧前台 App |
| 旋转屏幕 / 改变设备尺寸 | 根据新 Configuration 重新计算 split 方向和两个窗口 Bounds |
| 关闭其中一个 App | 剩余 App 通常退出分屏并占据完整窗口；具体取决于任务退出原因与 OEM 策略 |
| 把 Divider 拖到屏幕边缘 | 触发 dismiss，保留一侧 App 并退出分屏 |
| 从 Recents 再次点击已保存的分屏组合 | 重新启动 / 恢复成对的两个 Task |

### 1.4 一个重要认识：分屏不等于创建两个 Activity

分屏不会简单地在一个 Activity 里把 View 切成左右两块，也不必为每个 App 新建进程。系统做的是：

- 找到两个已经存在或即将启动的 **Task**；
- 将它们组织到不同的 Stage Root Task 下；
- 为 Stage Root Task 计算两个窗口 Bounds；
- 通过 WindowManager 的层级事务和窗口配置变化，让两个 App 在各自的可用区域中显示。

因此分析时要始终区分 **Activity、Task、Stage、Root Task、Surface** 这几个对象。

---

## 2. Android 17 分屏整体架构

### 2.1 核心模块

Android 17 新式系统分屏的主要实现位于 `frameworks/base/libs/WindowManager/Shell`，而不是只看 `ActivityTaskManagerService` 或传统的 `WindowManagerService`。

| 模块 | 关键类 | 核心职责 |
|---|---|---|
| Launcher / Recents | `QuickstepLauncher`、`RecentsView`、`SplitSelectStateController` | 用户选择第一个和第二个 App，记录 TaskId / Intent / 分屏位置，发起启动请求 |
| SystemUI / WM Shell 装配 | `WMShellBaseModule` | 判断设备是否支持 split screen，并创建 `SplitScreenController` |
| Shell 对外控制入口 | `SplitScreenController` | 提供 startTasks、startTask、startIntent、exit 等接口，承接 Binder / Shell 调用 |
| 分屏核心协调器 | `StageCoordinator` | 管理主副 Stage、Task 层级、分屏激活、Bounds、进入/退出和状态同步 |
| Stage 抽象 | `MainStage`、`SideStage`、`StageTaskListener` | 管理 Stage Root Task 和其子 Task，接收 TaskOrganizer 回调 |
| 布局 / 分隔条 | `SplitLayout`、`DividerView`、`SplitWindowManager` | 根据显示区域和分隔条位置计算两个矩形，管理 Divider 触摸与动画 |
| 转场动画 | `SplitScreenTransitions`、`Transitions` | 将 WCT 与 Surface 动画组织成一次可同步的系统转场 |
| System Server | `WindowOrganizerController`、`Task`、`WindowContainer` 等 | 应用 WCT 中的 Task reparent、Bounds、WindowingMode 等变化，并更新窗口配置 |
| Task 监听 | `ShellTaskOrganizer` | 注册 / 管理 Shell 负责的 Task，向 Stage Listener 分发 Task appeared / changed / vanished 回调 |

### 2.2 新式分屏的 Task 层级模型

默认双 App 分屏可以抽象为：

```text
Display / Default TaskDisplayArea
└── Split Root Task（Shell 组织的根容器）
    ├── MainStage Root Task
    │   ├── App A Task
    │   └── （该 Stage 后续打开的其他 Task / Activity 栈）
    │
    └── SideStage Root Task
        ├── App B Task
        └── （该 Stage 后续打开的其他 Task / Activity 栈）
```

理解这个结构有几个关键点：

1. `StageCoordinator` 是协调者，不是 App 内容本身。
2. `MainStage` / `SideStage` 是两个承载 Task 的 Stage Root。
3. 一个 Stage 可以有自己的子 Task 集合；不是把每个 Activity 直接做成一个 Surface。
4. `StageTaskListener` 主要负责监听和记录 Task 状态，层级变更由 `StageCoordinator` 集中组织。
5. 当两个 Stage 都处于可见状态时，Divider 才有意义；只有一个 Stage 有内容时，系统会进入或退出相应的单窗状态。

`StageCoordinator` 源码注释明确了主要约束：SideStage 有子 Task 时 split 才 active；MainStage 只应在 split active 时承载子 Task；Divider 只在多个 Stage 可见时显示；Stage 位于一个共同 Root Task 下。

### 2.3 为什么 Android 17 不应只按旧版 DockedStack 理解

传统 Android 分屏资料经常把实现描述为 `WINDOWING_MODE_SPLIT_SCREEN_PRIMARY`、`DOCKED_STACK_ID`、主栈 / 次栈等旧模型。Android 17 的默认 Shell 分屏路径更应从 **TaskOrganizer + StageCoordinator + WindowContainerTransaction** 理解。

Android 17 基础资源配置中的 `config_useLegacySplit` 默认值为 `false`，表示默认不走 legacy split。不同设备仍可能通过资源 Overlay、构建配置或产品代码定制行为，因此分析厂商设备时必须检查最终资源值和 Feature Flag。

---

## 3. 从用户点“分屏”到两个 App 显示：完整调用链

### 3.1 主调用链总览

```text
用户在 Recents / Launcher 选中第一个 App
        │
        ▼
Launcher3 / Quickstep
QuickstepLauncher.startSplitSelection(...)
        │
        ▼
RecentsView 进入 split select 状态
显示“选择第二个 App”的提示
        │
        ▼
用户选择第二个 App
SplitSelectStateController.setSecondTask(...)
        │
        ▼
SplitSelectStateController.launchSplitTasks()/launchTasks(...)
        │
        ▼
SystemUiProxy.startTasks(taskId1, taskId2, splitPosition, snapPosition, ...)
        │  （跨进程接口 / SystemUI 代理）
        ▼
SystemUI / WM Shell 的 SplitScreen 接口
        │
        ▼
SplitScreenController.startTasks(...)
        │
        ▼
StageCoordinator.startTasks(...)
        │
        ├── 创建 WindowContainerTransaction
        ├── 激活 Split Root / MainStage / SideStage
        ├── 计算 Divider 与两个 Stage Bounds
        ├── 配置两个任务各自的 launch options / Stage root
        ├── WCT.startTask(taskId1) + WCT.startTask(taskId2)
        └── SplitScreenTransitions.startEnterTransition(...)
                    │
                    ▼
             Shell Transitions
                    │
                    ▼
       WindowOrganizer / WindowOrganizerController
                    │
                    ▼
       System Server 更新 Task 层级、Bounds、配置
                    │
                    ▼
       ShellTaskOrganizer 回调各 StageTaskListener
                    │
                    ▼
       StageCoordinator 完成进入分屏状态
                    │
                    ├── Divider 可见
                    ├── 更新两个 Stage 的 Surface Bounds
                    └── 更新 RecentTasks 中的分屏组合
```

注意：Launcher 的实际入口可能是 Recents 卡片菜单、Taskbar、桌面快捷菜单或拖拽。不同前端 UI 的起点不同，但双 Task 的典型启动路径会收敛到 `SplitScreenController` / `StageCoordinator`。

### 3.2 第一步：Launcher3 进入“选择第二个 App”状态

建议先看以下文件：

- `packages/apps/Launcher3/quickstep/src/com/android/launcher3/uioverrides/QuickstepLauncher.java`
- `packages/apps/Launcher3/quickstep/src/com/android/quickstep/views/RecentsView.java`
- `packages/apps/Launcher3/quickstep/src/com/android/quickstep/util/SplitSelectStateController.java`

典型逻辑：

1. `QuickstepLauncher.startSplitSelection(SplitSelectSource)` 收到第一个 App 的启动信息。
2. Launcher 将首个 Task / Intent、用户、目标 Stage 位置等信息保存在 `SplitSelectStateController`。
3. `RecentsView` 进入 split selection 状态，可能会临时隐藏首个 Task 卡片，显示浮动任务视图和“选择第二个 App”的提示。
4. 用户再选择第二个 App，Controller 将第二个 TaskId / Intent 写入选择状态。
5. 两侧信息齐全后，调用 `launchSplitTasks()`，进入真正的系统分屏请求。

这里的 `SplitSelectStateController` 是 Launcher 的状态管理器；它不是 WindowManager 里的分屏协调器。前者负责“选择什么”，后者负责“把 Task 放到哪里”。

### 3.3 第二步：Launcher 通过 SystemUiProxy 发起分屏

当两个 App 已对应到现有 Task 时，典型调用是：

```java
mSystemUiProxy.startTasks(
        taskId1,
        options1,
        taskId2,
        options2,
        splitPosition,
        snapPosition,
        remoteTransition,
        shellInstanceId);
```

在 `SplitSelectStateController.launchTasks(...)` 中，系统会根据两个 App 是已运行 Task、Intent、Shortcut 还是混合组合，选择不同的启动 API。对于两个现有 Task 的典型场景，会调用 `SystemUiProxy.startTasks()`。

需要注意：

- `taskId1` / `taskId2` 标识的是 Task，不是 ActivityId。
- `splitPosition` 表示第一个被选中 App 进入哪个 Stage / 屏幕区域。
- `snapPosition` 表示 Divider 的目标比例或吸附位置，不只是简单的像素位置。
- `remoteTransition` 用于让 Launcher 动画和 Shell 的分屏转场衔接。

### 3.4 第三步：SystemUI / WM Shell 创建 SplitScreenController

检查文件：

`frameworks/base/packages/SystemUI/src/com/android/systemui/wmshell/WMShellBaseModule.java`

`provideSplitScreenController(...)` 的关键逻辑是：

```java
if (ActivityTaskManager.supportsSplitScreenMultiWindow(context)) {
    return Optional.of(new SplitScreenController(...));
} else {
    return Optional.empty();
}
```

也就是说，Shell 是否提供 split-screen controller，首先受设备是否支持分屏能力影响。

Android 17 基础配置中可以看到：

```xml
<bool name="config_supportsMultiWindow">true</bool>
<bool name="config_supportsSplitScreenMultiWindow">true</bool>
<bool name="config_useLegacySplit">false</bool>
```

这些是 AOSP 默认资源，不代表所有 OEM 最终产品一定保持这个值。排查厂商设备时，必须检查 device/product overlay 合并后的资源结果。

### 3.5 第四步：SplitScreenController 转发到 StageCoordinator

重点文件：

`libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SplitScreenController.java`

`SplitScreenController` 对外暴露 `startTasks(...)`、`startTask(...)`、`startIntentAndTask(...)`、`exitSplitScreen(...)` 等控制接口。典型的 `startTasks(...)` 只是把请求转发给 `mStageCoordinator.startTasks(...)`。

这个分层设计的意义是：

- SystemUI / Launcher 不需要直接修改 Task hierarchy。
- 对外调用统一经过 SplitScreenController。
- 分屏状态机、Stage、Bounds、转场集中由 StageCoordinator 管理。

### 3.6 第五步：StageCoordinator.startTasks() 组织 WCT

重点文件：

`libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/StageCoordinator.java`

双 Task 进入分屏时，`startTasks(...)` 的核心步骤可以拆成以下几项：

**A. 创建 WindowContainerTransaction**

它把本次需要对 WindowContainer / Task 做的层级和窗口变化打包在一起，避免拆成多个彼此不一致的修改。

**B. 设置 SideStage 的位置**

通过 `setSideStagePosition(splitPosition, wct)` 确定 SideStage 位于左 / 右或上 / 下的哪一侧；另一个 Stage 对应剩余区域。

**C. 为要启动的 Task 清理旧 Bounds / WindowingMode**

`prepareTasksForSplitScreen(...)` 对现有 Task 做如下准备：

```java
wct.setWindowingMode(task.token, WINDOWING_MODE_UNDEFINED)
   .setBounds(task.token, null);
```

其目的，是让 Task 继承其 Stage Root Task 的分屏窗口配置，而不是带着此前自由窗口或其他模式的 Bounds 进入新 Stage。

**D. 激活 Split 并计算布局**

`startWithTask(...)` 在分屏还没有激活时调用 `activateSplit(...)`，然后：

```java
mSplitLayout.setDivideRatio(snapPosition);
updateWindowBounds(mSplitLayout, wct);
wct.reorder(mRootTaskInfo.token, true);
```

**E. 将 Task 分配到对应 Stage**

通过 `addActivityOptions(...)` 给启动请求附加 Stage Root Task 的 launch options，然后分别执行 `wct.startTask(...)`。

**F. 启动 Shell Transition**

通过 `mSplitTransitions.startEnterTransition(...)` 启动一次进入分屏转场。双 App 首次进入通常使用 `TRANSIT_SPLIT_SCREEN_PAIR_OPEN`；已经处于 split 中再加入另一个 Task，会走打开到另一侧的相应路径。

这也解释了为什么 `StageCoordinator` 要同时维护 Task hierarchy 和动画会话：Task 位置变化、窗口尺寸变化和 Surface 动画需要属于同一次可同步转场。

### 3.7 第六步：WindowContainerTransaction 到达 System Server

分屏并非只改变 Shell 的 Java 状态。WCT 最终需要进入 WindowOrganizer / WindowOrganizerController，由 System Server 真正应用。

典型事务内容包括：

- `startTask(taskId, options)`：启动或恢复 Task。
- `reparent(...)`：调整 Task 的父容器 / Stage 归属。
- `setBounds(token, rect)`：设置 Stage Root Task 的窗口边界。
- `setWindowingMode(...)`：清理或调整对应的窗口模式。
- `reorder(...)`：调整 Root Task / Stage 的 Z 顺序。

服务端由 `WindowOrganizerController` 处理事务，并在 WindowManager / ActivityTaskManager 体系内修改 Task 层级与窗口配置。实际源码需要结合 `WindowOrganizerController`、`Task`、`WindowContainer` 追踪，而不是把 WCT 当成普通的 Bundle。

### 3.8 第七步：ShellTaskOrganizer 回调 StageTaskListener

Stage Root Task 和子 Task 由 `ShellTaskOrganizer` 观察。`StageTaskListener` 实现 `ShellTaskOrganizer.TaskListener`，典型回调包括：

- `onTaskAppeared(...)`：Root Task 第一次出现时保存 Root TaskInfo、Root Leash；子 Task 出现时保存子 Task Info / Leash，并通知 StageCoordinator。
- `onTaskInfoChanged(...)`：同步配置与可见性；检查子 Task 是否仍支持 multi-window。如果 Task 已不支持 multi-window 或成为不受控制的 Activity 类型，会触发退出或纠正逻辑。
- `onTaskVanished(...)`：Task 消失时清理对应数据；Root Task 消失时通知 StageCoordinator。

注意 `StageTaskListener` 的定位：它负责监听、持有 Task 状态和 Surface Leash，并把事件回调给 `StageCoordinator`；它并不单独承担完整的 Stage 层级管理。

### 3.9 第八步：转场结束，Divider 和 Surface 状态正式落位

进入动画结束后，StageCoordinator 的 `finishEnterSplitScreen(...)` 会完成收尾工作，包括：

1. 更新 `SplitLayout` 当前布局状态。
2. 为 MainStage / SideStage 创建或更新 split decor。
3. 显示 Divider。
4. 根据最新的两个 Stage Bounds 更新 Surface Bounds。
5. 将分屏 Root Task 显示出来，并设置 split visible 状态。
6. 更新 RecentTasks 中的分屏组合信息，便于后续从 Recents 恢复。

至此，系统级分屏才算完成一轮稳定进入。

---

## 4. SplitLayout：分屏尺寸、方向和拖动 Divider 的核心

### 4.1 SplitLayout 管什么

关键文件：

`libs/WindowManager/Shell/src/com/android/wm/shell/common/split/SplitLayout.java`

`SplitLayout` 负责记录当前 split 的布局状态，常见成员 / 概念包括：

- Root Bounds：当前分屏根窗口可用矩形。
- Bounds1 / Bounds2：两个分屏区域的矩形。
- Divider Bounds / Position：中间分隔条的矩形与位置。
- Snap Algorithm：拖动结束后吸附到哪个比例或关闭目标。
- Display Insets：状态栏、导航栏、Cutout 等可用区域约束。
- IME Position Processor：键盘出现时对分屏布局做相应调整。

它不是决定 App 业务布局的类，而是系统级两个 Task 窗口区域的几何计算器。

### 4.2 两个方向如何决定

`SplitScreenUtils.isLeftRightSplit(...)` 会结合 Configuration、屏幕最大 Bounds 的宽高关系以及是否允许竖屏左右分屏，决定本轮使用：

- **Left / Right**：左右并排，Divider 是竖向的。
- **Top / Bottom**：上下堆叠，Divider 是横向的。

AOSP 常规默认策略通常是：横屏左右分、竖屏上下分。Android 17 中还存在受 Feature Flag 和资源 Overlay 控制的竖屏左右分屏能力，因此不要在业务代码里把“横屏必然左右、竖屏必然上下”写死。

`SplitLayout` 的大屏判断使用 `smallestScreenWidthDp >= 600` 这一大屏阈值；源码中的 `SplitScreenUtils` 会基于该 Configuration 参与大屏布局策略判断。最终布局还会受到 `config_leftRightSplitInPortrait` 等设备资源配置影响。

### 4.3 Divider 拖动时发生什么

用户拖动 Divider 时，核心逻辑不是每一帧都立即完整重启两个 App，而是分开处理：

1. `SplitLayout` 根据触摸位置实时更新 Divider Position。
2. 调用 `StageCoordinator.onLayoutSizeChanging(...)` 一类的回调。
3. 通过 `SurfaceControl.Transaction` 更新两个 Stage Leash 的位置、裁剪和 dim 效果，提供连续拖动反馈。
4. 用户松手后，Snap Algorithm 计算最终吸附位置。
5. `StageCoordinator.onLayoutSizeChanged(...)` 生成 WCT，调用 `updateWindowBounds(...)`，将最终尺寸提交给两个 Stage Root Task。
6. System Server 更新 WindowContainer Bounds，App 收到对应的窗口尺寸 / Configuration 变化。

这也是为什么要区分：

- **实时拖动视觉反馈**：主要涉及 SurfaceControl / Surface Transaction。
- **最终窗口逻辑尺寸**：通过 WCT 更新 Task / Stage 的 Bounds。

### 4.4 updateWindowBounds() 是定位尺寸链路的关键点

`StageCoordinator.updateWindowBounds(layout, wct)` 会按照 SideStage 的位置决定哪个 Stage 对应 top-left，哪个对应 bottom-right，然后调用：

```java
layout.applyTaskChanges(wct, topLeftStage.mRootTaskInfo,
        bottomRightStage.mRootTaskInfo);
```

`SplitLayout.applyTaskChanges(...)` 将两个计算出的 Rect 写入 WCT 的 `setBounds(...)`。随后 `updateSurfaceBounds(...)` 再对两个 Root Leash 应用 Surface 位置与裁剪。

研究分屏尺寸、拖动、旋转后的窗口变化，建议从这两个方法一起看。

---

## 5. 折叠屏和大屏设备：重点适配机制

折叠屏场景需要拆成 **显示区域变化** 和 **折叠姿态 / 折叠策略** 两层，不能仅仅理解为“屏幕变大或变小”。

### 5.1 展开态：把折叠屏当作大屏参与分屏

折叠屏完全展开后，系统通常会进入 tablet-like 的大屏窗口配置：

- `Configuration.smallestScreenWidthDp` 可能达到 600dp 或以上。
- `SplitLayout` 会根据当前最大 Bounds、方向、Insets 重新计算左右或上下布局。
- 两个 Stage 的窗口 Bounds 按展开后的 Display / TaskDisplayArea 可用矩形计算。
- 两个 App 各自收到更新后的 Configuration，窗口大小变化后应重新测量和布局 UI。

**关键点：系统分屏不需要知道 App 内部是列表详情页还是双栏页。** 系统只负责给两个 App Task 分配两个窗口区域。App 是否充分利用展开态的大屏空间，是 App 自身的适配问题。

### 5.2 折叠 / 展开事件从哪里来

重点看：

- `StageCoordinator` 构造阶段注册 `DeviceStateManager.FoldStateListener`。
- `DeviceStateManager` 折叠状态变化后回调 `StageCoordinator.onFoldedStateChanged(folded)`。
- `StageCoordinator` 还会监听 Display / Configuration 变化；方向或显示区域变化后更新 `SplitLayout`。

因此有两类不同信号：

| 信号 | 关注点 | 主要处理 |
|---|---|---|
| Fold state | 设备是否折叠 | 是否保留当前分屏、折叠后是否需要在唤醒时退出 |
| Display / Configuration change | 当前可用显示区域、方向、密度和窗口 Bounds | 重新计算分屏方向与两个 Stage 的 Bounds |

不要把 `onFoldedStateChanged()` 当成完整的布局重算函数。物理折叠姿态和显示配置变化是互相关联、但职责不同的事件。

### 5.3 折叠时是否必然退出分屏？不是

Android 17 的折叠状态处理还会结合“折叠时继续使用 App”的设备设置。相关逻辑涉及：

- `FoldLockSettingsObserver`
- `StageCoordinator.onFoldedStateChanged(...)`
- `StageCoordinator.onStartedGoingToSleep()`
- `StageCoordinator.onStartedWakingUp()`
- `StageCoordinator.recordLastActiveStage()`
- `StageCoordinator.dismissSplitKeepingLastActiveStage(...)`

核心思路：

1. 折叠时先记录用户在分屏中最后聚焦的是 MainStage 还是 SideStage。
2. 检查“Continue using apps on fold / 折叠时继续使用 App”对应的折叠睡眠策略。
3. 若设备策略是折叠后进入睡眠（对应 `sleep on fold`），系统设置 `mBreakOnNextWake`。
4. 如果用户折叠后又马上展开，系统可清掉这个待退出标记，避免仅仅因为一次折叠动作就把分屏拆掉。
5. 如果设备保持折叠并再次唤醒，`onStartedWakingUp()` 检查 `mBreakOnNextWake`，随后调用 `dismissSplitKeepingLastActiveStage(EXIT_REASON_DEVICE_FOLDED)`。
6. 退出分屏时保留用户最后聚焦的那一侧 App，让它在当前较窄的外屏上以单窗方式继续，而不是强行把两个 App 塞进过窄的外屏区域。

因此，**“折叠时一定拆分屏”不是正确结论**。实际行为取决于 FoldLock 设置、设备配置和当前 Android 分支逻辑。

### 5.4 折叠屏外屏：为什么可能保留一个 App 而不是两个

折叠后外屏宽度通常明显小于展开态。此时两个 App 并排可能不再满足合理的最小窗口尺寸，常见产品策略有：

- 折叠后暂时保持 split 状态，系统按外屏实际 Bounds 重新计算；
- 折叠并进入睡眠后，在再次唤醒时拆除分屏，只保留最后聚焦 App；
- 由 OEM 的设备策略决定哪些应用可在外屏继续运行。

Android 17 AOSP 的折叠锁屏 / 睡眠策略提供了可检查的代码入口，但不同折叠屏产品的外屏尺寸、显示切换、DeviceState 配置、Overlay 和电源策略可能不同。不能仅凭 AOSP 通用代码推断所有厂商设备行为完全一致。

### 5.5 平板 / 横屏大屏：主要是布局策略，不是另一套分屏内核

对于平板或展开态大屏，默认双 Stage 的分屏核心仍然是 `StageCoordinator + SplitLayout`。主要变化是：

- 可用 Bounds 更宽、更高；
- 左右并排更常见；
- Divider 吸附比例、最小尺寸和装饰资源可能不同；
- App 可以获得足够空间呈现更完整的 UI；
- Taskbar / Recents 的分屏选择 UI 可能更丰富。

也就是说，**大屏通常不是另一套独立的系统分屏实现，而是同一套 Stage 管理器在不同 Configuration / Bounds 下进行布局。**

### 5.6 大屏方向和默认资源配置

Android 17 AOSP 基础资源中的相关默认值包括：

```xml
<bool name="config_leftRightSplitInPortrait">false</bool>
<bool name="config_flexibleSplitRatios">false</bool>
```

对应含义：

- 竖屏左右分屏支持受开关和 Feature Flag 控制；
- 灵活分屏比例不是所有设备默认开启的能力。

厂商可以通过 Runtime Resource Overlay、设备资源、Feature Flag 或 Launcher 改造改变行为。调试时建议先查最终生效的资源与 Flag，再追 SplitLayout 的分支，不要直接以 Pixel 某一款产品行为代替 AOSP 默认行为。

### 5.7 Android 17 中的灵活比例 / 其他实验能力

较新的 AOSP 源码中还可以看到受 Feature Flag 控制的扩展能力，例如灵活的两 App 分屏比例、非传统的偏置比例吸附点，以及更一般化的 Stage 顺序管理代码。

这类逻辑需要检查：

- `Flags.enableFlexibleTwoAppSplit()`
- `Flags.enableFlexibleSplit()`（若当前分支含对应路径）
- `config_flexibleSplitRatios`
- 与 Stage 类型 / Stage 顺序相关的 Feature Flag

不要把“源码里存在某条 gated 分支”直接等价成“所有 Android 17 设备默认都支持”。是否启用必须以目标产品的 QPR2 源码、Aconfig / Feature Flag 最终值和设备 Overlay 为准。本文把标准稳定双 Stage 作为主线。

---

## 6. 系统级分屏和折叠屏 App 双栏：两套机制必须分开

这是折叠屏项目中最容易混淆的地方。

### 6.1 系统级 Split Screen

**场景：两个独立 App 同时显示。**

例如：浏览器 + 邮件、视频 + 聊天。

特点：

- 两个独立 Task；
- 由系统 Shell 的 `StageCoordinator` 负责；
- 两个 Stage Root Task 分别持有任务；
- 使用 `WindowContainerTransaction` 处理 Task 层级与 Bounds；
- App 分别收到窗口大小变化 / multi-window 状态变化。

### 6.2 Activity Embedding / 应用内双栏

**场景：同一个 App 的多个 Activity 在同一 Task 窗口内分栏。**

例如：左边列表 Activity，右边详情 Activity；折叠屏展开后同时显示两个页面，折叠后退化为单栏堆叠。

一般使用 Jetpack WindowManager Activity Embedding：

- `RuleController` 注册规则；
- `SplitPairRule` / `SplitPlaceholderRule` 描述 Activity 组合；
- `SplitAttributes` / `SplitAttributesCalculator` 决定分屏方向、比例和布局属性；
- 规则可以基于可用宽度、最小宽度、方向等条件启用；
- 当折叠导致 Task 窗口变窄、不足以双栏时，次级 Pane 的 Activity 可能堆叠在主 Pane 上方；需要时可用 placeholder 维持交互流程。

示例思路：

```kotlin
val rule = SplitPairRule.Builder(filterSet)
    .setMinWidthDp(840)
    .setMinSmallestWidthDp(600)
    .setFinishPrimaryWithSecondary(SplitRule.FinishBehavior.NEVER)
    .setFinishSecondaryWithPrimary(SplitRule.FinishBehavior.ALWAYS)
    .build()

RuleController.getInstance(context).addRule(rule)
```

以上示例是 Activity Embedding 规则，不是调用系统 `SplitScreenController` 把两个独立 App 分屏。

### 6.3 二者对比

| 维度 | 系统级分屏 | Activity Embedding |
|---|---|---|
| 谁发起 | 用户 / Launcher / Shell API | App 自己的规则和 Activity 启动 |
| 参与对象 | 两个独立 App Task（典型场景） | 同一 App Task 内的多个 Activity |
| 核心实现 | `StageCoordinator`、`SplitLayout` | Jetpack WindowManager Embedding |
| 谁控制布局 | 系统 Shell + WindowManager | App 注册的 Embedding 规则，系统提供容器与窗口能力 |
| 折叠后行为 | 根据外屏大小和系统折叠策略保留或拆除两个 App 的 split | 根据窗口宽度 / 规则把双栏改成单栏堆叠，必要时处理 placeholder |
| 典型业务 | 多任务同时工作 | 单 App 列表详情、导航 + 详情、工具双面板 |

对于折叠屏应用开发，通常需要同时考虑两层：系统允许 App 在多窗口里运行；App 自己又能根据窗口大小和折叠姿态设计合适的单栏 / 双栏布局。

---

## 7. App 侧在分屏后会发生什么

系统把 Task 放进 Stage 并设置 Bounds 后，App 侧需要面对窗口尺寸和运行模式变化。

### 7.1 Multi-window 状态

App 可以通过以下 API 感知自己是否处于多窗口模式：

```kotlin
if (isInMultiWindowMode) {
    // 当前 Activity 位于多窗口模式
}
```

也可以通过 `onMultiWindowModeChanged(...)` 感知状态改变，并根据新的 `Configuration` 更新 UI。

### 7.2 Configuration / Bounds 变化

分屏拖动、横竖屏切换、折叠和展开都可能改变 Activity 的可用窗口尺寸。应用需要：

- 避免假设 Activity 永远全屏；
- 避免把屏幕物理尺寸等同于当前窗口尺寸；
- 使用当前 Window / Configuration 尺寸进行布局；
- Compose 可结合 WindowSizeClass / 自适应布局；Views 可结合 ConstraintLayout、资源限定符或自定义断点；
- 正确处理 Configuration 变化，避免不必要的 Activity 重建和状态丢失。

### 7.3 resizeableActivity 与 Android 17 大屏兼容策略

排查分屏时不要只看 Manifest 的 `android:resizeableActivity`，还要同时看 App 的 `targetSdkVersion`、设备当前 Display 的 `smallestScreenWidthDp`、是否声明固定方向 / 最小最大宽高比，以及厂商是否配置 per-app compatibility override。

- Android 17（API 37）：对于 targetSdk 37 及以上的普通 App，在 Display 的最小宽度达到 `600dp` 时，系统忽略 `screenOrientation`、`resizeableActivity`、`minAspectRatio`、`maxAspectRatio` 等限制；Android 17 不再提供 Android 16 的 `PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` 临时 opt-out。游戏类别、用户在宽高比设置中明确选择遵循 App 默认行为、以及 `sw < 600dp` 等情况属于例外。
- Android 16（API 36）：大屏上默认忽略方向 / 尺寸 / 宽高比限制，但 targetSdk 36 的 App 可通过 `android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY=true` 暂时选择旧兼容行为。
- targetSdk 低于 36 的旧 App：不能直接套用 API 36/37 的新规则。`resizeableActivity=false`、固定方向 / aspect ratio 声明及设备兼容性覆盖，仍可能令 App 进入 size compatibility / letterbox 路径。

设备端还要区分两个不同问题：

1. `config_supportsNonResizableMultiWindow`：决定设备是否允许不可调整大小 Activity 进入多窗口；AOSP 默认 `0` 表示只在大屏（`smallestWidth >= 600dp`）支持。它主要影响“能不能进入分屏”，不是保证 App 内容铺满 Stage。
2. `config_letterboxIsSplitScreenAspectRatioForUnresizableAppsEnabled`：决定是否把分屏宽高比作为不可调整大小 App 的默认 Letterbox 宽高比。AOSP 默认值为 `false`；它会影响 App 在 Stage 内的 Letterbox 形状，但不是无条件强制铺满。

参考：[Android 17 大屏方向与尺寸限制变更](https://developer.android.com/about/versions/17/changes/ff-restrictions-ignored)、[Android 设备兼容模式](https://developer.android.com/guide/practices/device-compatibility-mode)、AOSP `config.xml` 中的 multi-window / letterbox 配置。

---

## 8. 进入、更新、退出分屏的重点源码方法表

| 阶段 | 类 | 方法 / 成员 | 阅读重点 |
|---|---|---|---|
| Shell 初始化 | `WMShellBaseModule` | `provideSplitScreenController(...)` | 设备支持能力检查；创建 SplitScreenController |
| Launcher 发起 | `QuickstepLauncher` | `startSplitSelection(...)` | 第一个 App 如何进入 Split Select |
| Launcher 状态 | `SplitSelectStateController` | `setSecondTask(...)`、`launchSplitTasks()`、`launchTasks(...)` | 记录两侧 Task，组织两个 App 的启动参数 |
| Launcher 到 SystemUI | `SystemUiProxy` | `startTasks(...)` | 请求跨进程进入 Shell 分屏 |
| Shell API | `SplitScreenController` | `startTasks(...)`、`startTask(...)`、`requestEnterSplitSelect(...)` | 对外接口如何委托 StageCoordinator |
| 分屏核心 | `StageCoordinator` | `startTasks(...)` | 两个 Task 的 WCT 启动路径 |
| 分屏核心 | `StageCoordinator` | `prepareEnterSplitScreen(...)` | 首次进入和已激活分屏的分支 |
| 分屏核心 | `StageCoordinator` | `prepareActiveSplit(...)`、`prepareBringSplit(...)` | 激活 Stage、加入 Task、处理已存在的分屏 |
| Stage 管理 | `MainStage` | `activate(...)`、`deactivate(...)` | MainStage 生命周期与子 Task reparent |
| Stage 管理 | `SideStage` | `addTask(...)`、`removeTask(...)` | SideStage 子 Task 管理 |
| Task 事件 | `StageTaskListener` | `onTaskAppeared(...)`、`onTaskInfoChanged(...)`、`onTaskVanished(...)` | Organizer 回调、Task Info 与 Leash 管理 |
| 布局计算 | `SplitLayout` | `updateConfiguration(...)`、`applyTaskChanges(...)` | 方向、Divider、两个 Bounds 的计算 |
| Bounds 同步 | `StageCoordinator` | `updateWindowBounds(...)` | 将 SplitLayout 的两个 Bounds 写进 WCT |
| Surface 同步 | `StageCoordinator` | `updateSurfaceBounds(...)` | 两个 Stage Leash 的位置、裁剪和视觉更新 |
| 转场 | `SplitScreenTransitions` | `startEnterTransition(...)`、`startDismissTransition(...)` | 分屏进出转场会话 |
| 进入完成 | `StageCoordinator` | `finishEnterSplitScreen(...)` | Divider 显示、Surface 更新、RecentTasks pair 更新 |
| 退出准备 | `StageCoordinator` | `prepareExitSplitScreen(...)`、`dismissSplitKeepingLastActiveStage(...)` | 清理另一侧、保留哪一侧 App |
| 折叠适配 | `StageCoordinator` | `onFoldedStateChanged(...)`、`onStartedWakingUp(...)` | 设备折叠后何时拆分屏 |
| 折叠设置 | `FoldLockSettingsObserver` | `register()` / setting observer | “折叠时继续使用 App”与睡眠策略 |
| 服务端应用 | `WindowOrganizerController` | `applyTransaction(...)` | 真正应用 WCT 的系统服务入口 |

---

## 9. 调试和跟踪建议

### 9.1 先确认设备是否真的启用新式分屏

建议确认最终合并后的资源与配置，而不是只看 AOSP 默认文件：

- `config_supportsMultiWindow`
- `config_supportsSplitScreenMultiWindow`
- `config_useLegacySplit`
- `config_supportsNonResizableMultiWindow`
- `config_leftRightSplitInPortrait`
- `config_flexibleSplitRatios`
- 分屏相关 Aconfig / Feature Flags

若产品把 `config_supportsSplitScreenMultiWindow` 关闭，Shell 可能不会提供标准 SplitScreenController。

### 9.2 从 Launcher 入口追踪

若想搞清楚用户点某个按钮后如何分屏：

1. 从 Launcher / Recents UI 找 `startSplitSelection` 或 `initiateSplitSelect`。
2. 追 `SplitSelectStateController` 如何保存第一侧和第二侧 Task。
3. 确认最终调用的是 `SystemUiProxy.startTasks`、`startIntentAndTask` 还是单 Task 的 `startTask`。
4. 进入 SystemUI / Shell 的 SplitScreen 接口。

### 9.3 从 Shell 核心追踪

建议在以下方法下断点或加日志：

- `SplitScreenController.startTasks()`
- `StageCoordinator.startTasks()`
- `StageCoordinator.prepareEnterSplitScreen()`
- `StageCoordinator.prepareActiveSplit()`
- `StageCoordinator.updateWindowBounds()`
- `StageCoordinator.finishEnterSplitScreen()`
- `StageTaskListener.onTaskAppeared()`
- `StageTaskListener.onTaskInfoChanged()`

### 9.4 分屏尺寸不正确时

按这个顺序排查：

1. `SplitLayout` 当前 `mRootBounds`、`mBounds1`、`mBounds2`、`mDividerPosition`。
2. `SplitLayout.isLeftRightSplit()` 返回值及 Configuration 的 orientation / maxBounds。
3. `config_leftRightSplitInPortrait`、设备 Overlay 与 Feature Flag。
4. `StageCoordinator.updateWindowBounds()` 是否将对应 Rect 写入正确的 Stage Root Task。
5. `WindowOrganizerController` 是否应用该 WCT；Task Info 是否更新。
6. Surface Leash 的位置 / crop 是否与 Task Bounds 一致。
7. App 收到的 Configuration 和窗口尺寸是否正确。

### 9.5 折叠后分屏异常时

建议记录一次完整事件顺序：

```text
DeviceStateManager FoldStateListener
    → StageCoordinator.onFoldedStateChanged(folded)
    → FoldLockSettingsObserver 当前策略
    → 是否设置 mBreakOnNextWake
    → PowerManager / Wakefulness 生命周期回调
    → StageCoordinator.onStartedWakingUp()
    → dismissSplitKeepingLastActiveStage(...)
    → WCT / Transition / Task reparent
```

同时确认 Display 切换后的 Configuration / Bounds 是否已经更新，以及外屏当前是否满足双窗口尺寸要求。不要只凭“Folded=true”就判断系统必然退出分屏。

---

## 10. 源码文件导航

以下路径建议在本地 Android 17 QPR2 源码树中直接打开。代码行号会随着 QPR 提交变化，因此优先使用类名和方法名定位。

### Framework / WindowManager Shell

| 文件 | 作用 |
|---|---|
| `frameworks/base/packages/SystemUI/src/com/android/systemui/wmshell/WMShellBaseModule.java` | 创建 SplitScreenController，判断设备是否支持分屏 |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SplitScreenController.java` | 分屏对外控制器 |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/StageCoordinator.java` | 分屏主状态机和 Task / Stage 协调器 |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/StageTaskListener.java` | Stage Root / Child Task 回调监听 |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/MainStage.java` | 主 Stage |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SideStage.java` | 副 Stage |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SplitScreenTransitions.java` | 分屏进出与 resize 转场 |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/common/split/SplitLayout.java` | Bounds、Divider、吸附点与窗口布局计算 |
| `frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/common/split/SplitScreenUtils.java` | 大屏判断、左右 / 上下分屏方向策略 |
| `frameworks/base/core/java/com/android/internal/policy/FoldLockSettingsObserver.java` | 折叠时继续使用 App / 睡眠策略观察 |
| `frameworks/base/services/core/java/com/android/server/wm/WindowOrganizerController.java` | 服务端执行 WCT |
| `frameworks/base/services/core/java/com/android/server/wm/Task.java` | Task 窗口容器及层级行为 |
| `frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java` | Activity 配置解析、size-compat 判断、AppCompatDisplayInsets 创建条件 |
| `frameworks/base/services/core/java/com/android/server/wm/AppCompatController.java` | AppCompat 策略总入口 |
| `frameworks/base/services/core/java/com/android/server/wm/AppCompatSizeCompatModePolicy.java` | 锁定兼容尺寸、计算 size-compat scale / bounds |
| `frameworks/base/services/core/java/com/android/server/wm/AppCompatDisplayInsets.java` | 缓存兼容态 Display / Insets 配置，维持旧 App 预期尺寸 |
| `frameworks/base/services/core/java/com/android/server/wm/AppCompatAspectRatioPolicy.java` | Activity 固定方向 / 宽高比约束与 letterbox bounds |
| `frameworks/base/services/core/java/com/android/server/wm/LetterboxUiController.java` | Letterbox UI、位置、背景 / Surface 控制 |
| `frameworks/base/services/core/java/com/android/server/wm/LetterboxConfiguration.java` | Letterbox 行为配置及运行时开关 |
| `frameworks/base/core/res/res/values/config.xml` | AOSP 默认多窗口 / 分屏 / Letterbox 资源开关 |

### Launcher3 / Quickstep

| 文件 | 作用 |
|---|---|
| `packages/apps/Launcher3/quickstep/src/com/android/launcher3/uioverrides/QuickstepLauncher.java` | Launcher 入口与 split selection |
| `packages/apps/Launcher3/quickstep/src/com/android/quickstep/views/RecentsView.java` | Recents 卡片、选择状态和 UI 动画 |
| `packages/apps/Launcher3/quickstep/src/com/android/quickstep/util/SplitSelectStateController.java` | 保存两个 App 的选择数据并发起启动 |
| `packages/apps/Launcher3/quickstep/src/com/android/launcher3/taskbar/TaskbarUIController.java` | Taskbar 入口（设备 / 功能启用时） |

### Android 17 QPR2 Gitiles 入口

- [StageCoordinator.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/StageCoordinator.java)
- [SplitScreenController.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SplitScreenController.java)
- [StageTaskListener.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/StageTaskListener.java)
- [MainStage.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/MainStage.java)
- [SideStage.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SideStage.java)
- [SplitScreenTransitions.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/splitscreen/SplitScreenTransitions.java)
- [SplitLayout.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/common/split/SplitLayout.java)
- [SplitScreenUtils.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/src/com/android/wm/shell/common/split/SplitScreenUtils.java)
- [WMShellBaseModule.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/wmshell/WMShellBaseModule.java)
- [WindowOrganizerController.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/WindowOrganizerController.java)
- [FoldLockSettingsObserver.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/core/java/com/android/internal/policy/FoldLockSettingsObserver.java)
- [config.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/core/res/res/values/config.xml)
- [SplitSelectStateController.java](https://android.googlesource.com/platform/packages/apps/Launcher3/+/refs/heads/android17-qpr2-release/quickstep/src/com/android/quickstep/util/SplitSelectStateController.java)
- [QuickstepLauncher.java](https://android.googlesource.com/platform/packages/apps/Launcher3/+/refs/heads/android17-qpr2-release/quickstep/src/com/android/launcher3/uioverrides/QuickstepLauncher.java)
- [RecentsView.java](https://android.googlesource.com/platform/packages/apps/Launcher3/+/refs/heads/android17-qpr2-release/quickstep/src/com/android/quickstep/views/RecentsView.java)

### 官方开发文档

- [Support multi-window mode](https://developer.android.com/develop/ui/views/layout/support-multi-window-mode)
- [Activity embedding](https://developer.android.com/develop/ui/views/layout/activity-embedding)
- [Android 17 Compatibility Definition Document](https://source.android.com/docs/compatibility/17/android-17-cdd)

---

## 11. 专项问题：noresize App 在阔折叠分屏后居中显示，两侧出现黑边

本节针对实际设备问题补充：**App Manifest 配置了 noresize（通常指 `android:resizeableActivity="false"`），进入阔折叠设备分屏后，Task 的分屏区域已经按比例计算，但 App 内容没有铺满整个区域，而是缩小 / 居中显示，左右出现黑边。**

### 11.1 先给结论：这很可能是 AppCompat 的 Letterbox / Size Compatibility 行为

这类现象首先不要判定为 `SplitLayout` 算错。系统至少存在三个不同的矩形区域：

```text
Display / 屏幕区域
└── Split Stage / Task Bounds（分屏槽位）
    └── Activity / App Bounds（Activity 实际配置边界）
        └── App Surface / View 内容
```

Task Bounds 与 Activity Bounds 不一定相等。分屏 Shell 的 `SplitLayout` 会为两个 Stage 算出目标 Bounds，并经 WCT 设置 Stage / Task 的窗口边界；进入 System Server 后，`ActivityRecord` 还会根据 Activity 是否可 resize、是否声明固定方向 / aspect ratio、当前父容器尺寸等，继续解析 Activity 自己的 Configuration 和 Bounds。

当 App 被认定为不可调整大小，且父 Task 的分屏区域不能自然容纳它原有的尺寸 / 方向 / 宽高比时，WindowManager 的 AppCompat 逻辑可能：

1. 保留 App 原先预期的逻辑尺寸和屏幕配置；
2. 计算 size-compat scale，将 App 内容缩放到可显示的区域；
3. 让 Activity Bounds 小于父 Task Bounds，并把 Activity 放在容器内；
4. 在 Activity 与父容器之间绘制 Letterbox Surface，补齐空白区域。Letterbox 背景通常表现为黑边，但颜色也可受设备配置影响。

因此，**外层 Task 已经填满左 / 右半屏，不代表 Activity 内部绘制区域也一定会铺满**。

AOSP 自身的 WindowManager 单元测试就覆盖了这个场景：不可 resize 的 Activity 进入 split 后，如果 max aspect ratio 限制仍有效，Activity Bounds 可以变成比 Stage 窄的矩形（测试例中为 `Rect(60, 0, 940, 800)`，父 Stage 为 `1000 x 800`），并明确验证系统在 Activity Bounds 与 parent Bounds 之间绘制 Letterbox Surface。另一个测试也验证了不可 resize Activity 在满足方向条件时可以填满 split Bounds。这说明“出现黑边”取决于 App 限制与容器几何关系，并非所有 noresize App 都必然有黑边。

参考：AOSP [`SizeCompatTests.testSupportsNonResizableInSplitScreen_letterboxForAspectRatioRestriction`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/tests/wmtests/src/com/android/server/wm/SizeCompatTests.java)；[`ActivityRecord.shouldCreateAppCompatDisplayInsets()`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/wm/ActivityRecord.java)；[`AppCompatSizeCompatModePolicy`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/wm/AppCompatSizeCompatModePolicy.java)。

### 11.2 为什么普通折叠屏正常，阔折叠却出现两侧黑边

同样是 50:50 左右分屏，两个设备的 Stage 宽高比并不相同。阔折叠的横向内屏通常更接近平板宽屏形态，左右分屏后的单个 Stage 可能更宽、与 App 声明的固定方向 / 最大宽高比不一致；普通方形内屏的 Stage 几何比例可能恰好接近 App 原有布局比例。

举例（只用于说明，不代表具体机型参数）：

| 项目 | 方形内屏展开态 | 宽屏阔折叠展开态 |
|---|---:|---:|
| Display 假设尺寸 | `1800 x 1800` | `2400 x 1800` |
| 左右 50:50 的单个 Stage | 约 `900 x 1800` | 约 `1200 x 1800` |
| App 的固定竖屏比例 | 可能接近 Stage 的可用形状 | 更可能与 Stage 的可用形状不一致 |
| AppCompat 结果 | 可能无需明显 Letterbox | 可能缩放 / 居中并留下左右空白 |

实际布局不能只用物理分辨率推断，必须换算 Density、扣除 Insets，并检查运行时的 Display / Task / Activity Bounds。

此外，阔折叠机型有可能设置了不同的资源 Overlay 或 AppCompat per-app override。即使两台设备运行同一 Android 版本，下面这些最终值也可能不同：

- `config_supportsNonResizableMultiWindow`
- `config_letterboxIsSplitScreenAspectRatioForUnresizableAppsEnabled`
- `config_letterboxDefaultMinAspectRatioForUnresizableApps`
- `config_fixedOrientationLetterboxAspectRatio`
- 用户设置的 App 宽高比 / 全屏覆盖
- `FORCE_RESIZE_APP` / `FORCE_NON_RESIZE_APP` 等兼容性策略

### 11.3 重点源码调用链：从 Stage Bounds 到居中 Letterbox

排查时把原分屏链路与 AppCompat 链路连起来：

```text
WM Shell
StageCoordinator.updateWindowBounds()
    ↓
SplitLayout.applyTaskChanges()
    ↓
WindowContainerTransaction.setBounds(Stage Root Task, splitBounds)
    ↓
WindowOrganizerController.applyTransaction()
    ↓
Task / WindowContainer 收到新的父容器 Configuration
    ↓
ActivityRecord.resolveOverrideConfiguration(...)
    ↓
判断 Activity 是否需要 AppCompatDisplayInsets
    │
    ├─ 可 resize / 被 FORCE_RESIZE_APP 覆盖 / supports_size_changes=true
    │      └─ 通常按父容器 Bounds 生成配置
    │
    └─ 不可 resize + 固定方向或固定宽高比
           ↓
       AppCompatSizeCompatModePolicy
           ├─ updateAppCompatDisplayInsets()
           ├─ resolveSizeCompatModeConfiguration()
           ├─ 维持兼容态的 bounds / density / insets
           └─ calculateSizeCompatScale()
           ↓
       AppCompatAspectRatioPolicy / ActivityRecord
           └─ 得到 Activity Bounds（可能小于 Task Bounds）
           ↓
       LetterboxUiController / Letterbox Surface
           └─ 填充 Activity Bounds 与父 Task Bounds 之间的空白
```

关键检查点：

| 类 / 方法 | 重点看什么 |
|---|---|
| `StageCoordinator.updateWindowBounds()` | Shell 计算出的两个 Stage Bounds 是否正确 |
| `SplitLayout.applyTaskChanges()` | 写入 WCT 的主 / 副 Stage Bounds 是否与视觉分屏区域一致 |
| `ActivityRecord.shouldCreateAppCompatDisplayInsets()` | 是否因 non-resizable + fixed orientation / aspect ratio 而启用兼容配置 |
| `ActivityRecord.supportsSizeChanges()` | `supports_size_changes` 元数据、`FORCE_RESIZE_APP` / `FORCE_NON_RESIZE_APP` 的优先级 |
| `ActivityRecord.resolveOverrideConfiguration()` | 是否调用 `resolveSizeCompatModeConfiguration()`，是否应用 aspect ratio 限制 |
| `AppCompatSizeCompatModePolicy.updateAppCompatDisplayInsets()` | 是否缓存 / 固定 App 原有 Display / Insets 配置 |
| `AppCompatSizeCompatModePolicy.calculateSizeCompatScale()` | 内容尺寸和父容器可用尺寸之间如何计算缩放比例 |
| `ActivityRecord.inSizeCompatMode()` / `areBoundsLetterboxed()` | 当前 Activity 是否处于 size compat 或 letterbox 状态 |
| `LetterboxUiController` | Letterbox Surface 的布局、位置、背景和交互区域 |

提示：不同 Android 17 QPR 提交中方法细节可能有增量变更，以本地同步的 `android17-qpr2-release` 源码为准；这里列的是应追踪的框架职责和关键入口。

### 11.4 先区分：Task Bounds 错，还是 Activity 被 Letterbox

必须同时拿到以下几组数据，不能只看 `wm size`：

| 层级 | 需要记录的值 | 正常 / 异常判断 |
|---|---|---|
| Display | 逻辑宽高、density、rotation、Display `smallestScreenWidthDp` | 确认设备是否真的属于 `sw >= 600dp` 大屏 |
| Stage / Task | 两个 Stage Root Task 的 Bounds、Task 的 `windowingMode` | 是否按预期占据 50:50 或当前 Divider 比例 |
| ActivityRecord | Activity `bounds` / `appBounds` / override Configuration | 是否小于父 Task Bounds，是否仍固定方向 / 比例 |
| AppCompat | `inSizeCompatMode`、`topActivityInSizeCompat`、`mSizeCompatScale`、`mSizeCompatBounds`、letterbox 状态 | 是否发生 size compatibility / letterbox |
| App 进程 | `screenWidthDp`、`screenHeightDp`、`smallestScreenWidthDp`、`densityDpi` | App 收到的 Configuration 是否符合预期 |

建议命令：

```bash
# 设备全局逻辑尺寸与密度
adb shell wm size
adb shell wm density
adb shell dumpsys display

# Task / Activity / Window 层级
adb shell dumpsys activity activities > /tmp/activities.txt
adb shell dumpsys window windows > /tmp/windows.txt

# 包信息；targetSdk 请以 package dump 或 APK manifest 为准
adb shell dumpsys package com.example.app | grep -i -E 'targetSdk|versionName|versionCode'

# 搜索 Activity / Task dump 中的兼容模式字段（不同版本输出格式会有差异）
grep -i -E 'size.?compat|letterbox|mSizeCompat|bounds|appBounds|windowingMode' /tmp/activities.txt
```

建议同步在 App 侧打印：

```kotlin
val metrics = windowManager.currentWindowMetrics
val b = metrics.bounds
val c = resources.configuration

Log.i("WindowCompat", """
    windowPx=${b.width()}x${b.height()}
    windowDp=${c.screenWidthDp}x${c.screenHeightDp}
    smallestWidthDp=${c.smallestScreenWidthDp}
    densityDpi=${c.densityDpi}
    multiWindow=$isInMultiWindowMode
""".trimIndent())
```

判断表：

| 观测结果 | 更可能的根因 | 下一步 |
|---|---|---|
| Stage / Task Bounds 本身就没有铺满 | SplitLayout、Display Insets、WCT / OEM 分屏布局问题 | 查 `StageCoordinator`、`SplitLayout`、最终 WCT |
| Task Bounds 正确，但 Activity Bounds 明显更窄，且有 size compat / letterbox 状态 | AppCompat 兼容模式 | 查 `ActivityRecord`、`AppCompatSizeCompatModePolicy`、Letterbox 配置 |
| Task Bounds 与 Activity Bounds 一样大，但 App 内容区域仍然窄 | App 自身布局、Display API sandbox、SurfaceView / 相机比例或窗口 Insets 问题 | 查 App 的 WindowMetrics、布局参数、Surface buffer / crop |
| Activity Bounds 宽度足够，但黑边出现在 Activity 内部 | 大概率是 App 自绘背景 / 固定比例内容，未必是系统 Letterbox | 对照 App Surface 与窗口 Bounds，检查 View / Compose / GL 渲染 |

**最有价值的证据**：如果 Task Bounds 是完整半屏矩形，而 Activity Bounds 是其中一个居中的窄矩形，并且 `ActivityRecord.inSizeCompatMode()` / `areBoundsLetterboxed()` 为 true，就基本可以把问题定位到 AppCompat，而不是 SplitLayout。

### 11.5 Manifest 与 targetSdk 核查清单

这里把“noresize”按以下常见声明理解：

```xml
<application
    android:resizeableActivity="false">
    ...
</application>
```

也要检查 Activity 级覆盖，以及下面这些声明 / 元数据：

```xml
<application android:resizeableActivity="false">
    <activity
        android:name=".MainActivity"
        android:screenOrientation="portrait"
        android:maxAspectRatio="1.86" />

    <meta-data
        android:name="android.supports_size_changes"
        android:value="false" />
</application>
```

重点注意：

- `android:resizeableActivity="false"` 是是否允许自由调整尺寸 / 多窗口行为的声明，不是“应用永远不可以出现在任何多窗口 UI 中”的简单等价物。大屏设备可能允许它进入多窗口，再由兼容模式维持旧 App 的预期尺寸。
- `android.supports_size_changes` 是独立的 metadata。设为 `true` 表示 App 声明能够承受尺寸变化，即使仍通过 `resizeableActivity=false` 表达不希望用户主动进入某些多窗口模式。这个值会影响系统是否创建兼容态的 Display Insets。
- 固定的 `screenOrientation`、`minAspectRatio` / `maxAspectRatio` 也可能触发 Letterbox；只删掉 `resizeableActivity=false` 未必能完全消除黑边。
- Task 的 root Activity 对同一 Task 中后续 Activity 的 resize 兼容性有继承影响；不要只看当前顶部 Activity 的 manifest。

### 11.6 Android 17 的 targetSdk 规则，为什么不能笼统说 noresize 一定生效

Android 17 大屏策略有明确 targetSdk 门槛：

| App targetSdk | 在 `sw >= 600dp` 的 Display 上，对 noresize / 方向 / 宽高比限制的处理 |
|---|---|
| `<= 35` | 旧应用兼容逻辑仍可能让 Activity 进入 size-compat / letterbox；核查 OEM per-app override |
| `36` | 默认按 Android 16 大屏新规则忽略限制，但可通过 `PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` 暂时 opt-out；厂商 / 用户 override 还需单独核查 |
| `>= 37` | Android 17 不再允许开发者用上述 opt-out 恢复旧限制；普通 App 的 `resizeableActivity=false`、方向和 aspect ratio 限制会被忽略 |

这里的 `sw >= 600dp` 是 Display 的大屏分类门槛，不要拿左右分屏后单个 Stage 的宽度直接与 600dp 比较。分屏 Task 的 `screenWidthDp` 会变小，但是否适用 Android 17 大屏兼容性规则，仍要结合当前 Display 的最小宽度和系统实现判断。

还要核对例外：

- `smallestScreenWidthDp < 600dp` 的 Display 不适用这条大屏规则；
- `android:appCategory="game"` 的游戏类别属于例外；
- 用户在系统 App 宽高比设置中明确选择遵循 App 默认行为时，系统会尊重该用户选择；
- OEM 自身配置和产品特定策略仍需查看最终合并后的资源与兼容性变更状态。

因此，在阔折叠设备上看到黑边，先取 `targetSdkVersion` 和 Display `smallestScreenWidthDp`，不要仅凭“运行 Android 17”就认定 `resizeableActivity=false` 已被系统忽略。

### 11.7 AOSP / OEM 配置项：分别解决“能否进入”与“进入后显示多宽”

| 配置 | AOSP 默认值 / 语义 | 对问题的影响 |
|---|---|---|
| `config_supportsNonResizableMultiWindow` | `0`：只在大屏 `sw >= 600dp` 允许 non-resizable Activity 进入多窗口 | 影响能否进入分屏，不保证内容铺满 |
| `config_letterboxIsSplitScreenAspectRatioForUnresizableAppsEnabled` | `false`：不默认采用当前 split 比例 | 可能继续以 App 的传统竖屏比例显示，留下两侧黑边 |
| `config_letterboxDefaultMinAspectRatioForUnresizableApps` | AOSP 默认 `0.0`（<=1.0 不启用该默认值） | 为符合条件的 unresizable App 提供默认最小比例约束 |
| `config_fixedOrientationLetterboxAspectRatio` | AOSP 默认 `0.0` | 固定方向 Letterbox 的设备默认比例策略 |
| `config_supportsSplitScreenMultiWindow` | AOSP 默认 `true` | 设备是否提供系统级分屏能力，与 App 内容是否铺满无关 |

建议从产品最终构建产物中检查这些资源的 Overlay 后值，而不是只看 `frameworks/base/core/res/res/values/config.xml` 默认文件。

可以考虑在**特定设备产品 Overlay** 中评估：

```xml
<bool name="config_letterboxIsSplitScreenAspectRatioForUnresizableAppsEnabled">
    true
</bool>
```

该配置让不可调整大小 App 的默认 Letterbox 比例参考 split 区域比例，可能改善阔折叠分屏时的横向空白；但它不是“强制把 App 拉伸到 Task Bounds”，也不能保证突破 App 自身明确的 min/max aspect ratio / fixed-orientation 限制。必须对目标 App 和常见旧 App 回归测试，避免比例改变导致 UI 被裁剪或变形。

不要把 `config_supportsNonResizableMultiWindow` 从 `0` 直接改为 `1` 当作黑边修复。它只是改变设备是否允许 non-resizable Activity 进入 multi-window，可能让更多 App 进入分屏，并不自动解决 Activity Bounds 小于 Task Bounds 的问题。

### 11.8 修复方案优先级

**方案 A：修 App（长期正确方案，优先推荐）**

如果 App 由自己维护：

1. 将 `android:resizeableActivity` 设为 `true`，删除不必要的 `screenOrientation`、`minAspectRatio`、`maxAspectRatio` 限制；
2. 按窗口而非 Display 进行布局，使用 `WindowMetrics` / `WindowSizeClass`；
3. 正确处理分屏和 Divider 拖动产生的尺寸变化、Configuration 更新；
4. 对相机、视频、SurfaceView / GL 内容单独计算 viewport / buffer crop，不把设备自然方向写死。

这是兼容折叠屏、平板和桌面窗口的根本方案。

**方案 B：设备侧对指定旧 App 强制 resize（产品兼容方案）**

对于第三方旧 App 且已确认可以被拉伸运行，可以通过平台的 per-app `FORCE_RESIZE_APP` override 让系统绕过 size-compat。先在 userdebug / eng 版本临时验证：

```bash
adb shell am compat enable FORCE_RESIZE_APP com.example.app
adb shell am force-stop com.example.app
# 再重新启动 App 并进入分屏验证
```

撤销：

```bash
adb shell am compat disable FORCE_RESIZE_APP com.example.app
adb shell am force-stop com.example.app
```

注意：该兼容性变更对 targetSdk 36 的 Android 16 行为不生效；Android 17 targetSdk 37+ 本身已有大屏限制忽略规则（但有前述例外）。该方法主要适合旧 targetSdk App 的验证和设备厂商按包名实施的兼容策略。不要在没有回归测试的情况下对全部 App 全局强制 resize。

**方案 C：允许 App 支持 size changes，但保留进入多窗口的产品策略**

对确实希望系统在尺寸变化时重新布局、但又不希望小屏手机主动进入分屏的 App，可评估：

```xml
<application android:resizeableActivity="false">
    <meta-data
        android:name="android.supports_size_changes"
        android:value="true" />
</application>
```

这是 Android 官方文档给出的“支持 resize，但仍声明不主动支持某些多窗口入口”的表达方式之一。是否符合目标设备的具体策略，需结合 targetSdk、设备阈值和当前 WindowManager 实现验证；不要把它当成所有旧 App 的通用补丁。

**方案 D：调 Letterbox 的分屏比例策略**

对无法修改、又不适合强制 resize 的旧 App，可以只在阔折叠产品 Overlay 中评估 `config_letterboxIsSplitScreenAspectRatioForUnresizableAppsEnabled=true`。这属于“调整兼容显示比例”，不是彻底解除 size-compat。对带有明确固定方向、最小 / 最大宽高比的 Activity，仍需进一步分析实际限制来源。

### 11.9 建议的最小复现 / A-B 验证流程

对同一个 APK，在普通折叠屏和阔折叠上执行同一测试，并保留四组数据：

1. App 的 `targetSdkVersion`、merged manifest（resizeable、screenOrientation、min/maxAspectRatio、supports_size_changes）；
2. 展开后 Display 尺寸、density、`smallestScreenWidthDp`；
3. 分屏后 Task Bounds 与 Activity Bounds；
4. AppCompat 状态、size compat scale、Letterbox Surface 是否存在。

然后按顺序做 A-B 测试：

| 测试 | 操作 | 结论用途 |
|---|---|---|
| A | 原 APK / 原系统策略 | 复现基线 |
| B | 同 APK 临时开启 `FORCE_RESIZE_APP`（仅适用于有效的旧 targetSdk 场景） | 黑边消失则支持 AppCompat size-compat 判断 |
| C | 将测试 APK 改成 `resizeableActivity=true`，去掉固定方向 / aspect ratio | 验证根因是否为 App 声明 |
| D | 仅改阔折叠 Overlay 的 split-screen letterbox ratio 开关 | 判断比例策略是否是主要影响因素 |
| E | 两机相同分屏比例、旋转方向、App 版本和系统 build 对照 | 排除测试条件不一致 |

如果 B/C 能消除左右黑边，同时 Stage Bounds 没有变化，基本可以确认不是 SplitLayout 的宽度计算问题，而是 Activity AppCompat / Letterbox 造成的显示区域缩小。

### 11.10 本问题的初步定位结论

结合“noresize + App 居中 + 两侧黑边”的描述，优先怀疑顺序如下：

1. App 的 `resizeableActivity=false` 与固定方向 / aspect ratio 声明使其进入 AppCompat size-compat / letterbox；
2. 阔折叠左右 Stage 的宽高比与 App 旧的固定内容比例不匹配，Activity Bounds 小于 Task Bounds；
3. 产品 Overlay 的 `config_letterboxIsSplitScreenAspectRatioForUnresizableAppsEnabled` 与普通折叠屏不同，导致两台设备的 Letterbox 比例策略不同；
4. OEM 对该包配置了 `FORCE_NON_RESIZE_APP` 或未配置 / 未生效 `FORCE_RESIZE_APP`；
5. 如果 Activity Bounds 实际铺满 Stage，则再转向 App 自身布局、Display API sandbox、SurfaceView / 相机内容比例排查。

**建议优先完成 11.4 的 Bounds 对比，再试 11.8 方案 B 做临时 A/B。** 不建议先改 `SplitLayout` 或直接移除所有 Letterbox 背景；隐藏黑边不等于 App 内容真正填满窗口。

---

## 12. 新增的兼容性源码导航

以下文件建议在本地 `android17-qpr2-release` 源码中与 `StageCoordinator` 一起跟踪：

- [ActivityRecord.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/ActivityRecord.java)
- [AppCompatController.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/AppCompatController.java)
- [AppCompatSizeCompatModePolicy.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/AppCompatSizeCompatModePolicy.java)
- [AppCompatDisplayInsets.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/AppCompatDisplayInsets.java)
- [AppCompatAspectRatioPolicy.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/AppCompatAspectRatioPolicy.java)
- [LetterboxUiController.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/LetterboxUiController.java)
- [LetterboxConfiguration.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/wm/LetterboxConfiguration.java)
- [WindowManager `config.xml`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/core/res/res/values/config.xml)
- [SizeCompatTests.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/tests/wmtests/src/com/android/server/wm/SizeCompatTests.java)

---

## 13. 最后总结：建议记住这条主线

如果只记一条系统级分屏主链路，建议记住：

```text
Launcher3 / Recents
  → SplitSelectStateController
  → SystemUiProxy.startTasks()
  → SplitScreenController
  → StageCoordinator.startTasks()
  → WindowContainerTransaction
  → WindowOrganizerController / Task hierarchy
  → ShellTaskOrganizer / StageTaskListener callbacks
  → SplitLayout + SurfaceControl + SplitScreenTransitions
  → finishEnterSplitScreen()
```

对折叠屏和大屏，再额外记住三点：

1. **展开态大屏**：主流程仍然是两个 Stage；主要变化是 Configuration、Bounds、布局方向和 App 的窗口尺寸。
2. **折叠事件**：`DeviceStateManager.FoldStateListener` 负责把折叠状态传给 StageCoordinator；`FoldLockSettingsObserver` 和 wake/sleep 生命周期决定是否在折叠后唤醒时保留最后聚焦 App 并拆分屏。
3. **App 内双栏**：通过 Jetpack WindowManager Activity Embedding 实现，与两个独立 App 的系统级 Split Screen 不是同一套机制。

真正阅读代码时，先从 `SplitSelectStateController.launchTasks()` 看用户选择如何变成两个 TaskId，再进入 `SplitScreenController` 和 `StageCoordinator.startTasks()`；接着追 `updateWindowBounds()`、`SplitLayout.applyTaskChanges()` 和 `WindowOrganizerController`。最后单独追 `onFoldedStateChanged()` 与 `dismissSplitKeepingLastActiveStage()`，就能把 Android 17 分屏的“入口—Task 组织—窗口几何—动画—折叠适配”串成完整闭环。
