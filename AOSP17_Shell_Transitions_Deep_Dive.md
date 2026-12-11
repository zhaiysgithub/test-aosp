# AOSP Android 17：Shell Transitions 从入门到源码实战

> **适用对象：** 有 Android Framework 基础、但第一次接触 WindowManager Shell 转场体系的开发者。  
> **源码基线：** Android 17。本文按 2026-12-11 可查到的 Android 17 发布信息组织；官方更新页当时将 `android17-qpr2-release` 列为最新 AOSP release branch，Android 17 发布标签包括 `android-17.0.0_r2`。实际分析定制 ROM 时，应以本地 `frameworks/base` 的分支和提交为准。  
> **核心关键词：** Shell Transitions、TransitionController、Transition、TransitionInfo、WindowContainerTransaction、SurfaceControl.Transaction、BLASTSyncEngine、TransitionHandler。

---

## 0. 先把名字搞清楚：ShellTransaction 到底是什么

在 AOSP WindowManager 的标准术语里，通常说的是 **Shell Transitions（Shell 转场）**，而不是一个可以概括整个体系的通用类 `ShellTransaction`。

实际源码里有几个名字很像、但职责完全不同的对象：

| 名称 | 可以先理解成 | 主要负责什么 |
|---|---|---|
| `Shell Transitions` | 转场调度系统 | 决定一次窗口变化由谁播放、何时播放、如何结束 |
| `Transition` | 一次转场记录 | 在 system_server 中记录参与者、起止状态、同步状态和生命周期 |
| `TransitionInfo` | 转场说明书 | 把参与转场的窗口、模式、边界、leash 等信息交给 Shell |
| `WindowContainerTransaction`（WCT） | 窗口/任务操作清单 | 修改 Task、Activity、DisplayArea 等容器的层级、Bounds、WindowingMode 等 |
| `SurfaceControl.Transaction` | 图层操作批次 | 对 Surface/Layer 批量设置位置、透明度、裁剪、层级、父子关系，然后提交 |
| `TransitionHandler` | 动画执行者 | 根据 `TransitionInfo` 对 leash 做动画，并通知转场结束 |

所以，本文会把 **Shell Transitions、WCT、SurfaceControl.Transaction** 放在同一条业务链路里讲。后续如果你在项目代码、日志或同事交流中听到“ShellTransaction”，先确认对方说的是 Shell 转场流程，还是某个 `SurfaceControl.Transaction` 变量。

## 1. 先建立一个最重要的整体认知

假设用户从桌面点开一个 App，系统需要完成这些事情：

1. 把目标 Activity 所在 Task 放到前台。
2. 计算新窗口应该出现在哪个位置、尺寸和层级。
3. 等待相关窗口完成必要的布局和绘制，避免旧画面、新画面不同步。
4. 让新窗口从屏幕外滑入，或让旧窗口淡出。
5. 动画结束后，清理临时动画层，把真实窗口层级恢复到正确状态。

这不是一个类可以单独完成的工作。Android 把它拆成两个维度：

- **窗口容器状态：** Task 在哪个父容器下面、Bounds 是多少、是否全屏/分屏/PiP、谁在前面。这是 WindowManager / ActivityTaskManager 的领域，主要通过 WCT 表达。
- **屏幕图层状态：** 一个 Surface 当前显示在哪里、透明度是多少、裁剪区域多大、处于哪个 Layer、临时挂在哪个父 Surface 下面。这是 SurfaceFlinger 图层控制领域，主要通过 `SurfaceControl.Transaction` 表达。

Shell Transitions 的价值，就是把一次业务上的窗口变化组织成一个具有明确开始、同步、动画、结束阶段的流程，让上述两类状态在视觉上协调起来。

### 一个类比

把窗口想象成一件家具：

- WCT：告诉搬家公司“把这件家具搬到哪个房间、放在哪个位置”。
- `TransitionInfo`：告诉动画人员“哪些家具要移动、从哪里移动到哪里、谁是父子关系”。
- leash：动画过程中临时套在家具外面的搬运架。
- `SurfaceControl.Transaction`：一次性提交“搬运架向左移动 20px、透明度变成 0.8、裁剪到某个矩形”等操作。
- Shell Transitions：安排搬运顺序、动画处理人员和结束清理。

**注意：** 动画时通常操作的是 leash，而不是直接让 App 自己的 View 重新布局几十次。App 仍然负责绘制自己的 buffer；Shell 更多是在合成层控制这些 buffer 对应的 Surface 如何变换。

## 2. 体系结构：哪些进程参与

```text
                 用户操作 / 系统策略
                         |
                         v
+--------------------------------------------------+
| system_server                                    |
|                                                  |
| ActivityTaskManagerService / WindowManagerService|
|        |                                         |
|        v                                         |
| TransitionController                            |
|        | 创建、收集、同步、计算目标               |
|        v                                         |
| Transition                                       |
|        |                                         |
| BLASTSyncEngine                                  |
|        | 等待参与窗口/Surface 达到同步条件         |
+--------|-----------------------------------------+
         | Binder: ITransitionPlayer
         | requestStartTransition / onTransitionReady
         v
+--------------------------------------------------+
| SystemUI 进程中的 WindowManager Shell             |
|                                                  |
| Transitions                                      |
|   | 选择 Handler、排队、合并、管理生命周期        |
|   v                                              |
| TransitionHandler                               |
|   | Default / Split / PiP / Keyguard / Remote... |
|   v                                              |
| SurfaceControl.Transaction                      |
+--------|-----------------------------------------+
         | SurfaceControl / Binder / native transaction
         v
+--------------------------------------------------+
| SurfaceFlinger                                  |
| 接收图层事务、组织 Layer 树、合成并送显           |
+--------------------------------------------------+
```

### 2.1 system_server：决定“发生了什么”

主要类位于：

`frameworks/base/services/core/java/com/android/server/wm/`

