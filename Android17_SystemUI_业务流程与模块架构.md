# AOSP Android 17 SystemUI 业务流程与模块架构

> **源码基线**：AOSP `frameworks/base` 的 `android17-qpr2-release` 分支（Android 17 QPR2）。Android 17 QPR2 于 2026-12-03 发布到 AOSP。  
> **适用范围**：AOSP Phone/平板形态的基础 SystemUI。厂商项目可能通过 overlay、Dagger module、资源开关或 vendor component 增删功能，因此实际产品行为需要与设备产品配置一起核对。  
> **核心源码目录**：`frameworks/base/packages/SystemUI/`  
> **文档目的**：理解 SystemUI 如何被系统拉起、如何完成依赖注入和功能初始化、主要子系统的职责，以及它如何与 `system_server`、WindowManager、WM Shell 等系统模块协作。

---

## 1. 先建立整体认识

SystemUI 是 Android 系统提供的“系统级 UI 应用”，不是 `system_server` 里的一个普通 Java 服务，也不是 Launcher。它以独立进程运行，负责呈现和处理系统级交互界面，例如状态栏、通知面板、快捷设置、锁屏、导航栏、音量面板、电源菜单、生物识别提示、截图等。

Android 17 AOSP README 对 SystemUI 的定位是：它是一个位于 `system_server` 进程之外的持久化进程；系统发给 SystemUI 的定向事件主要经由 `IStatusBar` 接口进入，SystemUI 再通过多种平台私有 API 与 Android 系统交互。

可以先记住下面这几个边界：

| 模块 / 进程 | 主要职责 | 与 SystemUI 的关系 |
|---|---|---|
| `init` / Zygote | 启动 native 服务、孵化 Java 进程 | 提供 SystemUI 进程运行环境 |
| `system_server` | AMS、WMS、PMS、NotificationManagerService、StatusBarManagerService 等系统服务 | 决定何时启动 SystemUI，并通过 Binder 向它发送系统事件 |
| `com.android.systemui` | SystemUI 主进程 | 组织系统 UI 功能、接收状态变化、显示窗口和处理用户交互 |
| WM Shell | PiP、分屏、Bubbles、任务过渡、桌面模式等窗口管理交互能力 | SystemUI 通过组件接口接入 Shell，不等于 SystemUI 自己实现了全部窗口管理逻辑 |
| SurfaceFlinger | Layer 合成与显示提交 | SystemUI 的窗口最终由 WindowManager/SurfaceFlinger 管理和显示；SystemUI 不负责屏幕最终合成 |
| Launcher | 应用入口、桌面、应用列表 | 与 SystemUI 是不同应用、不同职责 |

### 1.1 一张图理解主要架构

```mermaid
flowchart TB
    subgraph BOOT[系统启动阶段]
        INIT[init] --> ZYGOTE[Zygote]
        ZYGOTE --> SS[system_server]
        SS --> START[startSystemUi]
        START --> AMS[ActivityManager / package resolution]
        AMS --> APP[启动 com.android.systemui 进程]
    end

    subgraph SYSUI[SystemUI 进程 com.android.systemui]
        APP --> FACTORY[PhoneSystemUIAppComponentFactory]
        FACTORY --> INITIALIZER[SystemUIInitializerImpl]
        INITIALIZER --> DI[Dagger GlobalRoot / WM / SysUI Component]
        DI --> SERVICE[SystemUIService.onCreate]
        SERVICE --> CORE[SystemUIApplicationImpl 启动 CoreStartables]
        CORE --> FEATURES[状态栏 / 通知 / QS / Keyguard / 导航 / 音量 / 电源等]
    end

    subgraph PLATFORM[系统服务与窗口系统]
        STATUS[StatusBarManagerService / IStatusBarService]
        WMS[WindowManagerService]
        NMS[NotificationManagerService]
        AUDIO[AudioService]
        POWER[PowerManagerService]
        SHELL[WM Shell]
    end

    SS <--> STATUS
    FEATURES <--> STATUS
    FEATURES <--> WMS
    FEATURES <--> NMS
    FEATURES <--> AUDIO
    FEATURES <--> POWER
    DI <--> SHELL
```

这张图表达的是职责关系，不表示所有功能都在同一条同步调用栈中完成。绝大多数跨进程交互经由 Binder、系统服务回调、Handler/Executor 或状态监听完成。

---

## 2. SystemUI 在系统镜像中的身份

先看 Android 17 的两个关键文件：

- [`packages/SystemUI/AndroidManifest.xml`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/AndroidManifest.xml)
- [`packages/SystemUI/Android.bp`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/Android.bp)

Android 17 Manifest 中几个重要配置如下：

```xml
<manifest package="com.android.systemui"
    android:sharedUserId="android.uid.systemui"
    coreApp="true">

    <application
        android:name=".application.impl.SystemUIApplicationImpl"
        android:persistent="true"
        android:process="com.android.systemui"
        android:defaultToDeviceProtectedStorage="true"
        android:directBootAware="true"
        android:appComponentFactory=".PhoneSystemUIAppComponentFactory">
        ...
    </application>

    <service android:name="SystemUIService" />
</manifest>
```

重点理解：

1. **包名是 `com.android.systemui`**：其他系统组件通过组件名或包名定位它。
2. **进程名是 `com.android.systemui`**：主 SystemUI 进程与 `system_server` 是不同 Linux 进程。
3. **`persistent="true"`**：它是系统持久化应用，系统会按持久化应用规则管理其进程；这不代表它永远不会崩溃或重启。
4. **`directBootAware="true"` 和 Device Protected Storage**：支持用户首次解锁前所需的启动阶段工作。
5. **`android:name` 是 `SystemUIApplicationImpl`**：Android 17 当前实现不是旧资料中常见的 Manifest 直接声明旧版 `SystemUIApplication` 的形式。
6. **`appComponentFactory` 是 `PhoneSystemUIAppComponentFactory`**：它负责创建本产品所使用的 SystemUI 初始化器。
7. **`SystemUIService` 是入口 Service**：SystemServer 启动它，Service 再触发整套主用户 SystemUI 功能启动。

