# Ubuntu 下 AOSP 源码阅读与 IDE 跳转配置指南

> **文档目标**：在 Ubuntu 电脑上打开已经下载好的 AOSP 源码，主要用于源码阅读、定义跳转、查找引用、类/接口实现查找、跨文件搜索和调用关系分析；不以编译 Android 镜像、运行模拟器或刷机为目标。
>
> **适用工具**：Android Studio for Platform（ASfP）、Visual Studio Code（VSCode）、IntelliJ IDEA。
>
> **资料核对日期**：2026-12-05。AOSP 分支、工具版本和具体模块配置可能不同，执行命令时应以当前 checkout 的实际情况为准。

---

## 目录

1. [先给结论：应该选择哪种 IDE](#1-先给结论应该选择哪种-ide)
2. [理解 AOSP 源码跳转的工作原理](#2-理解-aosp-源码跳转的工作原理)
3. [准备 Ubuntu 环境](#3-准备-ubuntu-环境)
4. [方案一：Android Studio for Platform（优先推荐）](#4-方案一android-studio-for-platform优先推荐)
5. [方案二：VSCode + AIDEGen + clangd](#5-方案二vscode--aidegen--clangd)
6. [方案三：IntelliJ IDEA + AIDEGen](#6-方案三intellij-idea--aidegen)
7. [完全不运行构建系统时的只读方案](#7-完全不运行构建系统时的只读方案)
8. [常用源码导航与搜索方法](#8-常用源码导航与搜索方法)
9. [以 AOSP 常见模块为例组织源码阅读工作区](#9-以-aosp-常见模块为例组织源码阅读工作区)
10. [常见问题排查](#10-常见问题排查)
11. [推荐落地配置与日常工作流](#11-推荐落地配置与日常工作流)
12. [官方资料与参考链接](#12-官方资料与参考链接)

---

## 1. 先给结论：应该选择哪种 IDE

### 1.1 推荐顺序

如果目标是长期阅读 Android Framework、SystemServer、AMS、WMS、PMS、Binder、JNI、Native、SurfaceFlinger 等 AOSP 源码，我建议按下面顺序选择：

1. **优先考虑 Android Studio for Platform（ASfP）**：它是 Google 面向 Android 平台源码的 IDE，基于 IntelliJ 平台，直接面向 AOSP 和 Soong 工程；如果 Ubuntu 是 x86_64 且内存足够，这是整合度最高的选择。
2. **如果只在 VSCode 与传统 IntelliJ IDEA 之间二选一，建议 VSCode 作为主力**：VSCode + clangd 对 C/C++ 源码导航很灵活，配合 AIDEGen 可以生成 Java 子工程配置。
3. **如果工作重点几乎全部是 Java Framework，传统 IntelliJ IDEA 也非常合适**：通过 AIDEGen 生成工程模型和依赖配置，不建议仅仅把 AOSP 根目录当成普通 Gradle 工程打开。

### 1.2 工具对比

| 对比维度 | VSCode | IntelliJ IDEA | Android Studio for Platform |
|---|---|---|---|
| Java 定义跳转 | 可以，建议配合 AIDEGen 和 Java 扩展 | 强，建议配合 AIDEGen | 原生面向 AOSP 工程 |
| Kotlin 导航 | 依赖第三方语言扩展，体验受项目模型影响 | 较强 | 集成 IntelliJ 平台 Kotlin 能力 |
| C/C++ 定义跳转 | **clangd + 编译数据库，能力强且灵活** | IDEA 本身不是专门的 C++ IDE | 支持启用 C/C++ 平台代码支持 |
| 查找引用、符号搜索 | 好 | 很好 | 很好 |
| Soong / Android.bp 理解 | 主要依赖文本搜索或外部工具 | 传统 IDEA 集成有限 | **原生集成 Soong 工作流** |
| AOSP 工程模型 | 需要 AIDEGen 等辅助 | 需要 AIDEGen 等辅助 | 面向 AOSP 的项目模型 |
| 只读源码使用 | 可以 | 可以 | 支持 No-Build Sync |
| 大工程资源控制 | 比较灵活，可按目录索引 | 需要留意 JVM 与索引内存 | 面向大规模平台工程优化，但仍需要较多内存和磁盘 |
| 配置成本 | 中等 | 中等 | 对符合要求的 Linux 环境较低 |

### 1.3 什么时候选什么

| 你的主要任务 | 建议方案 |
|---|---|
| 只读 Java Framework，重点是类、方法、继承和引用 | ASfP 或 IDEA + AIDEGen |
| Java、C++ 混合阅读，尤其是 Binder / JNI / SurfaceFlinger | ASfP；或 VSCode + AIDEGen + clangd |
| 主要阅读 C/C++，希望准确识别宏、头文件、编译参数 | VSCode + clangd + `compile_commands.json` |
| 机器内存较小，希望编辑器轻量 | VSCode，按模块分批索引 |
| 绝对不允许调用构建系统 | VSCode/IDEA 的文本搜索、源码索引或 ctags；接受语义跳转准确度下降 |

**我的最终建议**：Ubuntu x86_64、内存 32GB 或以上，优先试 ASfP；如果更习惯 VSCode，使用 VSCode 阅读 Java，并用 clangd 处理 C/C++。没有必要为了源码阅读去执行完整的 `m`、`m droid`、`make` 镜像构建。

---

## 2. 理解 AOSP 源码跳转的工作原理

在配置 IDE 之前，先理解为什么打开一个普通 Java/C++ 项目可以直接跳转，而 AOSP 这种大型工程通常需要额外配置。

### 2.1 文本搜索与语义跳转不是一回事

**文本搜索**只需要扫描文件内容。例如搜索：

```bash
rg -n "startActivity" frameworks/base
```

它能找到包含 `startActivity` 字符串的文件和行号，但无法准确区分：

- 当前调用究竟绑定到哪个重载方法；
- 某个接口由哪个具体类实现；
- 某个变量的静态类型是什么；
- 宏展开后实际使用了哪个定义；
- C++ 模板实例化、命名空间和条件编译对应哪个符号。

**语义跳转**需要语言服务理解当前工程的结构、依赖和编译参数。例如 C++ 代码可能依赖：

- `-I` / `-isystem`：头文件搜索路径；
- `-D`：宏定义；
- `-std=`：C++ 语言标准；
- `--target`：目标平台；
- 编译器及其系统头文件路径；
- 不同产品和架构对应的条件编译参数。

如果这些信息缺失，IDE 可能仍然能打开文件、搜索字符串，甚至跳转到同名符号，但结果可能不准确。

### 2.2 Java / Kotlin 的跳转依赖什么

Java 语言服务通常需要知道：

1. 哪些目录是源码根目录；
2. 模块之间的依赖关系；
3. Android Framework API 和其他模块的 classpath；
4. JDK 版本；
5. AIDL、资源、注解处理器等生成代码是否存在。

直接打开 `frameworks/base` 文件夹，可以获得一定程度的文本和语法支持，但不保证所有 Android 内部类、跨模块依赖和生成类都能正确解析。

AIDEGen 的作用之一，就是根据 AOSP 模块信息生成 IntelliJ / Android Studio / VSCode 所需的工程配置，并处理相关模块依赖。它支持 Java 和 C/C++ 项目工作流。参考：[AIDEGen 官方说明](https://android.googlesource.com/platform/tools/asuite/+/refs/heads/master/aidegen/README.md)。

### 2.3 C/C++ 的跳转依赖什么

对 C/C++，最重要的配置文件通常是：

```text
compile_commands.json
```

它是编译数据库，里面记录每个源文件对应的编译命令、工作目录和编译参数。clangd 使用这些信息解析代码。

简单理解：

```text
AOSP C/C++ 源码
       |
       v
Soong 根据 Android.bp 和 lunch 配置分析模块
       |
       v
compile_commands.json
       |
       v
clangd 读取编译参数、宏和头文件路径
       |
       v
建立符号索引
       |
       v
定义跳转 / 查找引用 / 类型提示 / 代码补全
```

Soong 官方提供 `SOONG_GEN_COMPDB` 和 `SOONG_GEN_COMPDB_DEBUG` 环境变量生成编译数据库，具体见：[Soong Compdb 文档](https://android.googlesource.com/platform/build/soong/+/refs/heads/main/docs/compdb.md)。

### 2.4 AOSP 为什么比普通项目复杂

AOSP 不是单一的 Gradle 或 CMake 工程，而是由多种构建描述共同组成：

- `Android.bp`：Soong 模块描述；
- `Android.mk`：历史 Make 模块描述；
- `BUILD.bazel`：部分代码或新构建工作流可能使用 Bazel 描述；
- 生成源文件：AIDL、R、资源、协议、接口等生成内容；
- 产品配置：不同 lunch target 可能启用不同模块、宏和依赖。

所以，**源码文件存在，不代表 IDE 一定知道它属于哪个模块，也不代表它的完整编译参数已经存在**。

---

## 3. 准备 Ubuntu 环境

以下假设 AOSP 源码已经下载到：

```text
/work/aosp
```

请将它替换成自己的实际路径。

### 3.1 检查机器架构、内存和磁盘

```bash
uname -m
free -h
df -h /work
```

ASfP 当前 Linux 版本的官方要求包括：

- 64 位 Linux，glibc 2.31 或更高；
- x86_64 CPU，不支持 ARM CPU 的 Linux 机器；
- 最低 16GB RAM，推荐 32GB 或更多；
- IDE、索引和相关工具建议预留充足磁盘空间，官方建议 NVMe SSD 且 AOSP 源码之外还有 50GB 以上可用空间。

参考：[ASfP Linux 系统要求](https://developer.android.com/studio/platform/install)。

如果你的 Ubuntu 主机是 ARM64，例如 `uname -m` 输出 `aarch64`，就不要把 ASfP 当成可直接安装的方案，优先选择 VSCode + clangd。

### 3.2 检查 AOSP 源码目录

```bash
cd /work/aosp

# 检查常见源码目录
ls frameworks/base
ls frameworks/native
ls system/core

# 检查 repo 工作区状态
repo status
```

如果 `repo` 命令不可用，或者当前目录并不是 Repo checkout 根目录，先确认源码目录是否完整。

### 3.3 是否一定要配置完整 Android 编译环境

| 使用场景 | 是否需要完整编译环境 |
|---|---|
| 阅读普通 Java 源文件 | 不一定 |
| 阅读 C/C++，只做文本搜索 | 不需要 |
| AIDEGen 生成较完整的 Java 工程模型 | 通常需要 `envsetup.sh` 和 lunch 环境 |
| ASfP 项目配置 | 需要提供项目使用的 lunch target |
| clangd 精确解析 Soong C/C++ 模块 | 建议生成 Soong 编译数据库 |
| 编译 Android 镜像或模块 | 本文不涉及 |

需要注意：**不执行完整系统编译**和**完全不运行构建系统**是两种不同要求。后文会分别说明。

---

## 4. 方案一：Android Studio for Platform（优先推荐）

### 4.1 ASfP 是什么

Android Studio for Platform（简称 ASfP）是 Google 面向 Android 平台源码开发的 IDE，基于 IntelliJ 平台构建，针对 AOSP 大型源码树和 Soong 工作流做了专门集成。

与普通 IntelliJ IDEA 相比，ASfP 的关键优势是理解 AOSP 平台工程，而不只是把目录当成普通 Java 工程：

- 支持 AOSP 项目模型；
- 识别 Soong / `Android.bp`；
- 支持配置项目包含的目录和模块；
- 支持 Java、Kotlin、Android.bp；
- 可按需启用 C/C++ 和 Rust；
- 支持 Sync Project、Partial Sync、No-Build Sync 等同步模式；
- 项目模型支持缓存恢复，减少大工程重复初始化的成本。

官方资料：

- [ASfP 产品介绍](https://developer.android.com/studio/platform/intro)
- [创建或导入项目](https://developer.android.com/studio/platform/projects/create-project)
- [项目配置与 Soong 工作流](https://developer.android.com/studio/platform/projects)

### 4.2 安装 ASfP

先检查架构：

```bash
uname -m
```

只有 `x86_64` 才符合当前官方 Linux 版本的 CPU 架构要求。

下载稳定版：

```bash
cd ~/Downloads
curl -fLO https://dl.google.com/android/asfp/asfp-current-linux.deb
```

安装：

```bash
sudo apt update
sudo apt install ./asfp-current-linux.deb
```

默认安装目录：

```text
/opt/android-studio-for-platform/
```

启动：

```bash
/opt/android-studio-for-platform/bin/studio.sh
```

首次启动可以选择导入既有 IDE 配置，也可以使用默认配置。

### 4.3 创建 AOSP 项目

启动 ASfP 后，在 Welcome 页面选择创建或导入 ASfP 项目；在已打开项目中，也可以从 ASfP 项目菜单进入项目设置向导。

主要填写以下配置：

| 配置项 | 示例 | 说明 |
|---|---|---|
| Repo checkout | `/work/aosp` | AOSP 源码根目录，使用绝对路径 |
| Lunch target | 当前分支实际支持的 target | 项目绑定的产品配置 |
| Project name | `AOSP-Framework-Study` | IDE 项目名称 |
| Directories | `frameworks/base` 等 | 需要纳入工程索引的目录，相对源码根目录 |
| Languages | Java、Kotlin、C/C++ | Java/Kotlin 默认启用，C/C++ 按需启用 |

**Lunch target 不要照抄别人的分支配置。** 不同 Android 分支和产品的 target 名称可能不同。可以进入源码根目录查询当前分支提供的 target：

```bash
cd /work/aosp
source build/envsetup.sh
lunch
```

根据当前分支的实际列表选择一个合适的 target。只阅读 Framework 时，优先选当前源码树已经支持、且与你主要研究的产品配置接近的 target。

注意：ASfP 项目配置要求填写 lunch target，因为该配置会关联 Soong、同步和部署等工作流。选择 target 并不意味着你必须执行完整系统编译。

### 4.4 建议先索引哪些目录

不建议首次就把整个 AOSP 所有目录都放入工程。

第一批建议：

```text
frameworks/base
frameworks/native
system/core
packages/apps/Settings
```

根据研究方向再增加：

```text
frameworks/av
frameworks/opt
packages/modules
system/sepolicy
hardware/interfaces
```

如果主要研究 SystemUI，通常需要关注：

```text
frameworks/base/packages/SystemUI
```

注意：不同产品或定制项目可能还存在额外的 SystemUI 实现目录；应以当前源码树真实目录为准。

### 4.5 `.asfp-project` 配置示例

ASfP 会在项目根目录生成 `.asfp-project`。后续可以通过 IDE 的 Open Config 功能编辑，也可以直接修改 YAML。

示例：

```yaml
repo: /work/aosp

# 必须替换成当前 AOSP 分支支持的真实 lunch target
lunch: <replace-with-a-valid-lunch-target>

directories:
  include:
    - frameworks/base
    - frameworks/native
    - system/core
    - packages/apps/Settings
  exclude:
    - vendor
    - out/soong

other_languages:
  - cpp
```

说明：

- `repo`：AOSP checkout 根目录，使用绝对路径；
- `lunch`：项目绑定的 lunch target；
- `directories.include`：要纳入项目的目录，相对 `repo` 根目录；
- `directories.exclude`：明确排除的目录；
- `other_languages`：额外启用语言支持，C/C++ 使用 `cpp`，Rust 使用 `rust`；
- Java、Kotlin 和 `Android.bp` 支持默认启用。

如果你需要分析 `vendor` 下的厂商代码，就不要把 `vendor` 排除。示例里的 exclude 只是为了降低首次索引范围。

官方配置参数还支持 `modules`、`test_sources` 和 `build_config`。模块筛选适合进一步缩小索引范围；`build_config` 用于配置 IDE 触发 Soong 操作时的构建参数和环境变量。只读场景不要主动增加不必要的构建参数。

### 4.6 最关键：使用 No-Build Sync

ASfP 提供不同同步模式：

| 同步模式 | 作用 | 是否适合本文目标 |
|---|---|---|
| Sync Project | 分析配置目录和模块，更新 IDE 索引与依赖 | 可用于常规项目同步，但要确认当前版本的具体行为 |
| Partial Sync | 只同步指定模块或目录 | 适合局部工程更新 |
| **No-Build Sync** | 刷新项目结构和源码根目录，不运行 Soong build 步骤 | **最符合只读、不构建需求** |
| Sync and Full Build | 同步项目并执行完整 Soong 构建 | 不需要使用 |

建议：

1. 创建项目时只配置需要阅读的目录；
2. 项目打开后，在 ASfP 的 Sync 菜单中选择 **No-Build Sync**；
3. 查看 Soong 工具窗口中的同步状态；
4. 等待 IDE 完成项目结构和语言索引；
5. 不要点击 Sync and Full Build 或模块 Build 操作。

No-Build Sync 的含义是“不运行 Soong build 步骤”，它并不等同于不扫描文件、不分析项目结构或不建立 IDE 索引。索引本身仍然会消耗 CPU、内存和磁盘。

### 4.7 ASfP 常用导航

以下是 Linux 下常见 IntelliJ 平台快捷键，若你修改过 Keymap，以 IDE 实际设置为准。

| 快捷键 | 功能 |
|---|---|
| `Ctrl + B` 或 Ctrl + 鼠标左键 | 跳转到定义/声明 |
| `Ctrl + Alt + B` | 跳转到实现 |
| `Alt + F7` | 查找所有使用位置 |
| `Ctrl + H` | 查看类层次结构 |
| `Ctrl + N` | 查找类 |
| `Ctrl + Shift + N` | 查找文件 |
| `Ctrl + Alt + Left` | 返回上一个光标位置 |
| `Ctrl + Alt + Right` | 前进到下一个位置 |

### 4.8 ASfP 方案的限制

- 当前官方 Linux 版本不支持 ARM CPU；
- 大型 AOSP 工程需要较多内存和 SSD 空间；
- No-Build Sync 不会凭空生成尚未存在的 AIDL、资源或其他生成源码；
- 某些 C/C++ 文件的精确解析仍然受项目配置、产品 target、源码模块和生成信息影响；
- 如果定制源码树修改了 Soong 规则或模块描述，IDE 对工程的理解可能与实际产品配置有差异。

---

## 5. 方案二：VSCode + AIDEGen + clangd

这是我在“只选 VSCode 或 IDEA”时更倾向推荐的方案，特别适合 Java 与 C/C++ 混合阅读。

### 5.1 安装 VSCode 扩展

建议安装：

| 扩展 | 用途 |
|---|---|
| `llvm-vs-code-extensions.vscode-clangd` | C/C++ 语义分析与跳转 |
| `vscjava.vscode-java-pack` | Java 语言服务、调试和项目支持 |
| `eamodio.gitlens` | 查看 Git blame、历史和变更 |

安装命令：

```bash
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension vscjava.vscode-java-pack
code --install-extension eamodio.gitlens
```

Kotlin 可另外安装适配的 Kotlin 语言扩展，但需要注意：VSCode 中 Kotlin 对 AOSP Soong 多模块工程的语义支持，不应默认等同于 ASfP/IntelliJ 平台的 Kotlin 工程体验。

### 5.2 Java 源码跳转：使用 AIDEGen

AIDEGen 是 AOSP 提供的 IDE 工程生成工具，目的在于自动建立 Java 或 C/C++ 子工程及其依赖配置。

官方说明：[AIDEGen README](https://android.googlesource.com/platform/tools/asuite/+/refs/heads/master/aidegen/README.md)。

进入 AOSP 根目录：

```bash
cd /work/aosp
source build/envsetup.sh
lunch <当前分支有效的 lunch target>
```

生成 Framework 的 VSCode 工程：

```bash
aidegen frameworks/base -i v -s
```

同时分析 Settings 和 Framework：

```bash
aidegen packages/apps/Settings frameworks/base -i v -s
```

参数说明：

| 参数 | 含义 |
|---|---|
| `frameworks/base` | AOSP 源码目录或模块路径 |
| `-i v` | 使用 VSCode |
| `-i j` | 使用 IntelliJ IDEA |
| `-s` | Skip Build，跳过构建 JAR 或模块 |
| `-n` | 生成工程但不自动启动 IDE |
| `-p` | 指定 IDE 可执行文件路径 |
| `-l j` | 指定 Java 语言 |
| `-l c` | 指定 C/C++ 语言 |
| `-l r` | 指定 Rust 语言 |
| `-a` | 生成整个 Android 源码树工程配置 |
| `-e` | 指定需要排除的目录 |

可以在生成时指定不自动启动 VSCode：

```bash
aidegen frameworks/base -i v -s -n
```

随后根据 AIDEGen 输出的工程路径和说明，在 VSCode 中打开生成的工程。

**重要说明：**

- `-s` 是跳过 AIDEGen 为依赖准备而触发的模块/JAR 构建，不代表所有依赖、生成源码和 classpath 都一定已经存在；
- 如果源码树从来没有生成过某些依赖产物，部分类型解析可能不完整；
- `aidegen -a` 会扩大到整个源码树，不建议首次使用；
- `repo sync` 后，官方建议重新运行 AIDEGen，让 IDE 工程配置与更新后的模块信息保持一致。

### 5.3 C/C++ 源码跳转：配置 clangd

这是 VSCode 阅读 Binder Native、JNI、SurfaceFlinger、init 等代码时最关键的一步。

#### 5.3.0 可选：使用 AIDEGen 生成 Native 子工程

AIDEGen 的 `-l c` 表示 C/C++ 语言，`-i v` 表示 VSCode。可以尝试：

```bash
aidegen frameworks/native -i v -l c -s
```

但对 VSCode 的 C/C++ 精确语义分析，我仍建议以 clangd + Soong `compile_commands.json` 为主。AIDEGen 生成工程配置与 clangd 读取编译数据库解决的是不同层面的问题。

#### 5.3.1 安装 clangd

```bash
sudo apt update
sudo apt install clangd

clangd --version
```

建议使用发行版当前可用的较新版本。如果系统仓库版本比较旧，可以根据 LLVM 官方安装说明选择对应版本：[clangd 安装说明](https://clangd.llvm.org/installation)。

#### 5.3.2 生成 Soong 编译数据库

先进入 AOSP 源码根目录：

```bash
cd /work/aosp
source build/envsetup.sh
lunch <当前分支有效的 lunch target>
```

设置 Soong 环境变量：

```bash
export SOONG_GEN_COMPDB=1
export SOONG_GEN_COMPDB_DEBUG=1
```

执行：

```bash
m nothing
```

这一步需要特别理解：

- 它不是 `m` 或 `m droid` 这种完整 Android 系统编译；
- 它会调用 Android 构建系统执行必要的配置和构建图分析；
- Soong 会根据模块信息生成 `compile_commands.json`；
- 它可能需要执行 Soong 自身的初始化或元数据生成步骤；
- 它不会以构建 Android 镜像为目标，但也不能说它是“完全没有运行构建系统”。

Soong 官方文档明确给出了 `SOONG_GEN_COMPDB=1`、`SOONG_GEN_COMPDB_DEBUG=1` 和 `m nothing` 这套生成方式。

通常编译数据库位于：

```text
$OUT_DIR/soong/development/ide/compdb/compile_commands.json
```

如果没有自定义 `OUT_DIR`，`$OUT_DIR` 通常对应源码根目录下的 `out`。不要只凭固定路径判断是否生成成功，建议实际查找：

```bash
find "$OUT_DIR" -path '*/development/ide/compdb/compile_commands.json' -print
```

也可以确认文件大小和条目数：

```bash
ls -lh "$OUT_DIR/soong/development/ide/compdb/compile_commands.json"
```

如果希望 Soong 同时在 `$ANDROID_HOST_OUT` 下创建编译数据库链接，可以在 lunch 后设置：

```bash
export SOONG_LINK_COMPDB_TO="$ANDROID_HOST_OUT"
```

然后再次触发生成。该选项是可选的，不是 clangd 工作的必要条件。

#### 5.3.3 编译数据库的覆盖范围

不要把 `compile_commands.json` 理解成“所有 AOSP C/C++ 文件的完整数据库”。需要注意：

1. Soong 文档描述的是 Soong 生成的编译数据库，主要对应 `Android.bp` 中的 C/C++ 模块；
2. 历史 `Android.mk` 模块不一定完整包含在其中；
3. 使用 `mm` 等受限目标生成时，数据库可能只覆盖本次包含的模块；
4. lunch target 会影响产品变体、宏和依赖；
5. 不在当前数据库中的 `.cpp` 文件，clangd 可能退回默认配置，跳转准确度会下降。

所以建议初次生成时使用正确的 lunch target，并检查当前文件是否真的在数据库中。

#### 5.3.4 配置 VSCode 工作区

建议直接打开 AOSP 根目录：

```bash
cd /work/aosp
code .
```

创建配置目录：

```bash
mkdir -p .vscode
```

创建文件：

```text
/work/aosp/.vscode/settings.json
```

示例配置：

```json
{
    "clangd.path": "/usr/bin/clangd",
    "clangd.arguments": [
        "--compile-commands-dir=/work/aosp/out/soong/development/ide/compdb",
        "--background-index",
        "--header-insertion=never",
        "--completion-style=detailed",
        "-j=4"
    ],
    "files.watcherExclude": {
        "**/.repo/**": true,
        "**/.git/objects/**": true,
        "**/out/**": true
    },
    "search.exclude": {
        "**/.repo/**": true,
        "**/.git/objects/**": true,
        "**/out/**": true
    }
}
```

需要按真实环境修改：

- `clangd.path`：`which clangd` 输出的实际路径；
- `--compile-commands-dir`：实际编译数据库所在目录；
- `-j=4`：索引并发数，内存较大可以适当提高，内存较小建议降低。

例如你使用了自定义 `OUT_DIR`，配置中的 `out/soong/...` 就必须同步调整。

`files.watcherExclude` 和 `search.exclude` 用于避免 IDE 对 `.repo`、`.git/objects`、`out` 等大目录做大量无意义监听或普通文本搜索。排除 `out` 不代表 clangd 无法读取你在 `--compile-commands-dir` 中明确指定的编译数据库。

#### 5.3.5 处理 AOSP Clang 编译器路径

多数情况下，编译数据库已经包含了 AOSP 预编译 Clang 的绝对路径。clangd 可以直接读取编译命令。

如果 clangd 日志出现无法查询编译器系统头文件路径、找不到标准头文件等问题，可以考虑添加 `--query-driver`，允许 clangd 调用指定范围内的编译器查询系统 include 路径。

先查看数据库里使用的编译器：

```bash
head -n 30 "$OUT_DIR/soong/development/ide/compdb/compile_commands.json"
```

或者搜索 clang++：

```bash
rg -n 'clang\+\+' "$OUT_DIR/soong/development/ide/compdb/compile_commands.json" | head
```

然后按实际路径添加白名单，例如：

```json
"--query-driver=/work/aosp/prebuilts/clang/host/linux-x86/*/bin/clang++"
```

这是示例路径，必须根据当前源码树和编译数据库里的路径调整。不要随意将系统中所有可执行文件都加入 query-driver 白名单。

#### 5.3.6 重启 clangd 并验证

打开 VSCode 命令面板：

```text
Ctrl + Shift + P
```

执行：

```text
clangd: Restart language server
```

建议先打开一个已经确定在 `compile_commands.json` 中的 `.cpp` 文件测试。

常用操作：

| 快捷键 | 功能 |
|---|---|
| `F12` | 跳转到定义 |
| `Ctrl + 鼠标左键` | 跳转到定义 |
| `Shift + F12` | 查找引用 |
| `Alt + F12` | Peek Definition，内嵌查看定义 |
| `Ctrl + T` | 工作区符号搜索（VSCode 默认符号搜索） |
| `Ctrl + P` | 文件搜索 |

clangd 官方文档说明它支持 definition、declaration、references、workspace symbol、hover 等导航能力，参考：[clangd Getting Started](https://clangd.llvm.org/installation)。

### 5.4 Java 与 C++ 在 VSCode 中的职责划分

建议不要要求一个语言服务同时解决所有 AOSP 问题：

| 代码类型 | 推荐组件 | 主要职责 |
|---|---|---|
| Framework Java | AIDEGen + Java 扩展 | 模块依赖、类和方法跳转 |
| Kotlin | Kotlin 扩展，或 ASfP | 语法和符号导航，效果依项目配置而定 |
| Native C/C++ | clangd + Soong 编译数据库 | 宏、类型、定义和引用跳转 |
| Android.bp | VSCode 文本搜索；复杂工程建议 ASfP | 模块定义和属性阅读 |
| init.rc / sepolicy / XML | VSCode 文本搜索和语法扩展 | 配置项定位 |

### 5.5 VSCode 方案的优点和限制

优点：

- 相对轻量；
- clangd 对 C/C++ 的支持成熟；
- 可以按目录管理多个工作区；
- 搜索、Git、终端和代码阅读体验灵活；
- AIDEGen 支持生成 VSCode 项目配置。

限制：

- Java 模块依赖通常不如 ASfP/IDEA 直观；
- Kotlin 的 AOSP 多模块工程语义能力依扩展而定；
- C/C++ 精准跳转依赖 `compile_commands.json`；
- 大型编译数据库会带来索引时间、CPU、内存和磁盘开销；
- `Android.mk`、没有进入编译数据库的文件、生成代码可能需要额外处理。

---

## 6. 方案三：IntelliJ IDEA + AIDEGen

如果你更习惯 IDEA 的快捷键、Java 重构、类继承关系和方法调用导航，可以使用这一方案。

### 6.1 为什么不建议直接 Open 整个 AOSP 目录

直接打开 AOSP 根目录，IDEA 可以读取文件和建立一定程度的索引，但它不知道所有源码目录的模块关系，也不一定能正确建立 Android 内部依赖、JDK 配置和生成源码目录。

AOSP 不是一个标准的单体 Gradle 项目，所以不要期待通过导入一个 `build.gradle` 就获得完整工程模型。

### 6.2 使用 AIDEGen 生成 IDEA 工程

进入源码根目录：

```bash
cd /work/aosp
source build/envsetup.sh
lunch <当前分支有效的 lunch target>
```

生成 Framework 工程：

```bash
aidegen frameworks/base -i j -s
```

同时分析 Settings 和 Framework：

```bash
aidegen packages/apps/Settings frameworks/base -i j -s
```

参数：

- `-i j`：指定 IntelliJ IDEA；
- `-s`：跳过构建 JAR 或模块；
- `-n`：只生成工程，不自动启动 IDE；
- `-p`：必要时指定 IDEA 可执行文件路径。

如果需要只生成不自动启动：

```bash
aidegen frameworks/base -i j -s -n
```

AIDEGen 会输出相关工程生成信息。后续根据命令输出打开对应工程文件，不要假设不同 AOSP 分支生成文件一定处于同一个固定路径。

### 6.3 IDEA 建议如何使用

对 Java Framework，建议先按模块建立工程，而不是一开始导入整棵源码树：

```text
AOSP Framework 工程
  ├── frameworks/base
  ├── frameworks/native（如果需要关联阅读）
  └── packages/apps/Settings（如果需要关联阅读）
```

IDEA 主要用于：

- 查找类和方法；
- 跳转到定义和实现；
- 查找方法引用；
- 查看类继承结构；
- 查看调用层次；
- 追踪 Java 层 Binder 接口和 Framework 服务调用。

### 6.4 IDEA 常用快捷键

| 快捷键 | 功能 |
|---|---|
| `Ctrl + B` | 跳转到定义 |
| `Ctrl + Alt + B` | 跳转到实现 |
| `Alt + F7` | 查找所有使用位置 |
| `Ctrl + H` | 类继承关系 |
| `Ctrl + N` | 查找类 |
| `Ctrl + Shift + N` | 查找文件 |
| `Ctrl + Alt + Left` | 返回上一个位置 |
| `Ctrl + Alt + Right` | 前进 |
| `Ctrl + Alt + H` | 调用层次（Call Hierarchy） |

### 6.5 IDEA 方案的注意事项

- AIDEGen 官方支持 IntelliJ IDEA，但不同版本 IDEA 对生成工程配置的兼容性可能有差异；
- AIDEGen 的 `-s` 不会替你补齐所有尚未生成的依赖产物；
- IDEA 本身不是专门的 C++ IDE。如果你的主要目标是 Native C++，建议使用 ASfP 或 VSCode + clangd；
- `repo sync` 后建议重新运行 AIDEGen；
- 如果某些 Framework 类无法解析，先检查是否是模块依赖或生成源码缺失，不要立刻认为源码本身有错误。

---

## 7. 完全不运行构建系统时的只读方案

前面的 ASfP No-Build Sync、AIDEGen `-s` 和 clangd 编译数据库路径并不完全相同。特别是生成 `compile_commands.json` 时，Soong 需要被调用。

如果你的要求是：**不执行 `m`、`make`、Soong 分析等任何构建系统命令，只打开已有源代码阅读**，可以这样处理。

### 7.1 可以实现的能力

| 功能 | 是否可实现 | 说明 |
|---|---|---|
| 打开任意源码文件 | 可以 | IDE 基础能力 |
| 全文搜索 | 可以 | VSCode Search、ripgrep |
| 查找文件 | 可以 | 文件名搜索 |
| Java 同目录或同工作区符号跳转 | 部分可以 | 依赖 Java 语言服务和源码根目录 |
| Java 跨模块依赖跳转 | 不保证 | 缺少项目模型和 classpath 时会降级 |
| C/C++ 文本符号搜索 | 可以 | ripgrep / ctags |
| C/C++ 精确语义跳转 | 不保证 | 没有正确编译参数时，宏和头文件解析可能不准确 |

### 7.2 使用 VSCode 打开源码树

```bash
cd /work/aosp
code .
```

先用 VSCode 自带搜索和文件跳转阅读代码。可以安装 Java 与 clangd 扩展，但如果没有编译数据库，clangd 会使用默认或手工配置的编译参数，准确度有限。

### 7.3 使用 ripgrep 搜索源码

安装：

```bash
sudo apt install ripgrep
```

示例：

```bash
# 搜索 Java 方法名
rg -n "bindApplication" frameworks/base

# 搜索 C++ 函数或类
rg -n "IPCThreadState" frameworks/native

# 搜索 Binder 驱动关键符号
rg -n "binder_transaction" . --glob '*.[ch]' --glob '*.cpp'

# 搜索 Soong 模块声明
rg -n 'name:.*SystemUI' --glob 'Android.bp' .
```

### 7.4 使用 ctags / cscope 做符号索引

安装：

```bash
sudo apt install universal-ctags cscope
```

在 AOSP 根目录生成 C/C++ 标签：

```bash
cd /work/aosp
ctags -R --languages=C,C++ \
  --exclude=.repo \
  --exclude=out \
  --exclude=.git \
  -f .tags .
```

生成 cscope 数据库：

```bash
find frameworks system hardware -type f \
  \( -name '*.c' -o -name '*.h' -o -name '*.cc' -o -name '*.cpp' -o -name '*.hpp' \) \
  > cscope.files

cscope -b -q -k
```

这类工具适合快速定位符号、调用文本和定义位置，但不等同于 clangd 的完整语义解析。宏、模板、条件编译、重载和模块依赖仍然可能不准确。

### 7.5 C++ 手工补充编译参数

clangd 支持没有编译数据库的简单配置，但 AOSP C++ 项目通常有大量 include 路径、宏和 target 参数。手工添加少量 `-I` 并不能完整复现真实编译环境。

所以在“完全不运行构建系统”的限制下，建议把 clangd 当成辅助工具，不要把它偶尔能跳转的结果视为完整、权威的 AOSP 调用关系。

---

## 8. 常用源码导航与搜索方法

### 8.1 IDE 导航能力对照

| 需求 | VSCode | IDEA / ASfP |
|---|---|---|
| 跳转定义 | F12 | Ctrl+B |
| 查找引用 | Shift+F12 | Alt+F7 |
| 跳转实现 | 语言扩展支持，通常可从定义/实现入口触发 | Ctrl+Alt+B |
| 当前文件符号 | Outline / `Ctrl+Shift+O` | Alt+7 / Structure 工具窗口（默认键位可能不同） |
| 全局文件搜索 | Ctrl+P | Ctrl+Shift+N |
| 全局类搜索 | Java 扩展提供 | Ctrl+N |
| 查看调用层次 | 依语言服务能力 | Ctrl+Alt+H |
| 类继承层次 | 依语言服务能力 | Ctrl+H |

### 8.2 AOSP 环境自带的搜索命令

在源码根目录执行：

```bash
source build/envsetup.sh
```

部分 AOSP 分支提供以下搜索辅助函数：

```bash
jgrep bindApplication
cgrep IPCThreadState
sgrep ActivityTaskManagerService
mgrep SystemUI
```

一般用途：

| 命令 | 主要搜索范围 |
|---|---|
| `jgrep` | Java 源码 |
| `cgrep` | C/C++ 源码 |
| `sgrep` | 源码文件或更广泛的源码范围 |
| `mgrep` | Android.mk / Android.bp 等模块构建描述 |

具体搜索范围可能随 AOSP 分支里的 `envsetup.sh` 实现变化，可使用 `type jgrep`、`type cgrep` 或查看 `hmm` 帮助确认。

### 8.3 源码分析时推荐的跳转顺序

分析一个 Framework 功能时，建议按下面顺序推进：

1. **从入口方法开始**：例如 `Context.startActivity()`、`ActivityTaskManagerService`、`ActivityManagerService`。
2. **跳到接口定义**：遇到 `IInterface` / AIDL 接口时，先明确接口方法和 Stub / Proxy。
3. **跳到实现类**：查找接口实现和服务注册位置。
4. **查找引用**：确认谁调用、谁持有对象、谁注册回调。
5. **跨进程时切换层次**：从 Java Framework 进入 JNI / Native Binder，再进入 Binder Driver。
6. **遇到异步流程时跟踪 Handler、Executor、线程池或回调**：不要只沿着同步调用栈分析。
7. **必要时回到 Android.bp**：确认类/源文件所属模块、依赖和编译条件。

IDE 的调用层次只能展示语言服务能识别的静态调用关系。对于 Binder IPC、消息队列、Handler、动态注册回调、函数指针和运行时反射，仍然需要人工结合源码追踪。

---

## 9. 以 AOSP 常见模块为例组织源码阅读工作区

建议将源码阅读范围按研究主题拆成多个工作区，而不是永远打开整棵 AOSP。

### 9.1 Framework / SystemServer

建议目录：

```text
frameworks/base/core/java
frameworks/base/services/core/java
frameworks/base/services/java
frameworks/base/packages/SystemUI
```

关注内容：

- Activity / ActivityThread / Instrumentation；
- ActivityManagerService / ActivityTaskManagerService；
- WindowManagerService / WindowState / DisplayContent；
- PackageManagerService；
- SystemService、ServiceManager 和系统服务启动；
- SystemUI 的状态栏、导航栏、通知和系统交互。

### 9.2 Binder / Native

建议目录：

```text
frameworks/native/libs/binder
frameworks/native/cmds/servicemanager
frameworks/base/core/java/android/os
```

关注内容：

- Java `Binder` / `IBinder` / `BinderProxy`；
- Native `ProcessState` / `IPCThreadState`；
- `servicemanager`；
- Binder Driver（驱动源码是否在当前 checkout 中，取决于内核源码布局）。

### 9.3 SurfaceFlinger / 图形系统

建议目录：

```text
frameworks/native/services/surfaceflinger
frameworks/native/libs/gui
frameworks/native/libs/ui
frameworks/base/core/java/android/view
```

关注内容：

- Surface / SurfaceControl；
- BufferQueue / GraphicBuffer；
- BLASTBufferQueue；
- SurfaceFlinger Layer 和合成流程；
- ViewRootImpl 与窗口提交流程。

### 9.4 init / 属性系统 / SELinux

建议目录：

```text
system/core/init
system/core/property_service
system/sepolicy
```

关注内容：

- `FirstStageMain` / `SecondStageMain`；
- init.rc 解析和 action 执行；
- property service；
- `setprop` / `getprop`；
- SELinux domain、type、allow 规则。

### 9.5 音视频 / Media

建议目录：

```text
frameworks/av
frameworks/native/services
hardware/interfaces
```

关注内容：

- MediaCodec；
- AudioFlinger / AudioPolicyService；
- Camera / MediaProvider 相关模块；
- HAL 接口和 Binder/HIDL/AIDL 边界。

---

## 10. 常见问题排查

### 10.1 VSCode 中 F12 没有跳转，或者跳到错误位置

排查顺序：

1. 确认当前文件类型和语言服务是否正常启动；
2. C++ 检查 clangd Output 日志；
3. 检查 `compile_commands.json` 是否存在；
4. 检查当前 `.cpp` 是否在编译数据库中；
5. 检查数据库路径是否指向当前源码根目录；
6. 检查当前 lunch target 是否与研究的产品配置接近；
7. 如果文件属于 Android.mk 模块，确认它是否根本不在 Soong 数据库中。

### 10.2 clangd 提示找不到 compilation database

执行：

```bash
find /work/aosp/out -name compile_commands.json -print
```

如果实际路径不是：

```text
/work/aosp/out/soong/development/ide/compdb
```

就修改 `.vscode/settings.json` 中的 `--compile-commands-dir`。

如果使用自定义 `OUT_DIR`，不要继续使用默认 `out` 路径。

### 10.3 数据库里没有当前 C++ 文件

可以检查：

```bash
rg -n '目标文件名.cpp' /work/aosp/out/soong/development/ide/compdb/compile_commands.json
```

如果没有结果，可能原因包括：

- 当前文件不属于 Soong C/C++ 模块；
- 模块没有进入本次构建图；
- 当前文件属于 Android.mk；
- 使用了不匹配的 lunch target；
- 数据库只由局部模块构建生成。

这时不要简单地把 clangd 的报错归因于 IDE。需要检查模块构建描述和实际产品配置。

### 10.4 找不到 Android 内部头文件

检查 clangd 的编译命令是否包含正确的 `-I`、`-isystem` 和宏定义。

还要确认：

- 当前 workspace 是否打开了正确的源码根目录；
- compile database 中的 `directory` 和 `file` 路径是否仍然有效；
- AOSP checkout 是否移动过位置；
- 是否需要配置正确的 `--query-driver`。

源码目录移动后，旧的编译数据库可能保存了失效的绝对路径，应重新生成数据库。

### 10.5 Java 能打开源码，但 Android 类或依赖类标红

可能是：

- 没有使用 AIDEGen 生成工程依赖；
- 当前模块依赖的 JAR 尚未生成；
- JDK 与当前分支要求不匹配；
- 相关 AIDL 或资源生成类不存在；
- 选择的工程范围不完整。

先检查 AIDEGen 是否成功、IDE 是否打开了它生成的工程、项目 SDK 是否正确，再判断是否为缺失生成物。

### 10.6 生成代码无法跳转

例如 AIDL、资源 `R` 类、某些接口生成代码等，可能位于 `out/` 或其他生成目录。

如果此前从未运行相关生成步骤，源码阅读环境就可能缺少这些文件。No-Build Sync 和 AIDEGen `-s` 不会保证所有生成产物自动存在。

### 10.7 索引导致内存或 CPU 占用过高

建议：

- 先只索引 `frameworks/base`、`frameworks/native` 和 `system/core`；
- VSCode clangd 将 `-j=4` 降到 `-j=2`；
- 不要同时运行多个 AOSP 大工程索引；
- 排除 `.repo`、`.git/objects` 和不需要的 `out` 目录；
- 为 IDE 和 clangd 索引目录保留 SSD 空间；
- ASfP 尽量使用 32GB 或更高内存。

### 10.8 `repo sync` 后跳转不准确

源码更新后可能新增、删除或移动类及模块配置。

建议：

- ASfP：执行 No-Build Sync；
- VSCode Java / IDEA：重新运行 AIDEGen；
- VSCode C/C++：按需重新生成 `compile_commands.json`；
- 如果语言服务仍使用旧索引，重启 clangd 或清理对应 IDE 索引缓存。

---

## 11. 推荐落地配置与日常工作流

### 11.1 方案 A：机器条件允许，选择 ASfP

推荐环境：Ubuntu x86_64、32GB RAM 或更多、NVMe SSD。

操作顺序：

1. 安装 ASfP；
2. 指定 AOSP checkout 根目录；
3. 选择当前分支有效的 lunch target；
4. 首次只纳入 `frameworks/base`、`frameworks/native`、`system/core` 等重点目录；
5. 开启 C/C++ 支持（如果需要阅读 Native）；
6. 使用 No-Build Sync；
7. 测试 Java 与 C++ 的定义跳转、查找引用；
8. 后续按研究主题逐步增加目录。

### 11.2 方案 B：使用 VSCode，推荐组合

```text
VSCode
  ├── AIDEGen：Java 工程结构和模块依赖
  ├── Java Extension Pack：Java 语言服务
  ├── clangd：C/C++ 语义分析
  ├── compile_commands.json：Soong 编译参数
  ├── GitLens：源码历史和 blame
  └── ripgrep：补充文本搜索
```

实际操作：

1. 安装 VSCode 和扩展；
2. 运行 `source build/envsetup.sh` 和有效的 `lunch`；
3. 使用 AIDEGen `-i v -s` 生成 Java 工程；
4. 若希望 C++ 精确跳转，启用 Soong 编译数据库生成；
5. 运行 `m nothing` 生成编译数据库；
6. 配置 clangd 的 compile database 路径；
7. 将索引范围控制在常用模块；
8. 按需使用 `rg`、`jgrep`、`cgrep`、`sgrep` 辅助定位。

### 11.3 方案 C：只允许绝对只读、不执行构建系统

```text
VSCode / IDEA
  ├── 直接打开 AOSP 源码
  ├── 文件搜索与全文搜索
  ├── Java 基础语言索引
  ├── ripgrep
  ├── universal-ctags
  └── cscope
```

这种方案不需要运行 `m nothing`，也不依赖 Soong 生成编译数据库。但 C++ 精确语义跳转会受到明显限制。

### 11.4 最适合日常源码分析的索引范围

建议按主题拆成多个工作区：

| 工作区 | 核心目录 | 研究方向 |
|---|---|---|
| Framework | `frameworks/base` | AMS、WMS、PMS、Activity、Service |
| Binder | `frameworks/base/core/java/android/os`、`frameworks/native/libs/binder` | Java / Native Binder |
| Graphics | `frameworks/native/services/surfaceflinger`、`frameworks/native/libs/gui` | SurfaceFlinger、Surface、BufferQueue |
| Init | `system/core/init`、`system/sepolicy` | init、属性服务、SELinux |
| Media | `frameworks/av`、`hardware/interfaces` | 音视频、多媒体 HAL |
| SystemUI | `frameworks/base/packages/SystemUI` | 状态栏、导航栏、通知、系统 UI |

### 11.5 最终选择建议

对于以 AOSP Framework 源码分析为主的工程师，我建议：

- **首选 ASfP**：在满足 x86_64 和内存条件的 Ubuntu 机器上，先体验它的 AOSP 项目模型和 No-Build Sync；
- **VSCode 作为跨语言主力**：尤其在 C/C++ 研究中，clangd + compile database 的组合非常实用；
- **IDEA 用于 Java 专项**：如果你的 Java 阅读习惯和快捷键已经高度依赖 IDEA，就通过 AIDEGen 生成子工程，不必强迫自己切换；
- **不要一开始索引全仓库**：以模块为单位逐步扩大范围，通常更稳定、更容易排查问题。

最需要记住的区别是：

> Java 跳转重点在工程模型、源码根目录和 classpath；C/C++ 跳转重点在编译数据库、宏定义和头文件搜索路径。AOSP 的 IDE 配置要分别解决这两类问题。

---

## 12. 官方资料与参考链接

以下链接优先选用 Android Developers、AOSP Gitiles、LLVM 和 VSCode 官方文档。工具参数可能随分支更新，使用前建议查看当前分支的 README 或工具帮助。

1. [Android Studio for Platform：产品介绍](https://developer.android.com/studio/platform/intro)
2. [Android Studio for Platform：Linux 安装与系统要求](https://developer.android.com/studio/platform/install)
3. [Android Studio for Platform：创建或导入项目](https://developer.android.com/studio/platform/projects/create-project)
4. [Android Studio for Platform：项目配置与 Soong 工作流](https://developer.android.com/studio/platform/projects)
5. [AOSP AIDEGen 官方 README](https://android.googlesource.com/platform/tools/asuite/+/refs/heads/master/aidegen/README.md)
6. [Soong compile_commands.json 生成说明](https://android.googlesource.com/platform/build/soong/+/refs/heads/main/docs/compdb.md)
7. [clangd 安装与使用](https://clangd.llvm.org/installation)
8. [clangd 配置说明](https://clangd.llvm.org/config)
9. [VSCode C/C++ IntelliSense 配置](https://code.visualstudio.com/docs/cpp/configure-intellisense)
10. [AOSP 获取源码与入门](https://source.android.com/docs/setup/start)