- `TransitionController`：管理转场记录、当前收集中的转场、正在播放的转场、Shell Player 注册和结束通知。
- `Transition`：表示一次逻辑转场。记录参与的 `WindowContainer`、变化前后的状态，并在同步完成后形成 `TransitionInfo`。
- `BLASTSyncEngine`：协调窗口和 Surface 的同步提交，避免只让一部分参与者先更新而造成闪烁。
- `WindowOrganizerController`：接收 Shell/Organizer 通过 Binder 发送的 WCT、转场启动和结束请求。

### 2.2 SystemUI Shell：决定“怎么播放”

主要类位于：

`frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/transition/`

- `Transitions`：Shell 侧转场总调度器。
- `DefaultTransitionHandler`：普通打开、关闭、切换和部分 Change 转场的默认处理器。
- `RemoteTransitionHandler`：把符合过滤条件的转场交给远程动画实现。
- 其他业务 Handler：例如 Split Screen、PiP、Keyguard、桌面/Freeform 等相关实现。

**不要把 Shell 等同于 SurfaceFlinger。** Shell 通常运行在 SystemUI 进程中，负责决策和提交 Surface 事务；真正的 Layer 合成由 SurfaceFlinger 完成。

## 3. 三个最重要的对象：WCT、TransitionInfo、SurfaceControl.Transaction

这是初学阶段最值得反复记忆的一节。

### 3.1 WindowContainerTransaction：修改“窗口容器模型”

类：

`frameworks/base/core/java/android/window/WindowContainerTransaction.java`

WCT 是一组要对 `WindowContainer` 执行的操作。它不是动画，也不是 SurfaceFlinger 的事务。

常见操作包括：

```java
WindowContainerTransaction wct = new WindowContainerTransaction();

// 将 Task 设置成全屏窗口模式
wct.setWindowingMode(taskToken, WINDOWING_MODE_FULLSCREEN);

// 设置 Task 的目标 Bounds；传 null 通常代表清除显式 Bounds，
// 具体语义要结合容器类型及当前分支实现判断
wct.setBounds(taskToken, targetBounds);

// 调整父子关系
wct.reparent(childToken, parentToken, true /* onTop */);

// 调整同一父容器中的 Z 顺序
wct.reorder(taskToken, true /* onTop */);
```

WCT 主要表达“系统中的任务/窗口应该是什么状态”。比如分屏时两个 Task 的 Bounds、Task 的父容器、前后台顺序等。

### 3.2 SurfaceControl.Transaction：修改“图层显示属性”

类：

`frameworks/base/core/java/android/view/SurfaceControl.java`

`SurfaceControl.Transaction` 表示一组 SurfaceControl 改动，可以先在 Transaction 对象上连续写入多条命令，最后调用 `apply()`，把这批改动作为一次事务提交。

常见操作：

```java
SurfaceControl.Transaction t = new SurfaceControl.Transaction();
try {
    t.setPosition(leash, x, y);
    t.setAlpha(leash, alpha);
    t.setMatrix(leash, dsdx, dtdx, dtdy, dsdy);
    t.setWindowCrop(leash, width, height);
    t.show(leash);
    t.apply();
} finally {
    t.close();
}
```

常见接口的含义：

| API | 作用 |
|---|---|
| `setPosition()` | 设置 Surface 的位置 |
| `setAlpha()` | 设置透明度 |
| `setMatrix()` / `setScale()` | 设置变换矩阵或缩放 |
| `setWindowCrop()` / `setCrop()` | 设置裁剪区域 |
| `setLayer()` | 设置同一父层级中的 Z 顺序 |
| `reparent()` | 调整 Surface 的父子关系 |
| `show()` / `hide()` | 显示或隐藏 Surface |
| `apply()` | 提交这批 Surface 改动 |

记忆：**WCT 是 Task/WindowContainer 维度；SurfaceControl.Transaction 是 Surface/Layer 维度。** 一个设置了 Task Bounds，不代表你已经完成了所有动画帧上的 Surface 变换；一个改变了 Surface 位置，也不代表 Task 的 WindowConfiguration 就已经改成了目标状态。

### 3.3 TransitionInfo：把“这次转场的事实”交给 Shell

类：

`frameworks/base/core/java/android/window/TransitionInfo.java`

它是 system_server 向 Shell 描述转场内容的重要载体。重点看：

- `getType()`：整次转场的类型，例如 OPEN、CLOSE、CHANGE 等。
- `getFlags()`：整次转场的附加标记。
- `getChanges()`：本次转场中各个参与容器的变化集合。
- `getRoots()` / Root：转场根节点、显示器和根 leash 等信息。

每个 `TransitionInfo.Change` 通常值得关注：

- `getMode()`：该参与者是 OPEN、CLOSE、TO_FRONT、TO_BACK 还是 CHANGE。
- `getFlags()`：该参与者的特殊标志，例如是否是非 App 窗口等。
- `getLeash()`：Shell 动画期间操作的 SurfaceControl。
- `getStartAbsBounds()` / `getEndAbsBounds()`：变化前后的绝对边界。
- `getParent()`：参与者在转场信息中的父关系。
- `getTaskInfo()`：如果它对应 Task，可以取得 Task 信息。

一个细节：**Transition 的整体 type 和某一个 Change 的 mode 不是一个东西。** 一次转场整体是 CHANGE，不代表其中所有参与者的 mode 都是 CHANGE；一次 Task 打开流程里，也可能同时有旧 Task 关闭、新 Task 打开、桌面层级变化等多个 Change。

### 3.4 Transition Token：标识一次转场

转场通常通过 `IBinder` token 在 system_server 与 Shell 之间关联。它不是 TaskId，也不是 SurfaceControl 的 native 指针。

调试时应把 token 和 `TransitionInfo.getDebugId()` 区分开：前者用于流程关联，后者更多用于调试和 trace 展示。

### 3.5 leash：为什么不直接操作 App 的原始 Surface

Shell 需要在动画期间控制参与者的位置、透明度和裁剪，但又不能让一次临时动画把正常 Surface 层级永久破坏。