Manifest 还声明了 `SystemUISecondaryUserService`、截图服务、截图 Activity、辅助 dump Service 等组件。不要把 Manifest 中的每个 Service 都理解成开机时会启动的核心 UI 服务。

### 2.1 多进程：SystemUI 不只有主进程

Android 17 Manifest 中截图组件有单独进程配置，例如：

```xml
<service
    android:name=".screenshot.TakeScreenshotService"
    android:process=":screenshot" />
```

因此设备上可能看到：

```text
com.android.systemui
com.android.systemui:screenshot
```

`SystemUIApplicationImpl` 会检查当前进程名是否包含 `:`，对截图等子进程跳过整套 CoreStartables 的主流程。也就是说，**SystemUI 的辅助进程不等于重新启动了一整套状态栏、锁屏和通知面板**。

多用户也有独立处理：主 SystemUI 负责 system user 的全局组件；切换到 secondary user 时，`SystemUISecondaryUserService` 用来启动该用户需要的 per-user 组件。

---

## 3. 从开机到 SystemUI 运行：完整启动链路

### 3.1 启动总流程

```mermaid
sequenceDiagram
    participant Z as Zygote
    participant SS as system_server
    participant PM as PackageManagerInternal
    participant AMS as ActivityManager
    participant APP as SystemUIApplicationImpl
    participant FAC as PhoneSystemUIAppComponentFactory
    participant INIT as SystemUIInitializerImpl
    participant SVC as SystemUIService
    participant CORE as CoreStartables

    Z->>SS: fork system_server 并完成系统服务启动
    SS->>SS: startOtherServices()
    SS->>PM: getSystemUiServiceComponent()
    PM-->>SS: 返回当前产品配置的 SystemUI Service 组件
    SS->>AMS: startServiceAsUser(..., UserHandle.SYSTEM)
    AMS->>Z: 需要时孵化 com.android.systemui 进程
    Z-->>APP: 创建应用进程 / Application
    APP->>FAC: AppComponentFactory 创建 SystemUIInitializer
    FAC-->>INIT: new SystemUIInitializerImpl(context)
    APP->>INIT: 初始化 Dagger 依赖图
    INIT-->>APP: GlobalRootComponent / SysUIComponent
    AMS->>SVC: 创建并启动 SystemUIService
    SVC->>APP: startSystemUserServicesIfNeeded()
    APP->>CORE: 按依赖关系构建并启动 CoreStartables
    CORE-->>SS: 注册 Binder 回调 / 状态监听 / 系统 UI 能力
```

### 3.2 第一步：SystemServer 决定启动 SystemUI

源码重点：

- `frameworks/base/services/java/com/android/server/SystemServer.java`
- `SystemServer.startOtherServices()`
- `SystemServer.startSystemUi(Context, WindowManagerService)`

SystemServer 在启动其他系统服务的阶段调用 `startSystemUi(...)`。Android 17 这条链路的关键是：通过 `PackageManagerInternal.getSystemUiServiceComponent()` 取得当前产品配置的 SystemUI Service 组件，然后使用系统用户上下文启动该 Service；启动动作之后还会通知 WindowManager：`windowManager.onSystemUiStarted()`。

概念代码如下（突出关键关系，省略 trace、异常处理及其他启动代码）：

```java
private static void startSystemUi(Context context,
        WindowManagerService windowManager) {
    PackageManagerInternal pm =
            LocalServices.getService(PackageManagerInternal.class);

    Intent intent = new Intent();
    intent.setComponent(pm.getSystemUiServiceComponent());

    context.startServiceAsUser(intent, UserHandle.SYSTEM);
    windowManager.onSystemUiStarted();
}
```

这里有三个重要认识：

- SystemServer 启动的是 Manifest 中声明的入口 Service，而不是直接 `new` 状态栏、通知面板或 Keyguard 对象。
- 通过 PackageManagerInternal 获取组件，使具体系统 UI Service 组件可以受产品配置影响；定制系统不要只依据某个硬编码类名来推断产品最终启动对象。
- `startServiceAsUser()` 发起 Service 启动流程，不代表 SystemUI 内部全部功能已经完成初始化。

### 3.3 第二步：ActivityManager 启动 SystemUI 应用进程

当 `com.android.systemui` 进程尚未运行时，ActivityManager 根据包管理解析到的组件启动应用进程，底层经由 Zygote 孵化进程。随后应用进程进入常规 Android Application 启动流程：创建 `ActivityThread`、绑定 Application 信息、创建 Application、执行 `Application.onCreate()`，然后处理 SystemServer 发起的 Service 启动请求。

这一段是普通 Android 应用进程启动机制，只是 SystemUI 是预装的系统特权应用，具有系统级权限和系统服务依赖。

### 3.4 第三步：AppComponentFactory 创建 SystemUIInitializer

Android 17 Manifest 的配置为：

```xml
android:appComponentFactory=".PhoneSystemUIAppComponentFactory"
```

对应源码：

- `packages/SystemUI/application/src/com/android/systemui/PhoneSystemUIAppComponentFactory.kt`
- `packages/SystemUI/application/src/com/android/systemui/SystemUIInitializerImpl.kt`

`PhoneSystemUIAppComponentFactory` 继承 `SystemUIAppComponentFactoryBase`，实现 `createSystemUIInitializer(context)`，返回 `SystemUIInitializerImpl(context)`。

`SystemUIInitializerImpl` 的核心任务是提供 AOSP 默认的 Dagger Root Component Builder：

```kotlin
class SystemUIInitializerImpl(context: Context) : SystemUIInitializer(context) {
    override fun getGlobalRootComponentBuilder(): GlobalRootComponent.Builder {
        return DaggerReferenceGlobalRootComponent.builder()
    }
}
```

这个 Factory/Initializer 分层是 SystemUI 可定制化的重要扩展点。厂商可以在保持大部分 SystemUI 功能代码不变的情况下，替换 AppComponentFactory 或 Initializer，组装自己的 Dagger 依赖图。

### 3.5 第四步：SystemUIApplicationImpl.onCreate() 初始化依赖注入

