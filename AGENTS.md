# AGENTS.md — AI / 自动化助手操作约定

> 本文件是本仓库的「AI 入口说明」。任何 AI 编码助手（WorkBuddy / CodeBuddy、Claude Code、Cursor、Copilot 等）在动手改代码前，先读完这一页。

---

## 0. 一句话规则

**没指明版本时，用户说的「问题 / bug / 需求」一律指 `multifun_serial/`（Rust + Tauri 版）。**
`debug_tool/`（Python + PySide6 版）**已停止维护**，除用户明确点名，一个字都不要改。

---

## 1. 三个子项目

| 目录 | 技术栈 | 状态 | 能否改 |
|---|---|---|---|
| `multifun_serial/` | Tauri 2 + React 18 + TypeScript + Rust | ✅ **唯一在维护**，产品名 **Multifun Serial** | 可以，默认目标 |
| `debug_tool/` | Python 3.11 + PySide6，PyInstaller 打包成 `TcpTool.exe` | ❄️ **已停止维护（frozen）** | 默认禁止，仅明确点名时 |
| `esp_log_app/` | Kotlin + Jetpack Compose（Android 日志端） | 旁支，偶有维护 | 仅明确点名时 |

历史关系：`debug_tool/` 是 v1.x 的旧实现，`multifun_serial/` 是 v2.x 的重写版（功能逐项移植已完成）。两者功能重合，但**只有 Rust 版继续演进**。

---

## 2. 指令解析规则（重点）

用户说下面这些话，**没有点名版本 = 指 Rust 版**，改动落在 `multifun_serial/src`（前端）和 `multifun_serial/src-tauri/src`（Rust）：

- 报障类：「有个问题」「这个 bug」「报错了」「崩了」「没反应」「不生效」「对不上」
- 需求类：「改一下 X」「加个功能」「优化一下」「换个样式」
- 工程类：「打包」「构建」「发版」「版本号改成 X」

**只有出现以下关键词，才允许碰 Python 版**：
`python`、`PySide6`、`PySide`、`debug_tool`、`TcpTool`、`qt_app.py`、`packaging/`、`spec`、`旧版 exe`。

即便如此也只做点名的那一处改动：不顺手重构、不升级依赖、不"顺手把同样的 bug 也在 Python 版修一遍"。

**歧义处理**：如果一句话既可能指 Python 又可能指 Rust，先问一句「是 Rust 版（Multifun Serial）吧？」，别猜着去改 Python。

---

## 3. Python 部分（`debug_tool/`）硬性禁令

1. 不修改 `debug_tool/` 下任何源码、`packaging/TcpTool.spec`、`build_exe.bat`、`requirements.txt`。
2. 不把 Python 打包重新加回 `.github/workflows/`（CI 只构建 MSI，见下）。
3. 不删除、不移动 `debug_tool/` 目录，除非用户明确要求。
4. Python 版可作为**行为参照**读（同一功能在旧版怎么表现），但参照 ≠ 修改。
5. 新增功能不要「两版同步实现」，只做 Rust 版。

---

## 4. Rust 版代码地图

### 后端 `multifun_serial/src-tauri/src/`

| 文件 | 职责 |
|---|---|
| `lib.rs` | Tauri Builder 入口，注册所有 `commands::*` 命令、插件与全局状态 |
| `main.rs` | 仅调用 `lib::run()` |
| `commands.rs` | 前端可 `invoke` 的 IPC 命令层（串口 / 日志 / 烧录 / 合并 / TCP / UDP） |
| `state.rs` | `AppState`：串口、TCP、UDP、日志等全局共享状态 |
| `serial_reader.rs` | 串口读取线程、日志行切分与推送 |
| `log_parser.rs` | ESP32 日志解析、级别着色、过滤 |
| `codec.rs` | 文本 / HEX 编解码 |
| `ports.rs` | 串口枚举 |
| `esp_flash.rs` | 基于 esptool 的烧录 / 擦除 / 芯片检测（最大模块） |
| `firmware_merge.rs` | 按 `flasher_args.json` 偏移合并 bin、读项目名与版本号 |
| `tcp_client.rs` | TCP 客户端 / 服务端（多客户端） |
| `udp_socket.rs` | UDP 客户端 / 服务端、广播 / 组播 |

### 前端 `multifun_serial/src/`

| 路径 | 职责 |
|---|---|
| `App.tsx` / `main.tsx` | 应用外壳与路由 |
| `features/net/` | TCP / UDP 页面 |
| `features/esp-log/` | ESP32 日志页面 |
| `features/esp-flash/` | ESP32 烧录页面 |
| `features/firmware-merge/` | 固件合并页面 |
| `lib/ipc.ts` | 对 `invoke` 的封装（新增命令先在这里加类型化封装） |
| `lib/types.ts` / `lib/backend.ts` | 前后端共享类型与后端接口抽象 |
| `shell/` | 通用 UI 组件（Button / Card / PageShell / Switch） |
| `styles/` | 主题变量与全局样式 |

新增一个能力的标准链路：`commands.rs` 里加 `#[tauri::command]` → `lib.rs` 的 `generate_handler!` 注册 → `lib/ipc.ts` 加封装 → 对应 `features/*` 页面调用。

---

## 5. 构建与校验

```bash
cd multifun_serial
npm ci                                  # 前端依赖
npm run dev                             # tauri dev（热重载）
npm run build:web                       # tsc --noEmit + vite build，只校验前端
npm run tauri -- build --bundles msi    # 出 MSI 安装包
```

- 改完 Rust：在 `multifun_serial/src-tauri` 下跑 `cargo check`（全量 `cargo build` 很慢，除非需要产物）。
- 改完前端：跑 `npm run build:web`。
- **版本号唯一真相源**是 `multifun_serial/package.json` 的 `version`；`scripts/sync-version.mjs` 通过 `predev` / `prebuild` / `pretauri` 钩子把它同步进 `tauri.conf.json` 和 `src-tauri/Cargo.toml`。**改版本只改 `package.json`**，别手改另外两个文件。

---

## 6. CI 与发布

| 文件 | 触发 | 产物 |
|---|---|---|
| `.github/workflows/build-windows.yml` | push / PR 到 main、master（tag 时跳过） | `multifun-serial-msi` artifact |
| `.github/workflows/release.yml` | 打 `v*` / `V*` 标签，或 GitHub Release 创建 | 把 MSI 挂到 Release |

- **CI 里没有 Python 打包**，这是刻意为之，不要加回来。
- 不要自行打 tag、不要触发 Release、不要 `git push --force`。发版由用户手动打 tag。
- 不要提交 `src-tauri/target/`、`dist/`、`node_modules/`、`build/`。

---

## 7. 风格约定

- 注释、提交信息、文档一律中文，与现有代码保持一致。
- 不做无关的格式化 / 重命名 / 依赖升级；一个改动只解决一件事。
- 改完要能说清「改了哪些文件、为什么」，别只报「已完成」。