因此转场体系会提供动画 leash：

```text
动画前：
Parent
  └── App Surface

动画期间：
Transition Root
  └── Animation Leash   <-- Shell 动画主要操作这里
        └── App Surface

动画结束：
Parent
  └── App Surface       <-- 恢复正常层级
```

实际层级会随 Task、Activity、Display、嵌入式窗口等目标类型变化，不应把上图当成所有转场都完全相同的树形结构。分析具体问题时，结合 `TransitionInfo.Change.getLeash()` 和 Winscope Layer Tree 看实际父子关系。

## 4. 一次 Shell Transition 的完整时序

先看最常见的普通 App 打开场景。这里把“转场请求”和“转场真正 ready”分开，是理解源码的关键。

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户/Launcher
    participant WM as ATMS/WMS (system_server)
    participant TC as TransitionController
    participant Tr as Transition
    participant Sync as BLASTSyncEngine
    participant Player as ITransitionPlayer
    participant Shell as Transitions (SystemUI)
    participant Handler as TransitionHandler
    participant SF as SurfaceFlinger

    User->>WM: 启动 Activity / 改变 Task 状态
    WM->>TC: 创建或请求 Transition
    TC->>Tr: startCollecting + collect participants
    TC->>Player: requestStartTransition(token, requestInfo)
    Player->>Shell: requestStartTransition()
    Shell->>Shell: handler.handleRequest()
    Shell->>WM: WindowOrganizer.startTransition(token, optional WCT)
    WM->>Tr: start() / 标记 ready 条件
    Tr->>Sync: 开始同步参与窗口的 Surface 更新
    Sync-->>Tr: onTransactionReady(syncId, transaction)
    Tr->>Tr: calculateTargets + calculateTransitionInfo
    Tr->>Player: onTransitionReady(token, info, startT, finishT)
    Player->>Shell: onTransitionReady()
    Shell->>Shell: 入队、分配 track、选择 handler
    Shell->>Handler: startAnimation(info, startT, finishT, callback)
    Handler->>SF: startT.apply()
    loop 动画每一帧
        Handler->>SF: leash 的位置/矩阵/alpha 等 Transaction.apply()
    end
    Handler->>Shell: finishCallback.onTransitionFinished(wct)
    Shell->>SF: 应用 finishT
    Shell->>WM: WindowOrganizer.finishTransition(token, wct)
    WM->>Tr: finishTransition + 清理