源码：

`packages/SystemUI/src/com/android/systemui/application/impl/SystemUIApplicationImpl.java`

Android 17 Manifest 指向的具体 Application 类是 `SystemUIApplicationImpl`，其 `onCreate()` 会执行初始化工作。重点包括：

1. 初始化 SystemUI 的启动 Trace/时序统计。
2. 初始化 Compose 主线程 Dispatcher 等基础 UI 环境。
3. 通过 `mContextAvailableCallback.onContextAvailable(this)` 调用初始化器。
4. 获取 `SysUIComponent` 和 `BootCompleteCache`。
5. 获取 `GlobalRootComponent`、进程信息等基础对象。
6. 设置主题、调试 trace、日志及启动阶段相关状态。
7. 在主 SystemUI 进程注册启动完成相关广播监听。

这里的关键调用关系可以表示为：

```text
SystemUIApplicationImpl.onCreate()
    └── mContextAvailableCallback.onContextAvailable(this)
          └── PhoneSystemUIAppComponentFactory / SystemUIInitializer
                └── SystemUIInitializerImpl
                      └── SystemUIInitializer.init(...)
                            ├── GlobalRootComponent
                            ├── BaseWMComponent
                            ├── SysUIComponent
                            └── Dependency.start()
```

### 3.6 第五步：SystemUIInitializer.init() 建立 Dagger 和 WM Shell 连接

源码：

`packages/SystemUI/src/com/android/systemui/SystemUIInitializer.java`

初始化器大致分为几个阶段：

**阶段 A：创建 GlobalRootComponent**

通过 `getGlobalRootComponentBuilder()` 构建全局 Dagger Root Component，并获得初始化检查器等全局对象。

**阶段 B：建立 BaseWMComponent**

构建 WindowManager Shell 对应的 Dagger 组件。若设备启用了 Shell 独立主线程配置，还会创建 Shell 主线程并在该线程构建相关组件。

**阶段 C：将 WM Shell Controller 注入 SysUIComponent**

Android 17 初始化器中可以看到向 SysUI Builder 注入的能力，包括：

- Shell 主接口
- PiP
- Split Screen
- One-handed mode
- Bubbles
- TaskViewFactory
- Shell transitions
- Keyguard transitions
- Starting surface
- DisplayArea helper
- RecentTasks
- Back animation
- Desktop mode
- App zoom-out
- Scroll-to-top
- Window decorations

这说明 SystemUI 会消费 WM Shell 暴露的能力，但这些能力的底层实现并不都在 `packages/SystemUI` 内部。

**阶段 D：创建 SysUIComponent、初始化 Dependency**

构建 `SysUIComponent`，创建并启动 `Dependency`。Android 17 仍保留 `Dependency` 作为部分旧有依赖获取路径；新代码的主要组件组织方式则是 Dagger 注入。

### 3.7 第六步：SystemUIService.onCreate() 触发全部核心功能启动

源码：

`packages/SystemUI/src/com/android/systemui/SystemUIService.java`

关键代码：

```java
@Override
public void onCreate() {
    super.onCreate();

    // Start all of SystemUI
    ((SystemUIApplication) getApplication())
            .startSystemUserServicesIfNeeded();

    // 后续还有 dump、异常日志、电池状态监听等初始化
}
```

这一步非常重要：

**Application.onCreate() 负责准备依赖图和基础运行环境；SystemUIService.onCreate() 才明确触发 system user 的 CoreStartables 启动。**

因此调试时要区分以下几个时间点：

- SystemUI 进程已经创建；
- Application 已执行 onCreate；
- SystemUIService 已执行 onCreate；
- CoreStartables 已逐个执行 start；
- Boot-completed 回调已分发；
- 关键 UI 窗口已经附着到 WindowManager 并可见。

它们不是同一个时刻。

### 3.8 第七步：SystemUIApplicationImpl 启动 CoreStartables

源码重点：

- `SystemUIApplicationImpl.startSystemUserServicesIfNeeded()`
- `SystemUIApplicationImpl.startServicesIfNeeded(...)`
- `SystemUIApplicationImpl.startStartable(...)`

Android 17 使用 Dagger multibinding 管理大部分核心功能的启动。一个功能通常实现 `CoreStartable`，再通过 Dagger Module 绑定到 `Map<Class<...>, Provider<CoreStartable>>`。

示意代码：

```kotlin
@SysUISingleton
class FeatureStartable @Inject constructor(
    private val dependency: SomeDependency,
) : CoreStartable {
    override fun start() {
        // 注册监听、初始化控制器、准备 UI 等
    }
}

@Module
abstract class FeatureStartableModule {
    @Binds
    @IntoMap
    @ClassKey(FeatureStartable::class)
    abstract fun bind(impl: FeatureStartable): CoreStartable
}
```

实际启动过程有几个值得注意的细节：

1. `SystemUIApplicationImpl` 从 `SysUIComponent` 取得全局 startables 和 per-user startables。
2. 先按类名形成确定性的初始顺序，便于启动行为可复现。
3. 再根据 Dagger 提供的 startable dependency 关系进行依赖排序：依赖已启动的组件才启动当前组件。
4. 对每个组件执行构造/注入和 `start()`，并记录启动耗时和 Trace。
5. 如果依赖无法满足，启动阶段会记录缺失依赖并抛出异常，不会悄悄把整个依赖问题当成成功。
6. 启动完成后注册 Dumpable，并执行 InitController 的 post-init tasks。
7. 如果系统启动完成信号已经到达，还会向新启动的 CoreStartable 补发 `onBootCompleted()`。

`CoreStartable` 可以理解为 SystemUI 内部的“轻量启动单元”，但它不是 Android `Service`：没有独立进程、没有 Android Service 生命周期，也没有独立 Context。它通常只有一次 `start()` 和可选的 `onBootCompleted()` 等接口，启动后由自身注册系统监听、Binder 回调或内部控制器来持续工作。

### 3.9 Boot Completed 与启动顺序

SystemUI 功能可能在系统完全启动之前就已经启动，因此 `start()` 和 `onBootCompleted()` 需要分开理解。

