# Multifun Debug Tool — 通信调试上位机

> ### 维护状态：Python 版已停止维护
>
> - ❄️ `debug_tool/`（**Python + PySide6** 版，即旧版 `TcpTool.exe`）**自 v2.0 起停止维护**：不再修 bug、不再发版、不再由 CI 构建，仅作历史参考保留。
> - ✅ `multifun_serial/`（**Tauri 2 + React + Rust**，产品名 **Multifun Serial**）是唯一在维护的版本，新功能与问题修复都只在这里做。
> - **本仓库里没有特别说明时，提到的「问题 / bug / 需求」一律指 Rust 版。**
> - AI 助手 / 自动化脚本的改码约定见 **[AGENTS.md](AGENTS.md)**（默认不要改 Python 版）。

Multifun Serial 主打 TCP / UDP 联调与 ESP32 日志查看、烧录、固件合并，内置 VS Code 风格终端日志视图，支持深色 / 浅色主题切换。

## 功能一览

| 页面 | 功能 |
|---|---|
| **TCP 通信** | 客户端 / 服务端双模式，服务端支持多客户端；10 个发送框，文本与 HEX 格式 |
| **UDP 通信** | 客户端 / 服务端模式，支持广播、组播，多目标发送 |
| **ESP32 Log** | 串口实时日志查看，按级别着色（Error / Warning / Info / Debug / Verbose），日志默认自动保存到 `logs/` |
| **ESP32 烧录** | 基于乐鑫官方 **esptool** 的真实烧录 / 整片擦除 / **芯片检测**；芯片型号可选或自动检测；USB 插拔自动刷新串口 |
| **固件合并** | 读取 ESP-IDF `flasher_args.json` 按偏移合并多个 bin，自动从 `CMakeLists.txt` 读取项目名与版本号 |

界面细节：

- 日志区完整复刻 VS Code 输出面板的观感（Consolas 16px、22px 行距、`#181d27` 深底 + ANSI 配色，浅色主题有配套配色）
- 烧录页提供结构化「芯片信息」卡：芯片型号、晶振、USB 模式、MAC、Flash 容量 / 模式 / ID / 电压等，结果可选中复制
- 进度条独立成行并在右侧显示百分比，擦除 / 烧录大按钮，全程无需手动开串口（esptool 自动占用与释放）

## 下载

前往 [Releases](https://github.com/jasmine-502/Multifun_debug_tool/releases/latest) 下载最新版 **Multifun Serial** 的 Windows 安装包（`.msi`）。

> Python 版 `TcpTool.exe` 已不再由 GitHub Actions 构建，需要的话按下方「源码运行 / 打包」在本地自行打包；历史 Release 里的 exe 仍可下载。

## 仓库结构

```
Multifun_debug_tool/
├── multifun_serial/ Multifun Serial 上位机（Tauri 2 + React + Rust，本仓库主体，持续维护）
│   ├── src/                 前端（React + TS，features/ 下按功能分页）
│   ├── src-tauri/src/       Rust 后端（串口 / 日志 / 烧录 / 固件合并 / TCP / UDP）
│   └── scripts/             版本号同步等构建脚本
├── debug_tool/      Windows 上位机旧版（Python + PySide6，❄️ 已停止维护，仅作参考）
│   ├── qt_app.py            程序入口
│   ├── app/                 各功能标签页与核心模块
│   ├── tool/                固件合并核心逻辑
│   ├── packaging/           PyInstaller 打包配置与脚本
│   └── README.md            历史使用文档
├── esp_log_app/     ESP32 日志 Android 端（Kotlin + Jetpack Compose）
└── AGENTS.md        AI 助手改码约定（默认目标 = Rust 版，禁止改 Python 版）
```

## 源码运行 / 打包

### Multifun Serial（Rust 版，在维护）

```bash
cd multifun_serial
npm ci                                  # 前端依赖
npm run dev                             # tauri dev，热重载
npm run tauri -- build --bundles msi    # 出 MSI 安装包
```

> 版本号只改 `multifun_serial/package.json` 的 `version`，`scripts/sync-version.mjs` 会自动同步到 `tauri.conf.json` 与 `Cargo.toml`。

打 tag（`v*`）会触发 GitHub Actions 自动构建并发布 Release，产物只有 `multifun_serial` 的 MSI 安装包；**CI 里已无 Python 打包**。

### TcpTool（Python 版，已停止维护）

以下命令仅为想自己本地重现旧版的人保留，**不再接受功能更新与 bug 修复**：

```bash
# 安装依赖
pip install -r debug_tool/packaging/requirements.txt

# 源码运行
cd debug_tool
python qt_app.py

# Windows 打包（PyInstaller，默认产出单文件 dist\TcpTool.exe）
# 想要启动更快的目录版：先 set TCPTOOL_ONEDIR=1
packaging\build_exe.bat
```

## 文档

- **Multifun Serial（Rust 版）**：详见 **[multifun_serial/README.md](multifun_serial/README.md)**（设计基线、各页面实现、构建与发布说明）
- **AI 助手改码约定**：**[AGENTS.md](AGENTS.md)**
- **TcpTool（Python 版）历史文档**：[debug_tool/README.md](debug_tool/README.md)（已停止维护，仅供查阅）

## 版本历史

- **Multifun Serial（在维护）**：当前版本见 `multifun_serial/package.json` 的 `version`，历史版本见 [Releases](https://github.com/jasmine-502/Multifun_debug_tool/releases)。
- **TcpTool（Python 版，已冻结）**：停在 v1.7.0，版本历史见 [debug_tool/README.md 的「版本历史」](debug_tool/README.md#版本历史)。