```

### 4.1 阶段 A：创建和收集参与者（Collect）

当用户启动 App、切换 Task、进入分屏、退出 PiP 或发生显示区域变化时，ATMS/WMS 会根据业务路径创建/请求 Transition。

`TransitionController` 管理当前 Transition，并通过 `Transition.collect()` 等方法收集参与的 `WindowContainer`。参与者可能是 Task、ActivityRecord、DisplayContent、Wallpaper 等，不是简单地只收集一个 Activity。

**为什么先收集？** 因为一次视觉变化可能同时影响多个窗口。系统需要知道哪些对象属于同一组变化，才能统一计算起点、终点和同步条件。

### 4.2 阶段 B：Shell 收到“启动请求”（requestStartTransition）

`TransitionController.requestStartTransition()` 会调用注册的 `ITransitionPlayer`，通知 Shell 有一个转场需要处理。传递的信息包括 Transition 类型、触发 Task 信息、RemoteTransition 等请求信息。

注意：此时 Shell 收到的主要是“请求”，不是完整的最终动画参与者清单。真正可用于动画的 `TransitionInfo` 通常要等 system_server 完成同步计算之后才传过来。

Shell 侧 `Transitions.requestStartTransition()` 会让各个 `TransitionHandler.handleRequest()` 按优先级尝试认领请求。某些 Handler 会返回 WCT，Shell 再通过 `WindowOrganizer.startTransition(token, wct)` 把这批容器操作交给 WM。

### 4.3 阶段 C：等待同步（BLAST Sync）

窗口的任务层级发生变化，并不意味着新窗口的 buffer 已经准备好。如果 WMS 立即把新旧 Surface 显示出来，可能出现黑帧、旧内容残留、窗口位置先变化而内容后变化等现象。

因此 Transition 会通过 `BLASTSyncEngine` 做同步协调。粗略理解为：把这次变化涉及的窗口放进同一个同步组，等待相关 Surface 的更新达到可提交条件，然后汇总成一份 SurfaceControl Transaction。

这一阶段会受到应用绘制、窗口可见性、Surface 更新、同步组 ready 条件和超时机制影响。

**注意：** BLASTSyncEngine 解决的是窗口/Surface 更新的同步提交问题；它不负责决定动画曲线，也不负责逐帧移动 leash。逐帧动画是在 Shell Handler 里完成的。

### 4.4 阶段 D：构造 TransitionInfo 并发送给 Shell

当 `Transition.onTransactionReady()` 被调用后，system_server 会：

1. 校验同步 ID 和当前状态。
2. 提交可见性等必要状态。
3. 根据收集到的参与者计算真正需要动画的 targets。
4. 构造 `TransitionInfo`，包含 Change、mode、bounds、leash、root 等信息。
5. 构造/准备 `startTransaction` 和 `finishTransaction`。
6. 调用 `ITransitionPlayer.onTransitionReady(token, info, transaction, finishTransaction)`。

这里要特别记住：**Shell 到这一步才拿到可直接用于执行动画的主要输入。**

### 4.5 阶段 E：Shell 选择 Handler 并播放动画

Shell 的 `Transitions.onTransitionReady()` 接收 token、info、startT、finishT 后，创建/更新内部 `ActiveTransition`，放入对应的 ready 队列，并根据 track 处理并发与顺序。

随后 `playTransition()` 会调用 `TransitionHandler.startAnimation()`。Handler 根据 `TransitionInfo` 判断哪些 Change 需要动画，读取 leash 和目标 Bounds，然后使用 `SurfaceControl.Transaction` 对 leash 做属性变更。

### 4.6 阶段 F：动画结束和清理

动画执行完成后，Handler 必须在主线程回调 `TransitionFinishCallback`。

Shell 的收尾逻辑大体包括：

1. 合并需要在结束时应用的事务。
2. 应用 `finishTransaction`，恢复临时 reparent、Layer、alpha、crop 等状态。
3. 释放转场过程持有的 Surface 引用。
4. 调用 `WindowOrganizer.finishTransition(token, wct)` 通知 system_server。
5. system_server 完成 Transition 生命周期、窗口可见性和后续清理。

这解释了一个常见现象：**画面上的动画看起来已经结束，不代表整个 Transition 对象已经完成清理。** 如果 Handler 忘记回调，Shell 队列和 WM 状态就可能一直被占用。

## 5. 源码逐个看：建议按这条路线阅读

建议不要一上来从整个 WMS 搜索所有 `Transaction`。先从转场主干读，再向下钻到 Surface 层。

### 5.1 `WindowOrganizer.java`：Shell 与 WM Core 的入口

路径：

`frameworks/base/core/java/android/window/WindowOrganizer.java`

重点方法：

- `registerTransitionPlayer()`：把 Shell 的 `ITransitionPlayer` 注册到系统。
- `startNewTransition(type, wct)`：创建并启动一个新 Transition。
- `startTransition(token, wct)`：启动一个已经创建的 Transition。
- `finishTransition(token, wct)`：通知系统某次 Transition 已经播放完成。
- `shareTransactionQueue()`：让 Shell 使用 WM 的 transaction apply token，协调双方的事务提交顺序。

`WindowOrganizer` 是一个 Framework 侧入口，底层会通过 `IWindowOrganizerController` Binder 到 system_server 的 `WindowOrganizerController`。

### 5.2 `WindowContainerTransaction.java`：WCT 数据结构

路径：

`frameworks/base/core/java/android/window/WindowContainerTransaction.java`

建议重点看：

- `mChanges`：按容器 token 组织的属性变更。
- `mHierarchyOps`：有顺序要求的层级操作，例如 reparent、reorder、启动/移除 Task 等。
- `setBounds()`、`setWindowingMode()`、`setFocusable()`。
- `reparent()`、`reorder()`、`removeTask()` 等 HierarchyOp。
- `writeToParcel()` / `CREATOR`：理解它如何通过 Binder 传输。

不要只看 Builder 方法；要继续跟到 system_server 的 `WindowOrganizerController` 如何解析 WCT 并调用相应 WindowContainer 操作。

### 5.3 `TransitionController.java`：转场总控

路径：

`frameworks/base/services/core/java/com/android/server/wm/TransitionController.java`

重点关注：

- 创建 Transition、切换 collecting/playing 状态的入口。
- `registerTransitionPlayer()`：记录 Shell Player，并监听 Binder death。
- `requestStartTransition()`：调用 `ITransitionPlayer.requestStartTransition()`。
- `collect()` / `collectExistenceChange()`：把窗口容器加入当前 Transition。
- `moveToPlaying()`：从 collecting 移到 playing。
- `finishTransition()`：从 playing 集合移除并调用 Transition 的结束逻辑。
- `SYNC_METHOD`：查看当前分支选择 BLAST 同步还是其他同步模式。

建议重点搜索 `mTransitionPlayer`、`requestStartTransition`、`moveToCollecting`、`moveToPlaying` 和 `finishTransition`。

### 5.4 `Transition.java`：一次转场的核心记录

路径：

`frameworks/base/services/core/java/com/android/server/wm/Transition.java`

重点关注：

- 状态常量：PENDING、COLLECTING、STARTED、PLAYING、ABORT、FINISHED 等。
- `startCollecting()`：启动同步收集。
- `start()`：Transition 正式开始；即使参与者已经绘制完成，也需要正式启动后才能进入 ready 流程。
- `collect()`：记录参与容器和变化前的状态。
- `setReady()` / ReadyTracker 相关逻辑：表示参与者或 ready group 达到准备条件。
- `onTransactionReady()`：BLASTSyncEngine 回调入口，计算 targets 和 TransitionInfo。
- `calculateTargets()` / `calculateTransitionInfo()`：把内部 WindowContainer 状态转化为 Shell 可以消费的数据。
- `buildFinishTransaction()` / cleanup 相关逻辑：准备动画结束后的恢复和清理事务。
- `finishTransition()`：WM Core 最终结束这次 Transition。

理解 `Transition.java` 的关键是：它不是动画播放器，而是**记录变化、同步变化、计算变化并把动画所需信息交给 Shell**。

### 5.5 `BLASTSyncEngine.java`：理解为什么要等

路径：

`frameworks/base/services/core/java/com/android/server/wm/BLASTSyncEngine.java`

建议看：

- `startSyncSet()`：创建同步组。
- SyncGroup 如何追踪参与者。
- 参与者何时被认为 ready。
- 如何把各个 Surface 的 pending transaction 合并。
- 超时后如何避免同步流程永久卡住。
- `TransactionReadyListener.onTransactionReady()` 如何回调到 `Transition`。

先掌握“同步组收集多个 Surface 更新，最终交付一个可提交的 Transaction”即可，不必一开始钻进每个 Surface 的 buffer fence 细节。

### 5.6 `Transitions.java`：Shell 侧的转场总调度器

路径：

`frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/transition/Transitions.java`

重点方法：

- `onInit()`：Shell 初始化时共享 transaction queue，并注册 `ITransitionPlayer`。
- `TransitionPlayerImpl`：Binder 回调实现，把请求切到 Shell 主执行器。
- `requestStartTransition()`：接收 WM 的请求，分发 `handleRequest()`。
- `onTransitionReady()`：接收完整 TransitionInfo、startT、finishT。
- `dispatchReady()` / `processReadyQueue()`：管理 ready 队列和 track。
- `playTransition()`：设置动画层级并调用 Handler。
- `dispatchTransition()`：逐个询问 Handler 是否接管动画。
- `onFinish()`：合并结束事务、应用 finishT、释放 surfaces、通知 WM finish。
- `TransitionHandler` 接口：定义 Handler 的动画、merge、abort 等协议。

Shell 的状态机和 WM Core 的状态机不是同一套。WM Core 管理窗口变化和同步状态；Shell 管理动画排队、播放、合并与结束。

### 5.7 `DefaultTransitionHandler.java`：看懂一次真实动画

路径：

`frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/transition/DefaultTransitionHandler.java`

先读 `startAnimation()`，再跟：

- 如何遍历 `TransitionInfo.getChanges()`。
- 如何识别 Task、Wallpaper、非 App Window。
- 如何读取 `change.getLeash()`。
- 如何用 startTransaction 设置初始位置和 crop。
- 如何通过 `TransactionPool` 复用 SurfaceControl.Transaction。
- 每帧如何设置 Matrix / Alpha 并调用 apply。
- 动画完成后何时调用 finishCallback。

默认 Handler 不等于所有转场的处理器。分屏、PiP、Keyguard、Recents 或 RemoteTransition 场景可能由更专门的 Handler 接管。

## 6. startTransaction、finishTransaction 和逐帧 Transaction 的区别

这是实际排查黑屏、闪烁和动画结束后窗口位置异常时最有用的知识点。

| 事务 | 从哪里来 | 谁负责 apply | 作用时机 | 典型内容 |
|---|---|---|---|---|
| `startTransaction` | WM Core 在转场 ready 时准备 | Handler 负责应用 | 动画开始前 | 初始显示状态、初始位置、根层级、裁剪等 |
| `finishTransaction` | WM Core 根据目标层级和结束状态准备 | Transition 系统在 finish callback 后应用 | 动画结束时 | 恢复原父层级、Layer、alpha、crop 等 |
| 动画帧 Transaction | Handler 自己创建或从 TransactionPool 获取 | Handler 每帧提交 | 动画过程中 | 当前帧 leash 的 matrix、position、alpha、crop 等 |

可以这么记：

- startT：把画面摆到动画正确的起点。
- frameT：从起点逐帧变换到终点。
- finishT：清除临时动画状态，把 Surface 交还给正常窗口层级管理。

**非常重要的接口约定：** `TransitionHandler.startAnimation()` 的注释明确要求 Handler 应用 `startTransaction`；`finishTransaction` 则由 Transition 系统在 finish callback 后负责应用。不要在自定义 Handler 里擅自提前 apply finishT，否则可能导致动画还没播放完，leash 就被 reparent 或恢复了。

### 6.1 为什么还有 `shareTransactionQueue()`

`WindowOrganizer.shareTransactionQueue()` 会取得 WM 的 apply token，并设置为 `SurfaceControl.Transaction` 的默认 apply token。

它的目的不是让 system_server 和 SystemUI 共用同一个 Java Transaction 对象，而是让两边提交的 Surface 事务遵循可协调的队列顺序。Shell Transitions 初始化时调用它，是为了让 WM Core 和 Shell 在一次转场中协调多个 Surface 事务。

### 6.2 为什么动画每一帧都操作 leash

动画 Handler 需要在每一帧更新位置、透明度和矩阵。如果直接对 App 的根 Surface 或 Window 的底层 Surface 做不受控的 reparent，很容易破坏 WindowManager 正常管理的 Surface 层级。

leash 为动画提供了一个临时控制层：Shell 动 leash，App 继续画自己的内容，合成器把二者组合起来。

## 7. 实战一：用源码跟踪一次 App 打开动画

### 7.1 准备源码和搜索入口

在 AOSP 根目录执行：

```bash
# 确认当前 frameworks/base 所在分支和提交
 git -C frameworks/base branch --show-current
 git -C frameworks/base rev-parse --short HEAD
 git -C frameworks/base describe --tags --always