Android 17 的 `SystemUIApplicationImpl` 会维护 `BootCompleteCache`。当前源码在主 SystemUI 进程注册 `Intent.ACTION_LOCKED_BOOT_COMPLETED` 监听，并在合适时机通知已启动的 CoreStartable；启动组件时还会检查 `sys.boot_completed`，处理 SystemUI 晚于系统启动完成状态启动的情况。这里 `CoreStartable.onBootCompleted()` 是 SystemUI 自身的启动完成回调名称，不应简单理解为“只有收到普通 `ACTION_BOOT_COMPLETED` 才会调用”。

注意：

- 不要假设 `CoreStartable.start()` 一定发生在 `BOOT_COMPLETED` 之后。
- 依赖系统启动完成后才能安全执行的工作，应放在适当的 boot-completed 回调或系统状态监听中。
- 不要依赖 CoreStartables 偶然的字母排序。需要依赖关系时，应在 Dagger 的 startable dependency 声明中表达。

### 3.10 多用户启动路径

| 场景 | 典型启动逻辑 |
|---|---|
| System user / 主用户 | 启动 `getStartables()` 和 `getPerUserStartables()` |
| Secondary user | 通过 `SystemUISecondaryUserService` 启动当前用户所需的 per-user startables |
| SystemUI 子进程 | 例如 `:screenshot`，跳过整套 CoreStartables 主启动流程 |
| 重复调用启动入口 | `mServicesStarted` 防止重复启动 |

所以当你排查多用户问题时，需要明确当前是 system user 还是 secondary user；不能简单地认为用户切换时会重新启动主 SystemUI 的所有全局服务。

---

## 4. SystemUI 如何与 system_server 通信

### 4.1 关键接口：IStatusBar / IStatusBarService / CommandQueue

这条链路是理解 SystemUI 与 Android Framework 关系的核心。

| 名称 | 所在侧 / 作用 |
|---|---|
| `IStatusBar` | system_server 调用 SystemUI 的 Binder 接口，SystemUI 接收系统发来的 UI 状态和命令 |
| `IStatusBarService` | SystemUI 调用 system_server 的状态栏服务接口，执行注册、状态更新、请求等操作 |
| `StatusBarManagerService` | system_server 内部的状态栏管理服务，实现系统侧管理逻辑 |
| `CommandQueue` | SystemUI 侧接收 `IStatusBar` 调用，并向 SystemUI 内部多个 Callback 分发事件 |
| `CentralSurfaces` | 状态栏和通知面板等主要界面的协调者之一 |

AOSP SystemUI README 明确指出：`CommandQueue` 实现/承接 `IStatusBar` 入口，系统侧通过 `IStatusBarService.registerStatusBar()` 获得 SystemUI 的 `IStatusBar` Binder；`CommandQueue` 会把收到的 callback 投递到 Handler，再分发给当前注册的内部回调对象。

### 4.2 注册与事件分发流程

```mermaid
sequenceDiagram
    participant CS as SystemUI StatusBar / CentralSurfaces
    participant IBS as IStatusBarService
    participant SMB as StatusBarManagerService
    participant CQ as CommandQueue (IStatusBar)
    participant CB as SystemUI Callbacks

    CS->>IBS: registerStatusBar(CommandQueue Binder, ...)
    IBS->>SMB: Binder IPC
    SMB->>SMB: 保存 IStatusBar 回调并读取当前系统状态
    SMB-->>IBS: 返回初始状态/禁用标志等
    IBS-->>CS: 返回注册信息
    Note over SMB,CQ: 后续系统状态变化
    SMB->>CQ: IStatusBar Binder callback
    CQ->>CQ: 封装消息并投递 Handler
    CQ->>CB: 分发给 StatusBar / Shade / Navigation 等监听者
```

可按下面这个方向跟源码：

```text
frameworks/base/services/core/java/com/android/server/statusbar/
    StatusBarManagerService.java

frameworks/base/packages/SystemUI/src/com/android/systemui/statusbar/
    CommandQueue.java
    phone/CentralSurfaces.java
    ...
```

具体方法名、参数和 callback 集合会随功能和分支调整；阅读时优先从 Android 17 当前分支的 `CommandQueue` 与 `StatusBarManagerService` 对应接口追踪。

### 4.3 典型事件例子

例如系统要求隐藏状态栏图标或调整 SystemUI 的禁用状态时，大体路径是：

```text
system_server 的状态栏/窗口策略
    -> StatusBarManagerService
        -> IStatusBar Binder callback
            -> CommandQueue
                -> Handler
                    -> 对应的 Callback
                        -> SystemUI Controller / ViewModel / UI
```

反方向的用户操作，例如用户点击通知、展开快捷设置或触发锁屏操作，则由 SystemUI 调用对应系统 API / Binder 接口，将操作交给 NotificationManager、ActivityTaskManager、PowerManager、AudioManager 等平台模块处理。

### 4.4 不要把所有事件都归到 IStatusBar

`IStatusBar` 是重要的系统定向事件通道，但不是 SystemUI 唯一的输入通道。SystemUI 还会使用：

- `NotificationListenerService` 接收通知变化；
- 广播和 `BroadcastDispatcher` 接收电源、用户、配置等事件；
- `ContentObserver`、系统属性和配置监听；
- `AudioManager`、`PowerManager`、`DisplayManager` 等管理器及其 Binder 回调；
- `WindowManager`、`ActivityTaskManager`、WM Shell 的接口；
- 生物识别、媒体投影、USB、输入设备等系统服务接口。

所以排查某个功能时，先判断它到底是经由 `IStatusBar`、NotificationListener、Broadcast，还是某个专用系统服务接口进入，不要预设所有事件都经过 CommandQueue。

---

## 5. SystemUI 内部主要包含哪些业务功能

Android 17 的主要代码位于：

```text
frameworks/base/packages/SystemUI/src/com/android/systemui/
```

需要把两层概念区分开：

- **UI 表面（Surface）**：用户看到的状态栏、通知面板、锁屏、音量窗口等。
- **业务子系统（Feature / Controller）**：接收状态、维护模型、调用系统 API、协调动画和窗口，并驱动 UI 表面。

