### 项目简介

本仓库包含两类工具：

- **GT（随身调 / Great Tit）**：运行在手机上的调试与性能分析平台，支持 CPU/内存/流量/电量/流畅度等指标、日志与 Crash 查看、抓包、应用内参数调试、耗时统计、以及插件扩展等能力。
- **APT（Android Performance Tool）**：一个 **Eclipse 插件**，用于在电脑端通过 ADB 实时监控多个进程的 **CPU/内存数据曲线**，并支持 **自动 dump hprof、GC、PMAP/SMAP 分析**等能力，便于性能测试与问题定位。

官方介绍（可能已迁移/下线）：`http://gt.qq.com`

### 仓库结构

- **`android/`（Android GT）**
  - `GT_APP/`：GT 控制台 App 工程（Android Studio/Gradle）
  - `GT_SDK/`：GT SDK 源码（嵌入被测 App）
  - `GTDemo/`：示例工程（演示 SDK 集成与能力）
  - `GT_Report/`：离线报告模板（`result.html` + `data/`）
  - 多份原理说明文档（如流畅性/启动耗时/布局检测等）
- **`ios/`（iOS GT）**
  - `GT/Sources/`：GTKit 主要源码
  - `GTKit.xcodeproj/`：Xcode 工程
  - 详细说明见 `ios/README`
- **`APT_Eclipse_Plugin/`（Eclipse 插件：APT）**
  - 插件源码与打包配置，详细说明见 `APT_Eclipse_Plugin/README.md`

### 快速上手：Android GT（3.1 系列）

> 3.1 相比 2.x 的关键变化：**必须在被测应用内嵌 GT SDK**，不再支持“仅安装控制台 App 就能采集全部数据”的独立模式。

- **集成 SDK（推荐 Gradle）**
  - `implementation 'com.tencent.wstt.gt:gt-sdk:3.1.0'`
  - 在应用启动时调用：`GTRController.init(Context)`
- **开始测试与导出报告（概览流程）**
  - 安装 GT 工具（控制台 App）
  - 在 GT 中选择被测应用并开始测试
  - 导出 `data.js` 到本地目录（如 `/sdcard/GTRData`）或微信
  - 用导出的 `data.js` 覆盖 `android/GT_Report/data/data.js`，打开 `android/GT_Report/result.html` 查看报告

更完整细节见 `android/README.md`。

### 快速上手：iOS GT

- **代码位置**：`ios/GT/Sources`
- **工程**：`ios/GTKit.xcodeproj`
- **构建环境**：见 `ios/README`（仓库内说明为 Xcode7、iOS SDK 6.0+）

### 快速上手：APT Eclipse 插件

APT 是一个 Eclipse 视图/透视图插件，核心能力是“从设备拉取进程与性能数据 → 实时渲染曲线/表格 → 落盘日志 → 支持离线打开日志复现图表”。

- **前置条件**
  - 安装 Eclipse（`APT_Eclipse_Plugin/README.md` 推荐 *Eclipse for RCP and RAP Developers*）
  - Eclipse 安装 ADT 插件，并在 Preferences 中配置 **Android SDK Location**
  - 建议将 `adb` 加入 PATH
  - **注意**：插件对 “Android SDK 路径包含空格” 有明确限制提示
- **安装/编译**
  - 方式一：把已构建的插件 jar 放到 Eclipse 的 `plugins/` 目录，重启 Eclipse
  - 方式二：将 `APT_Eclipse_Plugin/` 作为工程导入 Eclipse 构建
  - 重启后：`Window` → `Open Perspective` → `Other` → 选择 **APT**
- **常用操作**
  - 连接手机后点击“刷新”获取进程列表，双击把进程加入“被测进程列表”
  - 点击“Start”开始采样，停止后可打开结果目录，或用 JFreeChart 打开历史 log
  - 右键菜单支持：PMAP/SMAP、DumpHprof、GC 等操作（详见 `APT_Eclipse_Plugin/README.md` 的注意事项）

### APT 代码结构与关键流程（简析）

APT 的组织方式比较清晰：**UI（Eclipse View）** + **采样 Provider（数据源）** + **Observer（图表/表格/文件输出）** + **ADB/DDMLib & 命令解析**。

- **插件入口与 UI 布局**
  - `APT_Eclipse_Plugin/plugin.xml`：注册视图与透视图（进程列表/CPU/内存/设置/PMAP/SMAP/StubAnalyzer 等）
  - `com.tencent.wstt.apt.ui.perspective.MainPerspectiveFactory`：定义 APT 透视图布局
  - `com.tencent.wstt.apt.ui.views.DevicesView`：初始化 APT（控制台、状态栏、DDMS），刷新设备/进程列表、提供 Start/刷新/打开结果/打开 log 等操作入口
- **任务与采样调度**
  - `com.tencent.wstt.apt.data.TestSence`：保存被测进程、采样周期、开关（CPU/内存/jiffies/hprof 等）
  - `com.tencent.wstt.apt.data.TestTaskManager`：根据场景创建多个 `TestTask`，用 `Timer` 周期调度采样
- **数据采集（Provider）与输出（Observer）**
  - Provider：`com.tencent.wstt.apt.chart.DataProvider` 及其实现（如 `CPUProvider`/`MemProvider`/`JiffiesProviderNew`）
  - Observer：把采样结果分发到不同出口
    - `ChartObserver`：更新实时曲线（JFreeChart）
    - `TableAllDataObserver` / `JiffiesTableObserver`：更新表格
    - `FileObserver`：写入 APT log 文件
    - `HprofDumpObserver`：触发 hprof dump（可设阈值）
    - `PidUpdateObserver`：在 PID 变化时同步 UI
- **ADB / 命令解析**
  - `com.tencent.wstt.apt.adb.DDMSUtil`：封装 ddmlib 设备连接、进程/调试能力
  - `com.tencent.wstt.apt.cmdparse.*`：执行 adb/shell 命令并解析输出（top、dumpsys meminfo/cpuinfo、pmap/smap 等）

### License

本仓库未在根目录提供统一的 `LICENSE` 文件，许可证以子模块为准：

- **APT**：`APT_Eclipse_Plugin/LICENSE.txt`（Apache-2.0；同时包含 JFreeChart/JCommon 等 LGPL 组件说明）
- **iOS GT**：`ios/LICENSE.TXT`（MIT；同时列出第三方依赖）