# 找出主干实现文件
rg -n "requestStartTransition|registerTransitionPlayer|finishTransition" \
  frameworks/base/services/core/java/com/android/server/wm/TransitionController.java

rg -n "onTransactionReady|calculateTransitionInfo|buildFinishTransaction" \
  frameworks/base/services/core/java/com/android/server/wm/Transition.java

rg -n "onTransitionReady|playTransition|dispatchTransition|onFinish|startAnimation" \
  frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/transition/Transitions.java

rg -n "startAnimation|setMatrix|setAlpha|TransactionPool|finishCallback" \
  frameworks/base/libs/WindowManager/Shell/src/com/android/wm/shell/transition/DefaultTransitionHandler.java
```

如果当前源码没有 `rg`，可用 `grep -Rni` 替代。

### 7.2 在关键位置设置断点

推荐按调用顺序设置断点：

1. `TransitionController.requestStartTransition()`
2. `Transitions` 内 `TransitionPlayerImpl.requestStartTransition()`
3. `Transitions.requestStartTransition()`
4. `Transition.start()` / ReadyTracker 相关方法
5. `Transition.onTransactionReady()`
6. `TransitionPlayerImpl.onTransitionReady()`
7. `Transitions.onTransitionReady()`
8. `Transitions.playTransition()`
9. `DefaultTransitionHandler.startAnimation()` 或实际命中的业务 Handler
10. `SurfaceControl.Transaction.apply()`
11. `Transitions.onFinish()`
12. `WindowOrganizer.finishTransition()` / `TransitionController.finishTransition()`

调试时要记录三个信息：

- Transition token / debugId：确认所有日志属于同一次转场。
- `TransitionInfo` 的 type、changes、mode、leash、start/end bounds：确认 Shell 收到了什么。
- startT / finishT 的事务 ID和关键属性：确认起点与终点事务是否正确。

### 7.3 触发场景

在设备上准备一个可启动的测试 Activity，执行普通启动：

```bash
adb shell am start -n your.package.name/.YourActivity
```

再分别测试：

- 从 App A 切换到 App B。
- Home 和最近任务之间切换。
- 进入/退出分屏。
- 进入/退出 PiP。
- 折叠屏展开/折叠，观察 Display/Task bounds 变化。

每个场景触发的 Transition type、参与者和 Handler 不一定相同。不要拿一次普通 OPEN 的调用链，直接套到 PiP 或分屏所有场景上。

## 8. 实战二：理解一个最小 TransitionHandler

下面示例用于理解 Shell 内部 Handler 的工作方式。它是**框架/Shell 内部代码示意**，不是普通第三方 App 可直接调用的公开 API。`Transitions`、相关权限和部分 WindowOrganizer 接口在 AOSP 中属于隐藏或系统级接口；落地时应以当前 Android 17 分支的接口签名和 Shell 执行器约束为准。

```java
public final class DemoTransitionHandler implements Transitions.TransitionHandler {
    private final TransactionPool mTransactionPool;
    private final ShellExecutor mMainExecutor;