一个 UI 表面背后通常不是一个类，而是一组 Controller、Repository、Interactor、ViewModel、View/Compose UI、Binder callback 和资源配置。

### 5.1 状态栏 Status Bar

典型目录：

```text
statusbar/
statusbar/phone/
statusbar/pipeline/
```

主要职责：

- 展示时间、电池、网络、Wi-Fi、蓝牙、定位、勿扰、隐私等状态图标；
- 管理图标显示顺序、可见性、禁用标志和状态刷新；
- 和通知面板、锁屏、AOD 等表面共享状态；
- 通过状态栏服务注册系统 callback，接收系统侧命令。

重要入口/对象：

- `CommandQueue`：系统 callback 的接入和分发总线；
- `CentralSurfaces`：系统栏及通知面板等 UI 的重要协调对象；
- status icon / status bar policy / icon controller 等实现。

### 5.2 通知 Notification

典型目录：

```text
statusbar/notification/
statusbar/notification/collection/
statusbar/notification/row/
statusbar/pipeline/
```

主要职责：

- 接收应用通过 NotificationManager 发布的通知；
- 根据用户、渠道、优先级、分组、锁屏策略和系统状态处理通知；
- 展示通知列表、Heads-up、分组通知和锁屏通知；
- 处理点击、展开、清除、回复、通知操作按钮等交互；
- 管理 SystemUI 自己发布通知时所需的 Notification Channels。

关键概念：

- `NotificationListenerService`：接收通知新增、更新、移除等变化；
- Notification pipeline / collection：对通知数据进行收集、过滤、排序和状态管理；
- Notification row / shade UI：把通知数据渲染到通知面板；
- `NotificationChannels`：初始化 SystemUI 自己使用的通知渠道。

通知功能不是 NotificationManagerService 的 UI。NMS 负责通知管理与策略，SystemUI 负责系统级呈现和交互。

### 5.3 通知面板 Notification Shade

典型目录：

```text
shade/
statusbar/phone/
```

主要职责：

- 接收用户从屏幕顶部下拉的手势；
- 展开/折叠通知面板；
- 管理面板高度、拖动、展开进度、触摸冲突和动画；
- 组织通知列表、快捷设置区域、媒体卡片和头部信息；
- 协调锁屏状态下的通知显示与解锁过渡。

可以重点看：

- `NotificationPanelView` / Controller；
- `NotificationShadeWindowController`；
- `ShadeController` / `ShadeControllerImpl`；
- `QuickSettingsController`；
- Shade expansion / transition 相关状态类。

### 5.4 快捷设置 Quick Settings（QS）

典型目录：

```text
qs/
qs/tiles/
qs/tileimpl/
qs/pipeline/
```

主要职责：

- 管理 QS Tile 的注册、创建、排序、生命周期和状态更新；
- 展示 Wi-Fi、蓝牙、移动网络、飞行模式、手电筒、勿扰、自动旋转、省电等开关；
- 处理用户点击、长按、二级页面和设置跳转；
- 将 UI 操作转交给对应系统 API 或控制器；
- 根据用户、设备能力、系统配置和 Feature Flag 控制 Tile 是否可用。

重要对象包括 `QSHost`、Tile 实现、Tile spec/adapter、Tile 状态及相关 Controller。QS 并不是每个开关都由 SystemUI 直接实现底层功能：例如 Wi-Fi 的实际连接由 Wi-Fi 系统服务处理，SystemUI 主要承载控制入口、状态同步和交互 UI。

### 5.5 Keyguard、锁屏和 AOD

典型目录：

```text
keyguard/
keyguard/domain/
keyguard/ui/
```

重要类：

- `KeyguardViewMediator`；
- `KeyguardService`；
- `KeyguardTransitionHelper`；
- `ScreenLifecycle`；
- `WakefulnessLifecycle`；
- Keyguard view / bouncer / transition controller 等。

主要职责：

- 管理锁屏 UI 显示状态和锁屏可见性；
- 响应设备灭屏、亮屏、唤醒、休眠等状态；
- 显示 PIN、图案、密码等解锁入口；
- 协调通知在锁屏上的显示策略；
- 处理锁屏与应用窗口之间的遮挡、切换和动画；
- 配合 Doze/AOD 等低功耗显示形态；
- 处理解锁动画、锁屏过渡以及与 WM Shell 的 Keyguard transition 集成。

需要注意：锁屏认证本身不是简单由一个 SystemUI View 完成。凭据校验、LockSettings、BiometricService 等由系统安全服务负责，SystemUI 负责相应提示界面和交互流程，并调用平台接口完成认证请求。

### 5.6 生物识别 UI（Biometrics）

典型目录：

```text
biometrics/
```

主要职责：

- 显示指纹/人脸认证提示界面；
- 呈现认证进度、成功、失败、重试、取消和错误消息；
- 与 BiometricService 及相关传感器服务交互；
- 根据设备形态处理屏幕内指纹、侧边指纹或其他认证 UI。

SystemUI 并不是指纹传感器 HAL，也不负责底层模板比对。它属于生物识别业务链路中的系统 UI 客户端。

### 5.7 导航栏 Navigation Bar / 手势导航

典型目录：

```text
navigationbar/
```

主要职责：

- 显示或管理返回、Home、Overview 等导航 affordance；
- 处理传统三键导航、手势导航和边缘返回交互；
- 管理导航栏隐藏、显示和模式切换；
- 支持辅助功能相关入口、旋转建议等系统级导航体验；
- 和 WindowManager、Input 系统、WM Shell 过渡机制协作。

不同设备可以采用不同 Navigation Mode；不要假设所有 Android 17 设备都有固定的三键导航栏 View。

### 5.8 音量面板与音频相关 UI

典型目录：

```text
volume/
```

代表性类：

- `VolumeUI`；
- `VolumeDialogComponent`；
- `VolumeDialogControllerImpl`；
- `VolumePanelDialogManager` 等。

主要职责：

