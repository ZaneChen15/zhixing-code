<p align="center">
  <img src="./assets/prod/logo.svg" alt="知行 ZhiXing" width="88" height="88" />
</p>

<h1 align="center">知行 ZhiXing</h1>

<p align="center">
  <strong>知行合一：本地优先、零遥测的多智能体编程桌面端与工作台</strong>
</p>

<p align="center">
  <em>非官方开源衍生版本 · 基于 T3 Code 源代码（MIT License）二次开发</em>
</p>

---

> **开源与商标声明**：**知行（ZhiXing）** 是基于 [T3 Code](https://github.com/pingdotgg/t3code) 源代码（MIT License）独立二次开发的**非官方衍生项目**，与 T3 Tools, Inc. 没有任何官方关联、合作或背书。

---

## 核心特性

- **零遥测（源码级硬锁定）**
  - 已在服务端源码中永久关闭产品使用遥测（PostHog）与中继连接追踪（Axiom），无论环境变量如何配置都不会向外发送统计数据。
  - 所有代码、对话历史、配置文件均保存在本机，不上传至任何第三方中继数据库。
- **知行终端流式输出风格（类 Claude Code 体验）**
  - 默认提供克制、高信息密度的终端流式输出视图：`❯` 扁平提示条、`●` 流式圆点、陶土橙 `✻` 运行态、`⎿` 树状工具调用详情。
  - 中英文分治排版：正文与中文使用现代无衬线字体，符号、路径与代码保留等宽字体。
  - 支持随时在 **设置 → 外观 → Output style** 中一键切换 `Terminal (Claude Code)` 与 `Classic` 经典视图。
- **多智能体统一调度**
  - 支持 Codex、Claude Code、Cursor、Grok、OpenCode、Antigravity，以及任意本地 **ACP（Agent Client Protocol）** 智能体（如 **DeepSeek Harness**）。
  - 每个智能体独立运行并复用各自的原生会话与上下文缓存（Prompt Cache）。
- **支持端到端加密公网远程访问**
  - 推荐使用 **Tailscale（底层 WireGuard 端到端加密）+ 手机浏览器直连**，无需公网 IP、不经过第三方云中继。

---

## 下载安装（Windows，推荐免编译）

不会源码编译的用户，可直接前往 **[GitHub Releases](https://github.com/ZaneChen15/zhixing-code/releases/latest)** 下载独立的 Windows x64 安装包（如 `ZhiXing-Setup-0.1.12-x64.exe`），双击即可完成安装并自动创建快捷方式（无需管理员权限，无需预先安装 Node.js 或 Vite+）。

> **首次运行提示**：个人开源安装包未购买商业代码签名证书，Windows Defender SmartScreen 可能会弹出「Windows 已保护你的电脑」提示。点击 **「更多信息」→「仍要运行」** 即可。每次发布均会在 Release 页面提供 `SHA-256` 校验值，可在 PowerShell 中运行 `Get-FileHash .\ZhiXing-Setup-*.exe -Algorithm SHA256` 核对完整性。

---

## 快速开始（从源码编译运行）

### 1. 环境准备

本项目使用 **Vite+ (`vp`)** 自动管理锁定版本的 Node.js 与 pnpm：

```powershell
# Windows (PowerShell)
irm https://vite.plus/ps1 | iex
```

```bash
# macOS / Linux
curl -fsSL https://vite.plus | bash
```

安装完成后重新打开终端（Windows 若未自动加载环境变量，可执行 `. "$env:APPDATA\vite-plus\env.ps1"`）。

### 2. 克隆与安装依赖

> Windows 建议开启长路径支持以避免部分依赖路径过长。

```powershell
git clone -c core.longpaths=true https://github.com/ZaneChen15/zhixing-code.git
cd zhixing-code
vp i
```

### 3. 编译并启动

```powershell
# 编译前端、本地服务端与 Electron 桌面端
vp run build:desktop

# 启动知行 ZhiXing 桌面端
vp run start:desktop
```

如果只需要开发调试网页版：

```powershell
vp run dev
```

---

## 常用使用指南

### 1. 切换输出风格

打开 **设置 → 外观（Appearance）→ Interface → Output style**：
- **Terminal (Claude Code)**（默认）：极简终端流式风格；
- **Classic**：传统聊天气泡风格。

### 2. 接入本地 ACP 智能体（以 DeepSeek Harness 为例）

对于未内置在默认列表中的本地 ACP 智能体，可以通过 **本地 ACP 命令** 接入：

1. 打开 **设置 → 提供方 → 添加提供方 → 显示更多 → 本地 ACP 命令**。
2. Windows 下由于本地 ACP 命令不经过 Shell 启动，请直接填写底层 `.exe` 与脚本路径（不要填 `.cmd`）：
   - **可执行文件**：`<你的安装目录>\DeepSeek Harness\DeepSeek Harness.exe`
   - **启动参数（逐行填写，每行一个）**：
     1. `--expose-internals`
     2. `<你的安装目录>\DeepSeek Harness\resources\app.asar\dsh\node_modules\@deepseek-ai\dsh-desktop-host\lib\cli.js`
     3. `--profile`
     4. `acp`
   - **环境变量**：添加 `ELECTRON_RUN_AS_NODE` = `1`
3. 保存后刷新提供方状态即可使用。

### 3. 公网端到端加密远程控制（Tailscale 方案）

无需公网 IP，不依赖第三方云中继，全程通过 **Tailscale（底层 WireGuard 端到端加密）** 实现手机 5G/外网直连家中电脑：

1. **电脑和手机两端安装 Tailscale 并登录同一账号**（个人免费版最多支持 100 台设备）：
   - **Windows 电脑**：访问 `https://tailscale.com/download/windows` 下载安装，或执行：
     ```powershell
     winget install Tailscale.Tailscale
     ```
     安装完成后点击任务栏右下角 Tailscale 图标 → **`Log in`** 登录。
   - **手机端（iOS / Android）**：安装 Tailscale App，登录**同一个账号**并打开顶部总开关（显示 **`Connected`**）。登录成功后，手机 Tailscale 设备列表中应能看到你的电脑主机名。
2. **在 Tailscale 网页后台开启 2 个 DNS 开关**：
   - 登录 `https://login.tailscale.com/admin/dns`（可用浏览器自带翻译查看）：
     - 找到 **`MagicDNS`** → 点击 **`Enable MagicDNS`**；
     - 向下滚动找到 **`HTTPS Certificates`** → 点击 **`Enable HTTPS`**。
3. **（推荐）配置本机策略文件锁死安全边界**：在管理员 PowerShell 中创建 `C:\Program Files\T3Code\policy.json`（沿用上游默认策略路径）：
   ```json
   {
     "schemaVersion": 1,
     "organization": "Local",
     "limits": {
       "telemetry": false,
       "connect": false,
       "clients": ["desktop", "local-browser", "remote"]
     }
   }
   ```
   重启知行 ZhiXing 后，将彻底禁用官方云中继并仅允许本地/Tailscale 访问。
4. **电脑端知行开启 Tailscale HTTPS**：
   - 打开 **设置 → 共享与访问**：先开启 **网络访问**，再开启 **Tailscale HTTPS**（端口保持默认 `443`，如被占用可改填 `8443`）；
   - 点击「启用」后应用会自动重启本地后端以生效；
   - **首次证书签发说明**：第一次访问 `https://<你的电脑名>.<tailnet>.ts.net` 时，Tailscale 需要向 Let's Encrypt 申请并缓存免费 SSL 证书（约 10 秒）。若刚重启完开关暂时显示关闭，等待约 10 秒后在浏览器访问一次该域名或重启一次知行，开关即会保持开启。
5. **手机扫码配对并「添加到主屏幕」（独立 App 体验）**：
   - 在知行 **设置 → 共享与访问** 右下角点击 **`+ 创建链接`**；
   - 在「访问本机的方式」中**不要停留在 `Local network`**，请切换到 **`Tailscale HTTPS`** 或 **`Tailscale IP`**（如需 100% 直连本机自建前端而不经过任何托管页，也可点击左下角 **`仅复制配对码`**，直接在手机浏览器访问 `https://<你的电脑名>.<tailnet>.ts.net/pair#token=<你的配对码>`）；
   - **使用手机系统自带「相机」App 扫描右侧二维码**（请勿使用微信扫一扫），用 Safari / Chrome 打开完成一次性配对；
   - 进入界面后点击浏览器菜单 **「分享 → 添加到主屏幕」**，手机桌面上即会生成一个带**知行墨黑图标**的全屏独立应用（无浏览器地址栏、永不过期、30 天活跃免重扫），出门使用 5G 流量也能随时端到端加密控制家中电脑。

> **使用提示**：远程控制时，家中电脑需保持开机、不休眠，且知行 ZhiXing 处于运行状态。

---

## 本地二次开发与分支管理建议

- `main`：保持随时可编译运行的稳定基线。
- 新增功能请从 `main` 切出独立分支，测试并通过 `vp run build:desktop` 后再合并：

```powershell
git checkout -b feat/your-feature
# 开发、测试、构建验证通过后
git add -A
git commit -m "feat: your change"
git checkout main
git merge feat/your-feature --no-ff
```

---

## 开源协议与归属声明

- 本项目源代码遵循 **[MIT License](./LICENSE)**，基于 [T3 Code](https://github.com/pingdotgg/t3code) 上游源码修改，完整保留原作者版权声明。
- 如需再次分发或二次开发，请遵守 MIT 协议并保留原版权与许可文本。

---

## 致谢

感谢 [Theo (t3dotgg)](https://github.com/t3dotgg) 及 [T3 Code](https://github.com/pingdotgg/t3code) 团队开源了优秀的基础架构与工程实现。