    public DemoTransitionHandler(
            TransactionPool transactionPool,
            ShellExecutor mainExecutor) {
        mTransactionPool = transactionPool;
        mMainExecutor = mainExecutor;
    }

    @Override
    public boolean startAnimation(
            IBinder transition,
            TransitionInfo info,
            SurfaceControl.Transaction startTransaction,
            SurfaceControl.Transaction finishTransaction,
            Transitions.TransitionFinishCallback finishCallback) {

        // 1. 先应用 WM 交给 Shell 的起始状态。
        startTransaction.apply();

        // 2. 从 TransitionInfo 找到本次真正要动画的参与者。
        final ArrayList<SurfaceControl> leashes = new ArrayList<>();
        for (int i = 0; i < info.getChanges().size(); i++) {
            TransitionInfo.Change change = info.getChanges().get(i);
            if (change.getLeash() == null) continue;
            if (!TransitionInfo.isIndependent(change, info)) continue;
            leashes.add(change.getLeash());
        }

        // 3. 这里省略 ValueAnimator 的具体曲线。
        //    每一帧从 TransactionPool 获取事务，更新 leash，再 apply。
        //    例如：t.setAlpha(leash, alpha); t.setPosition(leash, x, y); t.apply();
        //    使用完后必须 release 回 TransactionPool。

        // 4. 动画全部结束后，切回 Shell 主线程回调。
        mMainExecutor.execute(() -> {
            // 不要在这里提前 apply finishTransaction。
            // finishTransaction 由 Transitions 收尾逻辑负责应用。
            finishCallback.onTransitionFinished(null /* wct */);
        });

        return true; // true 表示本 Handler 接管了该转场
    }
}
```

### 8.1 这段代码最重要的不是动画曲线，而是协议

- 返回 `true`：表示 Handler 已接管，后续应负责完成动画和回调。
- 返回 `false`：表示不接管，Transitions 会继续尝试其他 Handler。
- `startTransaction`：要在动画开始前应用。
- `finishTransaction`：由 Transition 系统在结束阶段应用，不应擅自提前提交。
- `finishCallback`：必须按接口约定在 Shell 主线程回调，而且每个被接管的转场都必须最终结束或走 abort/consumed 清理路径。
- leash：优先操作 `TransitionInfo.Change.getLeash()`，不要把普通 App 的 View 当作 Shell 转场控制对象。
- TransactionPool：高频动画帧不要无节制地创建 native Transaction；池化后也必须按 acquire/release 规则归还。

上面的示例只展示了 `startAnimation()` 主协议。生产代码还需要正确实现 merge、abort、取消动画、surface release、线程切换、动画超时和异常收尾等逻辑。

## 9. 实战三：如何抓日志和 Trace

### 9.1 先抓 Logcat

```bash
adb logcat -c
adb logcat -v threadtime | grep -E \
  "ShellTransitions|WM_SHELL_TRANSITIONS|WM_DEBUG_WINDOW_TRANSITIONS|WindowManager|ActivityTaskManager|BLASTSyncEngine"