- 监听音量键和 AudioService 状态；
- 显示音量面板、音量流、静音状态和安全警告；
- 处理音量滑动、媒体音量、铃声音量和其他音频流；
- 展示音频输出设备/媒体路由相关入口。

底层音量策略和音频路由主要由 AudioService、AudioPolicy、MediaRouter 等平台组件完成，SystemUI 负责状态展示与交互。

### 5.9 电源、低电量和全局操作菜单

典型目录：

```text
power/
globalactions/
```

主要职责：

- 观察电池状态、低电量和省电模式；
- 按策略发出低电量、省电或电池状态相关提示；
- 显示长按电源键触发的 Global Actions 菜单；
- 提供关机、重启、紧急模式、锁定等系统级操作入口（具体项目可配置）。

代表性组件：

- `PowerUI`：跟踪电源状态并处理相关系统提示；
- `GlobalActionsComponent`：管理全局操作菜单。

真正执行关机/重启的是系统电源和关机链路，不是 UI 自己直接关闭内核。

### 5.10 截图、长截图和录屏

典型目录：

```text
screenshot/
screencapture/
screenrecord/
```

主要职责：

- 接收系统截图请求；
- 显示截图预览、编辑和分享 UI；
- 支持滚动长截图（具体能力依设备和应用窗口支持程度而定）；
- 启动和管理屏幕录制流程；
- 处理 MediaProjection 授权、录屏通知、停止录制和保存结果。

Android 17 Manifest 中 `TakeScreenshotService` 使用 `:screenshot` 独立进程。分析截图问题时应同时看主进程、截图子进程，以及 `PhoneWindowManager` 等系统入口。

### 5.11 屏幕装饰、显示和亮度

典型目录：

```text
ScreenDecorations.java（主包中的核心类）
display/
brightness/
```

功能包括：

- 屏幕圆角、刘海/挖孔等屏幕装饰；
- 亮度滑块与亮度模式入口；
- 根据 Display、DisplayCutout、配置和旋转变化更新布局；
- 管理部分屏幕提示和显示状态相关 UI。

代表性组件：`ScreenDecorations`。注意它只是屏幕装饰 UI；显示设备和显示合成由 DisplayManager、WindowManager、SurfaceFlinger 等负责。

### 5.12 其他系统 UI 功能

Android 17 SystemUI 源码还包括下列功能方向（是否启用受产品形态、资源、Feature Flag 和 Dagger graph 影响）：

| 功能方向 | 典型目录 / 组件 | 业务作用 |
|---|---|---|
| USB / 存储提示 | `usb/`、`StorageNotification` | USB 接入、存储状态和相关通知 |
| 媒体 | `media/` | 媒体会话、播放控制、媒体输出 UI |
| 隐私与传感器提示 | `privacy/`、相关 overlay | 摄像头、麦克风、位置等隐私状态提示 |
| 剪贴板提示 | `clipboardoverlay/` | 剪贴板访问提示和预览 UI |
| 屏幕录制/投屏 | `screenrecord/`、`mediaprojection/` | 录屏、投屏授权和状态提示 |
| 键盘快捷键 | `keyboard/`、`ShortcutKeyDispatcher` | 外接键盘快捷键提示与分发 |
| 辅助功能 | `accessibility/` | 系统辅助功能相关菜单、提示和入口 |
| 用户切换 | `user/` | 用户头像、用户切换和用户相关 UI |
| 设备控制 | `controls/` | Controls / 智能设备控制界面 |
| 钱包 | `wallet/` | 快捷钱包相关 UI 与上下文服务 |
| 近期任务 | `recents/` + WM Shell | 最近任务展示和相关任务数据/过渡协作 |
| 气泡 | `wmshell/` + Shell Bubbles | 通知气泡及窗口管理协作 |
| 垃圾回收/内存诊断 | `util/leak/` | 调试 SystemUI 内存泄漏与对象持有情况 |
| 厂商扩展 | `config_systemUIVendorServiceComponent` | 通过配置注入 OEM 自定义启动组件 |

以上是职责分类，不意味着这些功能全部对应一个独立 CoreStartable 或单个 Java/Kotlin 文件。某些功能可能跨多个目录、通过共享 Controller 或 WM Shell 实现。

---

## 6. SystemUI 与 WM Shell 的关系

Android 17 的 `SystemUIInitializer.init()` 会建立 `BaseWMComponent`，并把 Shell、PiP、SplitScreen、Bubbles、TaskView、ShellTransitions、KeyguardTransitions、BackAnimation、DesktopMode、WindowDecorations 等能力传入 `SysUIComponent`。

这说明两者是协作关系：

- **SystemUI** 负责用户可见的系统 UI、状态呈现、通知、快捷设置、状态栏/导航栏等交互；
- **WM Shell** 提供窗口任务层面的交互和组织能力，例如 PiP、分屏、任务过渡、Bubbles、桌面模式等；
- **WindowManagerService / ActivityTaskManagerService** 仍然负责更底层的窗口和任务系统管理；
- SystemUI 调用 Shell 暴露的接口，并将相关 Shell 状态呈现在 UI 上。

因此研究 PiP 或分屏问题时，不能只在 `packages/SystemUI` 里找实现。SystemUI 的接入点和用户 UI 可能在 SystemUI，窗口容器、动画和任务管理能力则更多位于 WM Shell / WindowManager 相关代码。

---

## 7. 一个完整业务例子：用户下拉通知栏

用这个例子把系统事件、SystemUI 内部组件和窗口显示联系起来。

### 7.1 触摸输入与面板展开

1. 用户从屏幕顶部向下滑动。
2. 输入事件由 Android Input/Window 系统分发到 SystemUI 对应窗口。
3. Shade 相关 View/Controller 识别手势，更新面板展开进度与状态。
4. `ShadeController`、`NotificationPanelViewController` 等协调通知面板的展开、折叠和转场。
5. 如果继续下拉到完整 QS 区域，则进入 QS 的展开状态并展示 Tile。

### 7.2 通知数据进入 SystemUI

