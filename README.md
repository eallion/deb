# eallion/deb-get

基于 [deb-get](https://github.com/wimpysworld/deb-get) 的个人第三方软件包扩展仓库（External Repository）。

本仓库仅提供软件包解析与抓取定义，不存储任何 `.deb` 实体文件。所有安装包均在客户端执行时通过 GitHub API 或官方节点动态解析并下载自官方 Release。

## 客户端接入方式

在 Ubuntu 客户端执行以下命令添加本仓库：

```bash
echo "https://raw.githubusercontent.com/eallion/deb-get/main/eallion" | sudo tee /etc/deb-get/eallion.repo
sudo deb-get update
```

## 基础使用（标准软件）

对于标准软件，直接执行对应的安装命令即可，后续通过 `sudo deb-get upgrade` 自动追踪更新。

以 `anyzone` 为例：

```bash
# 安装
sudo deb-get install anyzone

# 全量更新
sudo deb-get update
sudo deb-get upgrade
```

## 已收录软件清单

| 软件名 (APP) | 上游来源 | 基础安装命令 |
| :--- | :--- | :--- |
| `anicraft` | [storytold/anicraft](https://github.com/storytold/anicraft) | `sudo deb-get install anicraft` |
| `anytype` | [anyproto/anytype-ts](https://github.com/anyproto/anytype-ts) | `sudo deb-get install anytype` |
| `anyzone` | [eallion/anyzone](https://github.com/eallion/anyzone) | `sudo deb-get install anyzone` |
| `artcraft-launcher` | [storytold/craft-launcher](https://github.com/storytold/craft-launcher) | `sudo deb-get install artcraft-launcher` |
| `brows3` | [rgcsekaraa/brows3](https://github.com/rgcsekaraa/brows3) | `sudo deb-get install brows3` |
| `cadcraft` | [storytold/cadcraft](https://github.com/storytold/cadcraft) | `sudo deb-get install cadcraft` |
| `cc-switch` | [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | `sudo deb-get install cc-switch` |
| `craft-anything` | [storytold/craft-anything](https://github.com/storytold/craft-anything) | `sudo deb-get install craft-anything` |
| `designcraft` | [storytold/designcraft](https://github.com/storytold/designcraft) | `sudo deb-get install designcraft` |
| `easytier` | [EasyTier/Easytier](https://github.com/EasyTier/Easytier) | `sudo deb-get install easytier` |
| `easytier-gui` | [EasyTier/Easytier](https://github.com/EasyTier/Easytier) | `sudo deb-get install easytier-gui` |
| `effectcraft` | [storytold/effectcraft](https://github.com/storytold/effectcraft) | `sudo deb-get install effectcraft` |
| `figcraft` | [storytold/figcraft](https://github.com/storytold/figcraft) | `sudo deb-get install figcraft` |
| `filmcraft` | [storytold/filmcraft](https://github.com/storytold/filmcraft) | `sudo deb-get install filmcraft` |
| `flclash` | [chen08209/FlClash](https://github.com/chen08209/FlClash) | `sudo deb-get install flclash` |
| `fluxdown` | [zerx-lab/FluxDown](https://github.com/zerx-lab/FluxDown) | `sudo deb-get install fluxdown` |
| `kubo` | [ipfs/kubo](https://github.com/ipfs/kubo) | `sudo deb-get install kubo` |
| `lightcraft` | [storytold/lightcraft](https://github.com/storytold/lightcraft) | `sudo deb-get install lightcraft` |
| `linuxqq` | [im.qq.com](https://im.qq.com/linuxqq/) | `sudo deb-get install linuxqq` |
| `loopcraft-nightly` | [storytold/loopcraft](https://github.com/storytold/loopcraft) | `sudo deb-get install loopcraft-nightly` |
| `magpie` | [yetone/magpie](https://github.com/yetone/magpie) | `sudo deb-get install magpie` |
| `magpie-daily` | [yetone/magpie](https://github.com/yetone/magpie) | `sudo deb-get install magpie-daily` |
| `magpie-every` | [yetone/magpie](https://github.com/yetone/magpie) | `sudo deb-get install magpie-every` |
| `mailcraft` | [UCSLabs/mailcraft](https://github.com/UCSLabs/mailcraft) | `sudo deb-get install mailcraft` |
| `materialcraft` | [storytold/materialcraft](https://github.com/storytold/materialcraft) | `sudo deb-get install materialcraft` |
| `moke` | [talebook/moke](https://github.com/talebook/moke) | `sudo deb-get install moke` |
| `motty` | [t8y2/motty](https://github.com/t8y2/motty) | `sudo deb-get install motty` |
| `mygit` | [Binaryify/MyGit](https://github.com/Binaryify/MyGit) | `sudo deb-get install mygit` |
| `notecraft` | [AlienTechSoftware/notecraft](https://github.com/AlienTechSoftware/notecraft) | `sudo deb-get install notecraft` |
| `orca-ide` | [stablyai/orca](https://github.com/stablyai/orca) | `sudo deb-get install orca-ide` |
| `oxideterm` | [AnalyseDeCircuit/oxideterm](https://github.com/AnalyseDeCircuit/oxideterm) | `sudo deb-get install oxideterm` |
| `piclist` | [Kuingsmile/piclist](https://github.com/Kuingsmile/piclist) | `sudo deb-get install piclist` |
| `rustdesk` | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | `sudo deb-get install rustdesk` |
| `sheshell` | [spf13/sheshell](https://github.com/spf13/sheshell) | `sudo deb-get install sheshell` |
| `solidcraft` | [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) | `sudo deb-get install solidcraft` |
| `soundcraft` | [storytold/soundcraft](https://github.com/storytold/soundcraft) | `sudo deb-get install soundcraft` |
| `stencilcraft-nightly` | [storytold/stencilcraft](https://github.com/storytold/stencilcraft) | `sudo deb-get install stencilcraft-nightly` |
| `switch-hosts` | [oldj/switchHosts](https://github.com/oldj/switchHosts) | `sudo deb-get install switch-hosts` |
| `texturecraft` | [storytold/texturecraft](https://github.com/storytold/texturecraft) | `sudo deb-get install texturecraft` |
| `variety` | [varietywalls/variety](https://github.com/varietywalls/variety) | `sudo deb-get install variety` |
| `vectorcraft` | [storytold/vectorcraft](https://github.com/storytold/vectorcraft) | `sudo deb-get install vectorcraft` |

---

## 版本通道选择（正式版与测试版）

### 默认通道：锁定稳定正式版
所有 GitHub 托管的软件包默认均通过过滤规则自动排除 `alpha`、`beta`、`rc`、`preview`、`dev`、`nightly` 构建，确保默认安装和升级时仅拉取正式发布的稳定版本。

### 可选通道：体验预发布/测试版
如果需要安装或测试上游的最新 Alpha / Beta / Pre-release 版本，可以在执行命令时通过环境变量指定通道：

```bash
# 方式 1：指定 beta 通道
sudo DEBGET_CHANNEL=beta deb-get install <app>

# 方式 2：开启预发布标记
sudo DEBGET_PRERELEASE=1 deb-get install <app>
```

> **注意**：由于 `sudo` 默认会重置环境变量，若希望临时传入的环境变量生效，请确保已按照下方说明配置了 `/etc/sudoers.d/debget_token` 中的环境变量保留规则。

---

## GitHub API 请求配额与速率限制优化

### 背景与限流说明
GitHub API 对未提供认证 Token 的匿名 IP 请求限制为 **60 次/小时**。当收录的软件较多或频繁运行 `deb-get update` 时，容易触发 HTTP 403 速率限制（Rate Limit Exceeded）。

配置 GitHub Personal Access Token（经典 Token 仅需默认读取权限或无 scope 的细粒度 Token 即可）后，API 请求配额将直接提升至 **5000 次/小时**。

### 第一步：配置 Sudo 环境变量保留（必须执行）
Ubuntu 的 `sudo` 默认启用了安全策略 `env_reset`，**执行任何 `sudo` 命令时都会强制清空自定义环境变量**（包括从 `/etc/environment` 或用户 Shell 中导出的变量）。

因此，必须配置一行 Sudoers 白名单规则，允许 `sudo` 保留 `DEBGET_TOKEN` 及可选通道变量：

```bash
echo 'Defaults env_keep += "DEBGET_TOKEN DEBGET_CHANNEL DEBGET_PRERELEASE"' | sudo tee /etc/sudoers.d/debget_token
```

> 配置此白名单后，无论通过以下哪种方式设置变量，执行 `sudo deb-get update` 或 `sudo DEBGET_CHANNEL=beta deb-get install <app>` 时都能正常读取变量，无需每次手动添加 `-E` 参数。

---

### 第二步：选择环境变量注入方式

#### 方案 A：跨 Shell 统一标准方案（推荐）
直接将 Token 写入系统级环境配置文件 `/etc/environment`（注意：**值不要加引号**，`pam_env` 不保证剥离引号）：

```bash
echo 'DEBGET_TOKEN=ghp_你的GitHubToken' | sudo tee /etc/environment
```

* **优势**：
  * 符合 POSIX 与 Linux PAM 标准；
  * **完全跨 Shell 兼容**：对 Fish、Bash、Zsh 均原生通用，登录系统后自动全局生效。
* **注意**：
  * `/etc/environment` 由 PAM（`pam_env`）在**登录会话**时读取。修改后需**注销并重新登录**（或重启）才会生效；已打开的 Shell 终端不会自动刷新，`sudo deb-get update` 读取的是 Shell 启动时的环境快照；
  * 若此前曾在 `systemd --user` 环境（`systemctl --user set-environment`）设置过同名变量，图形会话内的进程会优先使用 systemd 环境的值，请一并清除（`systemctl --user unset-environment DEBGET_TOKEN`），避免与 `/etc/environment` 不一致。

#### 方案 B：各 Shell 独立配置方案
如果偏好在个人用户的 Shell 配置中独立维护：

* **Fish**（编辑 `~/.config/fish/config.fish`）：
  ```fish
  set -gx DEBGET_TOKEN "ghp_你的GitHubToken"
  ```
* **Bash**（编辑 `~/.bashrc`）：
  ```bash
  export DEBGET_TOKEN="ghp_你的GitHubToken"
  ```
* **Zsh**（编辑 `~/.zshrc`）：
  ```zsh
  export DEBGET_TOKEN="ghp_你的GitHubToken"
  ```

*(注：如果未执行上述第一步的 sudoers 白名单配置，则每次运行命令必须使用 `sudo -E deb-get update` 显式透传环境变量)*

---

## 特殊软件与版本选择说明

针对上游存在多版本、不同架构变体或非 GitHub 托管的特殊场景，本仓库作了如下区分与处理：

### 1. RustDesk：默认使用 Wayland 无人值守版
* **版本说明**：本仓库的 `rustdesk` 优先于 `deb-get` 官方仓库（`01-main`）中的同名包，默认下载上游 `rustdesk-unattended-wayland` 构建，针对 Wayland 显示协议定制，支持无人值守远程连接，免去本地手动弹框确认。
* **限制**：上游仅在部分版本提供该构建，且目前仅提供 x86_64（`amd64`）；脚本会自动选择最新的可用版本。
* **安装方式**：
  ```bash
  sudo deb-get install rustdesk
  ```

### 2. EasyTier：核心服务（CLI）与 图形界面（GUI）
* **版本区别**：
  * **`easytier`**：去中心化 Mesh VPN 核心服务（CLI / 无头环境 / 服务器）。上游目前主要提供 GUI 的 `.deb` 包及 CLI 脚本，仓库内已独立预留 CLI 匹配规则，并向下兼容保底。
  * **`easytier-gui`**：包含完整系统托盘与网络拓扑可视化界面的官方桌面端。
* **安装方式**：
  ```bash
  # 桌面端安装 GUI
  sudo deb-get install easytier-gui

  # 核心服务
  sudo deb-get install easytier
  ```

### 3. Anytype：稳定正式版保障
* **特性说明**：Anytype 上游常将带 `-alpha` 标识的预发布构建设为最新发布版本。
* **处理逻辑**：脚本默认过滤排除测试版，确保始终获取正式稳定版；在指定 `DEBGET_CHANNEL=beta` 时可体验 Alpha 测试版本。
* **安装方式**：
  ```bash
  sudo deb-get install anytype
  ```

### 4. Linux QQ：腾讯官方动态直链与验签
* **特性说明**：Linux QQ 非 GitHub 托管，由腾讯 CDN 官方维护，下载直链具有防盗链动态过期签名。
* **处理逻辑**：脚本内已内置自动化请求腾讯官方 RPC 验签接口（`UrlSign/GetSign`），确保拉取到的直链带有有效时效安全参数。
* **安装方式**：
  ```bash
  sudo deb-get install linuxqq
  ```

### 5. Magpie：官方无 .deb，运行时包装为 deb
* **特性说明**：上游仅发布 `magpie-linux-<arch>` 裸二进制，不提供 `.deb`；且每日多次发版，官方提供了三个更新通道（`magpie update channel stable|daily|every`，见官网文档）。本仓库把三个通道全部做成独立包：
  * **`magpie`（Stable，推荐）**：每周发布 1 个、公开满 3 天的版本，版本来自官网 feed `https://usemagpie.ai/api/latest?channel=stable`；
  * **`magpie-daily`（Daily）**：每天发布 1 个通过测试的版本，feed 为 `https://usemagpie.ai/api/latest?channel=daily`；
  * **`magpie-every`（Every）**：随每个版本发版（每天多次），feed 为 `https://usemagpie.ai/api/latest?channel=every`。
* **包装方式**：脚本在 `post_download` 阶段把官方二进制包装为最小 `.deb`（`/usr/bin/magpie` + 桌面入口）。三个包共用同一个二进制，deb 之间互为 `Conflicts`，同一时刻只能安装其中一个。
* **依赖**：`libwebkit2gtk-4.1-0`、`libgtk-3` 等桌面库，由 deb 的 `Depends` 声明。
* **注意**：通道间切换时版本号可能降低（如 `every`→`stable`），deb-get 不会自动降级，需先 `sudo deb-get remove <旧包>` 再安装目标通道包。
* **安装方式**：
  ```bash
  # 稳定版（每周更新，推荐）
  sudo deb-get install magpie

  # 每日版（每天更新）
  sudo deb-get install magpie-daily

  # 每次发版随更（每天多次）
  sudo deb-get install magpie-every
  ```

### 6. ArtCraft Craft Apps 与 Launcher：本仓库收录的 18 个应用
* **特性说明**：合并 [getartcraft.com/apps](https://getartcraft.com/apps) 与 [craft-launcher](https://github.com/storytold/craft-launcher) 应用目录（launcher-catalog.toml）共 23 个应用（19 个 storytold 官方 + 3 个 community：`solidcraft`、`mailcraft`、`notecraft`）。其中 5 个官方应用（`deckcraft`、`gridcraft`、`pdfcraft`、`photocraft`、`wordcraft`）已被 deb-get 官方 `01-main` 收录，本仓库提供剩余 18 个：`anicraft`、`artcraft-launcher`、`cadcraft`、`craft-anything`、`designcraft`、`effectcraft`、`figcraft`、`filmcraft`、`lightcraft`、`loopcraft-nightly`、`mailcraft`、`materialcraft`、`notecraft`、`solidcraft`、`soundcraft`、`stencilcraft-nightly`、`texturecraft`、`vectorcraft`。
* **下载来源**：有稳定版的应用使用 GitHub 官方 Release 的 `.deb` 资产（`https://github.com/<owner>/<app>/releases/latest`），资产命名 `linux-x86_64` / `linux-aarch64`，已按 `HOST_ARCH` 映射；仅发布 nightly 构建的应用（`loopcraft`、`stencilcraft` 等）改用 release 列表模式，deb 安装包名为 `*-nightly`。
* **注意**：均为 early alpha / in development 阶段，发布频繁，`deb-get upgrade` 会经常提示更新，属正常现象。部分应用（如 `filmcraft`、`soundcraft`、`effectcraft`、`notecraft`、`loopcraft-nightly`）依赖 `libasound2` 音频库。
* **安装方式**：
  ```bash
  sudo deb-get install anicraft
  sudo deb-get install artcraft-launcher
  sudo deb-get install cadcraft
  sudo deb-get install craft-anything
  sudo deb-get install designcraft
  sudo deb-get install effectcraft
  sudo deb-get install figcraft
  sudo deb-get install filmcraft
  sudo deb-get install lightcraft
  sudo deb-get install loopcraft-nightly
  sudo deb-get install mailcraft
  sudo deb-get install materialcraft
  sudo deb-get install notecraft
  sudo deb-get install solidcraft
  sudo deb-get install soundcraft
  sudo deb-get install stencilcraft-nightly
  sudo deb-get install texturecraft
  sudo deb-get install vectorcraft  ```
---

## 上游收录检查与自动同步

`scripts/check-upstream` 会把本仓库的包与 `deb-get` 官方仓库（`wimpysworld/deb-get` 的 `01-main`）对比，并按命中情况分为三类：

- **同名且同一软件**（按 `get_github_releases` 的 `owner/repo`、`WEBSITE` 指纹确认）：自动处理；
- **同名但未确认同一软件**：只报告，不自动处理（可能只是重名）；
- **同一项目被官方改用其他包名**：只报告，不自动处理。

自动化方式：

- GitHub Actions `Upstream Check`（每天 03:00 UTC，`eallion/` 变更时也触发）：只检查并输出报告，发现重复时任务失败、结果写入 Job Summary；同时运行 `scripts/check-craft`，对比 ArtCraft 应用目录（`getartcraft.com/launcher-catalog.toml`）并输出报告；以及运行 `scripts/check-native-deb`，检查当前通过 `post_download` 包装的包（如 `kubo`、`sheshell`、`magpie*`）上游是否开始原生提供 `.deb` 资产（只报告，不自动切换）；
- GitHub Actions `Upstream Sync`（每天 04:00 UTC，可手动触发，权限 `contents: write`）：当官方新增「同名且同一软件」的包时，自动删除本仓库对应副本（含 `eallion/packages/`、`eallion/manifest`、`README.md` 表格行），提交推送，并发布一个 GitHub Release 列出因官方收录而删除的包；无变化时不修改仓库、不发布 Release；
- GitHub Actions `Craft Sync`（每天 05:30 UTC，可手动触发，权限 `contents: write`）：先检查 ArtCraft 应用目录有没有新应用，再看新应用是否已被官方 `01-main` 收录，未收录的自动生成 `eallion/packages/` 脚本、更新 `eallion/manifest` 与 `README.md`，提交推送并发布 GitHub Release；无新增时不修改仓库、不发布 Release；
- 确认要保留本仓库实现的包，写入 `eallion/overrides`，两套自动化都跳过；
- 本地执行：`scripts/check-upstream`（加 `--no-fail` 只输出报告、不影响退出码），`--prune` 输出待自动删除的包名；`scripts/check-craft`（加 `--add` 自动生成缺失的包并输出新增包名）；`scripts/check-native-deb` 检查包装类包的上游是否新增原生 `.deb`（只报告）。

## 维护规范

1. 新增软件脚本统一放置于 `eallion/packages/` 目录下，文件名为上游 `.deb` 的实际 `Package` 注册名；
2. 脚本无 Shebang，无 `.sh` 后缀，需确保可通过 `bash -n` 语法检测；
3. 将新增的软件名按字母升序追加至 `eallion/manifest` 文件中；
4. 提交代码时会自动触发 GitHub Actions 进行清单格式与脚本语法校验；
5. 新增包前先运行 `scripts/check-upstream`，确认上游 `01-main` 尚未收录。