```

不同 userdebug/eng/user 构建的日志级别和 ProtoLog 开关可能不同。如果没有看到详细 ProtoLog，不要直接判断转场没发生。

### 9.2 dumpsys 看窗口与任务状态

```bash
adb shell dumpsys window
adb shell dumpsys activity activities
```

重点确认：

- Task 是否真的进入目标父容器。
- 当前 WindowingMode 是否是预期模式。
- Task/Activity 的 Bounds 是否正确。
- 目标窗口是否可见、是否完成绘制。
- 是否存在被遮挡、Starting Window、Display rotation 等其他参与者。

### 9.3 慢放动画

为了观察闪烁和中间帧，可以临时调大系统动画倍率：

```bash
adb shell settings put global transition_animation_scale 5.0
```

测试完成恢复：

```bash
adb shell settings put global transition_animation_scale 1.0
```

注意：动画倍率影响全局动画体验，不要把调试设置留在交付设备上。个别 Handler 可能有自己的特殊时序，倍率也不一定等比例影响所有内部动画。

### 9.4 用 Winscope 看 Transition Trace

推荐把 Winscope 作为分析 Shell Transition 的主力工具之一。官方文档说明，Transitions viewer 可以查看 system_server 和 Shell 两侧的转场数据。

重点字段：

| 字段 | 你应该问的问题 |
|---|---|
| `Type` | 这次到底是 OPEN、CLOSE、CHANGE，还是自定义转场？ |
| `Send Time` | WM 什么时候把转场发给 Shell？ |
| `Dispatch Time` | Shell 什么时候真正派发给 Handler？ |
| `Duration` | 从开始播放到结束耗时多少？ |
| `Status` | PLAYED、ABORTED 还是 MERGED？ |
| `handler` | 最终是谁处理的？ |
| `createTimeNs` / `finishTimeNs` | WM 侧创建和结束的时间分别是什么？ |
| `startTransactionId` / `endTransactionId` | 起始和结束 Surface 事务对应哪一批 Layer 更新？ |
| `targets` | 哪些窗口/Layer 真正参与了动画？ |

建议同时打开：

1. Transition Trace：看请求、派发、播放、合并和结束。
2. WindowManager State：看 Task、Window、WindowingMode 和 Bounds。
3. SurfaceFlinger Layers：看 Layer 树、父子关系、可见性和 leash。
4. Perfetto 时间线：看应用绘制、主线程调度、Shell 动画线程和 SurfaceFlinger 的时间是否互相阻塞。

不要只凭肉眼看到“动画卡顿”就认定是 Shell 动画慢。也可能是 App 首帧绘制慢、BLAST 等待时间长、Surface transaction 提交晚，或者 SurfaceFlinger 合成/显示链路出现问题。

## 10. 常见问题定位：按现象反推链路

最有效的排查方式不是一上来改动画代码，而是先判断卡在哪个阶段。

### 10.1 有窗口变化，但没有转场动画

排查顺序：

1. `Transitions.ENABLE_SHELL_TRANSITIONS` 是否启用，当前设备是否走该路径。
2. Shell 是否成功注册 `ITransitionPlayer`。
3. `TransitionController.requestStartTransition()` 是否执行。
4. Shell 是否收到 request，Handler 是否认领。
5. `onTransitionReady()` 是否到达，是否被判定为 no-animation / order-only / invisible。
6. 最终 Handler 是不是你以为的那个 Handler。

不要只看 `persist.wm.debug.shell_transit`。Android 17 不同设备类型/构建配置可能有默认值或额外条件；必须结合当前分支的 `getShellTransitEnabled()` 实现确认。

### 10.2 Transition 一直停在等待阶段，动画迟迟不开始

重点排查：

- `Transition` 是否已进入 collecting，是否正式 start。
- ReadyTracker 的条件是否全部满足。
- 参与者是否有窗口未完成绘制或 Surface 未 ready。
- BLASTSyncEngine 是否超时，是否发生 sync group 卡住。
- 是否有其他 Transition/Display 变化使当前流程延后。

建议从 `Transition.startCollecting()`、`Transition.start()`、ReadyTracker 和 `onTransactionReady()` 这几个位置加日志。**如果 `onTransactionReady()` 根本没有进入，先不要调 Shell Handler。**

### 10.3 已经收到 onTransitionReady，但 Handler 没有启动

检查：

- token 是否进入 Shell 的 pending/known transition 集合。
- 是否被 track 排队。
- 是否因为 SYNC 类型而等待其他 track 清空。
- Handler 列表的优先级和 `handleRequest()` 返回值。
- 是否有前一个 active transition 一直没 finish。

Android 17 Shell 可能支持多个 track 并行，但同一 track 内仍然需要遵守相应的串行/合并规则；涉及多个 active track 的同步型转场可能需要等待先前动画完成。

### 10.4 动画开始了，但画面不动 / 位置跳变

优先检查：

- `startTransaction.apply()` 是否被调用。
- Handler 操作的是不是 `change.getLeash()`，而不是错误的 Surface。
- `TransitionInfo.Change` 是否真的包含你想动画的 Task/Activity。
- 设置的是绝对坐标还是相对 parent 坐标。
- 有没有忽略 `TransitionInfo.Root` 的 offset。
- 有没有被后续一笔 SurfaceControl.Transaction 覆盖。
- 每帧 Transaction 是否真的 apply，动画更新是否运行在正确执行器上。

### 10.5 动画结束后黑屏、闪屏或窗口层级错乱

重点检查：

- 是否漏调 `finishCallback`。
- 是否在错误线程回调。
- 是否提前 apply `finishTransaction`。
- finishT 是否包含把 leash reparent 回原父层级的操作。
- 动画结束后有没有继续修改已经交还给 WM 的 leash。
- merge/abort 时，incoming transition 的 startT / finishT 是否正确合并或清理。
- Surface 是否被重复 release，或仍被异步 Animator 持有。

### 10.6 转场卡顿，但动画代码看起来没问题

把耗时拆成：

```text
总转场体验
  = WM 创建/收集耗时
  + 等待窗口和 BLAST 同步耗时
  + Shell 等待队列耗时
  + Handler 动画耗时
  + SurfaceFlinger 提交/合成/显示耗时
```

用 Winscope 的 Send/Dispatch/Duration 时间和 Perfetto 线程时间线来拆分，而不是只统计 `ValueAnimator` 的 duration。

### 10.7 分屏、折叠屏或自由窗口的 Bounds 错误

这类问题尤其要把容器状态和 Surface 状态分开：

1. 先检查 WCT 是否写入了正确 Task Bounds / WindowingMode / parent。
2. 检查 `TransitionInfo.Change.getStartAbsBounds()` 和 `getEndAbsBounds()` 是否符合预期。
3. 检查 `positionInParent`、`getRootOffset()` 和 `getParent()`，明确使用的是屏幕绝对坐标还是父容器局部坐标。
4. 检查 leash 的 `setPosition()`、`setWindowCrop()` 和 matrix 是否与目标 Bounds 一致。
5. 检查动画完成时 finishT 是否把临时变换复位到正确层级。

例如：如果 Task 的目标 Bounds 已经正确，但动画时仍出现偏移，优先看 Shell 对 leash 的坐标计算；如果 Task Bounds 自身就错了，应该先追 WCT、TaskOrganizer、DisplayArea 和 WindowConfiguration，不要仅在动画里补偿偏移。

## 11. 事务、状态机和常见误区

### 11.1 WM Transition 状态和 Shell Transition 状态不是同一个状态机

WM Core 侧常见状态包括：

```text
PENDING -> COLLECTING -> STARTED -> PLAYING -> FINISHED
                                      \-> ABORT
```

Shell 侧更接近：

```text
PENDING -> READY -> ACTIVE -> FINISH
                   \-> MERGED
                   \-> ABORTED
```

这是帮助阅读源码的概念图，不是完整枚举清单。实际分支还可能包含 merged list、track、sync 队列、remote takeover 等细节。

### 11.2 `TRANSIT_CHANGE` 和 `Change#getMode()` 不要混为一谈