1. 应用通过 NotificationManager 发布通知。
2. NotificationManagerService 负责通知管理、排序、渠道和策略。
3. SystemUI 的 NotificationListener 收到通知变化 callback。
4. Notification pipeline 收集和更新通知模型。
5. Shade UI 根据通知模型和用户/锁屏策略渲染列表。
6. 用户点击通知时，SystemUI 触发对应 PendingIntent 或通知操作，后续应用启动由 ActivityTaskManager 等系统组件处理。

### 7.3 Window 显示

SystemUI 使用自己的 Window/WindowManager 接口添加或更新系统窗口。View 体系经 `ViewRootImpl` 与 WindowManagerService 交互，窗口表面最终交给 SurfaceFlinger 合成显示。

要区分：

- SystemUI 决定“显示什么 UI、何时显示、交互如何变化”；
- WindowManager 决定窗口层级、可见性、焦点和布局等窗口管理行为；
- SurfaceFlinger 负责把各 Layer 合成为最终显示帧。

SystemUI 并不直接负责把像素扫描到屏幕。

---

## 8. 代码阅读建议：从哪里开始跟

如果你是刚接手 AOSP Android 17 项目，不建议一上来从某个复杂 View 或几千行 Controller 读起。建议按以下顺序逐层阅读。

### 8.1 启动入口

| 顺序 | 文件 / 类 | 重点看什么 |
|---|---|---|
| 1 | `packages/SystemUI/AndroidManifest.xml` | Application、AppComponentFactory、Service、进程和权限声明 |
| 2 | `services/java/com/android/server/SystemServer.java` | `startOtherServices()`、`startSystemUi()` |
| 3 | `PhoneSystemUIAppComponentFactory.kt` | 如何选择 `SystemUIInitializer` |
| 4 | `SystemUIInitializerImpl.kt` | AOSP 默认 Root Component Builder |
| 5 | `SystemUIApplicationImpl.java` | `onCreate()`、多用户分支、CoreStartables 启动 |
| 6 | `SystemUIInitializer.java` | GlobalRoot、BaseWM、SysUI Dagger Component、Dependency |
| 7 | `SystemUIService.java` | `onCreate()` 如何触发 `startSystemUserServicesIfNeeded()` |

### 8.2 功能入口

| 要研究的功能 | 建议起点 |
|---|---|
| 状态栏事件总线 | `statusbar/CommandQueue.java` |
| 状态栏和通知面板整体 | `statusbar/phone/CentralSurfaces`、`shade/` |
| 通知 | `statusbar/notification/`、`statusbar/pipeline/`、NotificationListener |
| QS | `qs/QSHost`、`qs/tiles/`、`qs/tileimpl/` |
| Keyguard | `keyguard/KeyguardViewMediator.java`、`keyguard/ui/` |
| Navigation | `navigationbar/` |
| Volume | `volume/VolumeUI.java`、`VolumeDialogComponent.java` |
| Power / Global Actions | `power/`、`globalactions/` |
| Screenshot | `screenshot/`、Manifest 的 `TakeScreenshotService` |
| WM Shell 集成 | `SystemUIInitializer.java`、`wmshell/`、WM Shell 源码目录 |

### 8.3 一个新功能如何加入 SystemUI 启动流程

Android 17 当前推荐的典型方式是：

1. 将功能代码放到合适的业务 package。
2. 创建一个职责单一的 `CoreStartable` 实现。
3. 通过构造器 `@Inject` 注入依赖，并按需要标记 `@SysUISingleton`。
4. 创建 Dagger Module，使用 `@Binds`、`@IntoMap`、`@ClassKey` 将实现绑定为 `CoreStartable`。
5. 将这个 Module 纳入 AOSP 使用的 SystemUI Dagger graph（通常要检查 `SystemUICoreStartableModule` 或对应产品的组合 Module）。
6. 如果依赖其他 CoreStartable，显式配置 startable dependency，不要依赖偶然的字母顺序。
7. 根据业务需要实现 `onBootCompleted()`、配置变化、用户切换或 Display 生命周期监听。
8. 给功能提供 Dumpable/日志/Trace，便于线上排障。

不要为了启动一个小功能，随意把初始化代码塞进 `SystemUIApplicationImpl.onCreate()` 或 `SystemUIService.onCreate()`。把初始化逻辑放在具有明确业务边界的 CoreStartable 中，通常更容易维护和裁剪。

---

## 9. 调试和验证常用命令

### 9.1 查看进程

```bash
adb shell ps -A | grep -E 'com.android.systemui|system_server'
```

关注主进程和辅助进程，例如 `com.android.systemui:screenshot`。

### 9.2 查看 SystemUI APK 安装位置

```bash
adb shell pm path com.android.systemui
adb shell dumpsys package com.android.systemui | grep -E 'codePath|versionName|versionCode'
```

这能确认设备安装的 APK 和路径，但无法仅凭路径断定具体由哪个源码目录编译，需要和构建模块信息、产品配置结合。

### 9.3 查看 SystemUI / 状态栏 / 通知状态

```bash
adb shell dumpsys activity services com.android.systemui
adb shell dumpsys statusbar
adb shell dumpsys notification
adb shell dumpsys window windows
```

### 9.4 查看日志

```bash
adb logcat -b all -v threadtime \
  -s SystemServer SystemUIService SystemUIApplicationImpl ActivityManager
```

实际版本中的 TAG 可能因类名和日志封装有所不同，可先用：

```bash
adb logcat -b all | grep -iE 'SystemUI|CoreStartable|StartServices|SystemUIBootTiming'
```

### 9.5 查看启动耗时

Android 17 `SystemUIApplicationImpl` 对核心组件启动使用 `TimingsTraceLog`，可在 Perfetto/系统 Trace 中搜索：

```text
SystemUIBootTiming
StartServices
Topologically start Core Startables
```

启动较慢时，重点看哪个 CoreStartable 初始化耗时明显、是否同步等待 Binder/磁盘/主线程任务，以及构造函数是否做了过重工作。

---

## 10. 刚接手项目时最容易出现的理解误区

1. **把 SystemUI 当成 system_server 内部服务。** 它是独立 Android 应用进程，和系统服务通过 Binder/API 交互。
2. **认为 SystemServer 直接创建 StatusBar、Keyguard、QS。** SystemServer 的启动入口是 Service；具体功能由 SystemUI 自己的 Dagger/CoreStartable 框架组织。
3. **把 Application.onCreate() 等同于所有功能启动完成。** Android 17 的核心功能启动由 `SystemUIService.onCreate()` 触发。
4. **把 CoreStartable 当作 Android Service。** 它是 SystemUI 进程内的启动单元，不具有独立进程和 Service 生命周期。
5. **认为所有 CoreStartable 都在同一个时刻拿到 Boot Completed。** 它们可能早于启动完成启动，后续再接收 `onBootCompleted()`。
6. **认为状态栏、通知、锁屏所有事件都走 CommandQueue。** CommandQueue 是重要入口，但 NotificationListener、广播、专用系统服务 callback 也很常见。
7. **认为 SystemUI 实现了 PiP/分屏的全部底层逻辑。** SystemUI 与 WM Shell、WindowManager 协作，代码分布在不同目录和模块。
8. **认为所有 SystemUI 功能都在主进程。** 截图等组件可能使用 `:screenshot` 等独立进程。
9. **认为状态栏代码就等于 SystemUI 全部代码。** SystemUI 是多个业务子系统的集合，状态栏只是其中一个核心表面。
10. **认为 AOSP 默认功能等于产品最终功能。** Product overlay、Feature Flag、Dagger Module、vendor component 和资源配置都可能改变最终行为。

---

## 11. 建议的源码追踪路线（按学习收益排序）

如果目标是建立完整的 SystemUI 知识体系，可以按下列阶段推进：

**阶段一：先跑通启动闭环**

`SystemServer.startSystemUi()` → Manifest → AppComponentFactory → `SystemUIApplicationImpl.onCreate()` → `SystemUIInitializer.init()` → `SystemUIService.onCreate()` → `CoreStartable.start()`。

**阶段二：理解系统和 SystemUI 的双向通信**

重点读 `StatusBarManagerService`、`IStatusBarService`、`IStatusBar`、`CommandQueue`，再挑通知监听、音量和电源三个例子看 SystemUI 如何接收事件。

**阶段三：理解用户最常见的三块 UI**

依次学习状态栏、Notification Shade、Quick Settings。它们之间关系紧密，但职责并不相同。

**阶段四：理解系统交互深水区**

学习 Keyguard、Biometrics、Navigation、Screenshot、WM Shell，以及它们和 WMS/ATMS/Power/Audio/Biometric 服务的边界。

**阶段五：再研究 OEM 定制点**

检查产品 overlay、SystemUI Dagger Module、资源开关、Feature Flags、`config_systemUIVendorServiceComponent` 和 SystemUI APK 实际构建来源。

---

## 12. Android 17 源码定位索引

以下链接均固定到 `android17-qpr2-release` 分支，便于对照代码。若厂商代码有额外 patch，请以本地 manifest 锁定的 commit 为最终依据。

### 启动和依赖注入

- [SystemUI README](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/README.md)
- [SystemUI AndroidManifest.xml](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/AndroidManifest.xml)
- [SystemUI Android.bp](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/Android.bp)
- [SystemUIApplication 抽象类](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/application/SystemUIApplication.kt)
- [SystemUIApplicationImpl](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/application/impl/SystemUIApplicationImpl.java)
- [PhoneSystemUIAppComponentFactory](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/application/src/com/android/systemui/PhoneSystemUIAppComponentFactory.kt)
- [SystemUIInitializerImpl](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/application/src/com/android/systemui/SystemUIInitializerImpl.kt)
- [SystemUIInitializer](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/SystemUIInitializer.java)
- [SystemUIService](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/SystemUIService.java)
- [SystemServer](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/java/com/android/server/SystemServer.java)

### 功能目录

- [SystemUI src 根目录](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/)
- [statusbar](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/statusbar/)
- [shade](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/shade/)
- [qs](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/qs/)
- [keyguard](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/keyguard/)
- [navigationbar](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/navigationbar/)
- [volume](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/packages/SystemUI/src/com/android/systemui/volume/)

### 系统侧通信与窗口系统

- [StatusBarManagerService](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/services/core/java/com/android/server/statusbar/StatusBarManagerService.java)
- [IStatusBar AIDL](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/core/java/com/android/internal/statusbar/IStatusBar.aidl)
- [IStatusBarService AIDL](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/core/java/com/android/internal/statusbar/IStatusBarService.aidl)
- [WM Shell 源码目录](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-qpr2-release/libs/WindowManager/Shell/)

---

## 13. 总结

理解 Android 17 SystemUI，最重要的是抓住下面这条主链：

```text
SystemServer
  -> PackageManagerInternal 获取 SystemUI Service 组件
  -> startServiceAsUser(SystemUIService, SYSTEM)
  -> ActivityManager / Zygote 启动 com.android.systemui
  -> SystemUIApplicationImpl.onCreate()
  -> PhoneSystemUIAppComponentFactory
  -> SystemUIInitializerImpl / SystemUIInitializer
  -> GlobalRootComponent + BaseWMComponent + SysUIComponent
  -> SystemUIService.onCreate()
  -> startSystemUserServicesIfNeeded()
  -> Dagger CoreStartables
  -> 各功能 start()、注册系统 callback 和状态监听
  -> 创建/更新 SystemUI 窗口，响应用户交互
```

而 SystemUI 内部不是一个庞大的“状态栏类”，它是以 Dagger 组织依赖、以 CoreStartable 组织启动、以多个 Feature/Controller/Repository/ViewModel 组织业务的系统 UI 应用。系统侧通过 `IStatusBar` 等接口下发定向事件，SystemUI 又通过 Binder 和各类系统 API 请求系统服务执行实际操作。

在定制项目中，真正排查功能时应同时确认四件事：**当前产品使用哪个 SystemUI APK、Dagger graph 装配了哪些功能、对应 CoreStartable 是否启动、功能依赖的系统服务/WM Shell 是否提供了能力**。这比只在某个目录里搜索一个类名更接近真实业务链路。