- `TransitionInfo.getType()`：整次转场的类型。
- `TransitionInfo.Change.getMode()`：某个参与者在这次转场中的变化模式。

调试时两个都要打印。

### 11.3 `finishTransaction` 不等于动画最后一帧的事务

动画最后一帧通常仍然是 Handler 自己构造的 SurfaceControl.Transaction。finishT 是 WM Core 提前准备的收尾事务，通常用于恢复层级和临时属性。

### 11.4 `TransitionInfo` 不等于 WCT

TransitionInfo 是“发生了什么”的描述；WCT 是“我要对窗口容器做什么操作”的请求。一个是信息载体，一个是操作集合。

### 11.5 Shell Transitions 不负责 App 的 View 绘制

App 仍通过 ViewRootImpl、RenderThread/HWUI 等链路绘制 buffer。Shell 转场一般在合成层对 Surface 做几何/透明度等变换。遇到内容本身不正确，要继续排查 App 绘制和配置变更，不能都归到 Shell。

## 12. 推荐的源码阅读顺序和练习

### 第一轮：先建立闭环

1. `WindowOrganizer.java`：看 Shell 如何 start/finish。
2. `TransitionController.java`：看 WM Core 如何创建、请求和结束。
3. `Transition.java`：看 collect、ready、onTransactionReady。
4. `Transitions.java`：看 Shell 如何接收、排队和派发。
5. `DefaultTransitionHandler.java`：看 leash 如何被动画。

目标：能不看文档，自己画出“请求 → 收集 → 同步 → ready → Handler → finish”的时序图。

### 第二轮：针对问题向下挖

- 等待时间长：`BLASTSyncEngine` / ReadyTracker。
- 动画错误：`TransitionInfo` / `TransitionHandler` / `SurfaceControl.Transaction`。
- 分屏和 PiP：对应业务 Handler、TaskOrganizer 和 WCT。
- 动画完成卡住：`Transitions.onFinish()` / `WindowOrganizer.finishTransition()` / `TransitionController.finishTransition()`。
- Surface 层级问题：`Transition.java` 中创建/恢复 leash 的逻辑，加 Winscope Layer Tree。

### 第三轮：做三个小练习

**练习 A：普通 OPEN**  
启动一个 Activity，打印 Transition type、每个 Change 的 mode、start/end bounds 和 leash 名称。确认最终哪个 Handler 接管。

**练习 B：分屏调整 Bounds**  
进入分屏，调整分割线，比较 WCT 目标 Bounds、TransitionInfo 的 end bounds 和 leash 的 position/crop。把 Task 层级变化和 Surface 图层变化分开记录。

**练习 C：人为制造 Handler 延迟**  
在测试 Handler 中临时延迟 finish callback（只在 userdebug 测试机上进行），观察同一 track 后续 Transition 是否排队，以及 Winscope 中 Duration/Dispatch 的变化。测试后立即恢复，避免把系统转场队列长期阻塞。

## 13. 最后用一句话把全链路串起来

**ATMS/WMS 通过 TransitionController 和 Transition 记录“哪些窗口正在发生变化”；BLASTSyncEngine 保证相关 Surface 更新达到同步条件；system_server 把 TransitionInfo、startT 和 finishT 交给 SystemUI Shell；Shell 的 Transitions 选择 TransitionHandler，Handler 通过 SurfaceControl.Transaction 操作 leash 播放动画；动画完成后 Shell 应用 finishT 并调用 WindowOrganizer.finishTransition，最后由 WM Core 完成状态和资源清理。**

只要把这条主线真正弄明白，再看分屏、PiP、折叠屏旋转、桌面模式、远程动画等复杂场景，就只是“谁创建 Transition、哪些容器参与、哪个 Handler 接管、WCT 改了什么、leash 怎么动”的差异。

---

## 14. 官方源码与资料索引

以下是最值得收藏的源码入口。浏览器链接使用 AOSP Gitiles；在本地分析时，建议直接跳转到当前 checkout 的 Android 17 分支，避免 `main` 与 release/QPR 分支之间有实现差异。

| 文件/文档 | 用途 |
|---|---|
| [TransitionController.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/wm/TransitionController.java) | system_server 转场总控 |
| [Transition.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/wm/Transition.java) | 单次转场状态、参与者、同步结果 |
| [BLASTSyncEngine.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/wm/BLASTSyncEngine.java) | Surface 同步机制 |
| [Transitions.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/libs/WindowManager/Shell/src/com/android/wm/shell/transition/Transitions.java) | Shell 调度和 Handler 协议 |
| [DefaultTransitionHandler.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/libs/WindowManager/Shell/src/com/android/wm/shell/transition/DefaultTransitionHandler.java) | 默认动画执行实现 |
| [WindowOrganizer.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/window/WindowOrganizer.java) | Shell 和 WM Core 的 Organizer 入口 |
| [WindowContainerTransaction.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/window/WindowContainerTransaction.java) | 窗口容器事务 |
| [TransitionInfo.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/window/TransitionInfo.java) | 转场信息结构 |
| [SurfaceControl.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/view/SurfaceControl.java) | SurfaceControl 与 Transaction |
| [AOSP Shell transitions / Winscope](https://source.android.com/docs/core/graphics/winscope/analyze/shell) | Transition Trace 字段及分析方式 |
| [AOSP 版本与分支更新](https://source.android.com/docs/whatsnew/site-updates) | 确认最新 release branch |
| [AOSP Build IDs / Tags](https://source.android.google.cn/docs/setup/reference/build-numbers) | 确认 Android 17 tag 和 build ID |

> **分支提醒：** 上表源码链接指向 Gitiles `main` 便于直接浏览主干实现；Android 17 的产品问题请以你的 `android17-qpr2-release`、`android17-release` 或厂商同步分支中的实际代码为最终依据。Android 17 中 Shell Transitions 的主干概念和阅读路线相同，但 QPR/厂商分支可能调整具体方法签名、feature flag、Handler 列表和动画实现。
