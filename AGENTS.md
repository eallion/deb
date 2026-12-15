# AGENTS.md

本文件面向在本仓库工作的 AI Agent，列明可执行的 Linux / Git 命令、变更流程与安全边界，供仓库维护者审核。

- 仓库用途：维护 [deb-get](https://github.com/wimpysworld/deb-get) 外部源，只保存软件包解析脚本，不保存 `.deb` 实体。
- 默认工作目录：仓库根目录。
- 临时文件统一放在 `/tmp/opencode`，不得写入仓库。
- 本清单是操作规范，不构成一次性授权；涉及系统变更时，仍需以用户当次指令为准。
- **禁止 Agent 执行任何影响远端的写操作，包括但不限于 `git push`；远端推送必须由用户自行完成。**

## 1. 只读命令（可直接执行）

| 命令 | 用途 |
| :--- | :--- |
| `pwd` / `ls -la` / `find` / `stat` / `file` / `date` | 查看目录、文件、时间与类型 |
| `cat` / `grep` / `sed` / `cut` / `head` / `tail` / `sort` / `uniq` / `wc` / `tr` | 读取、筛选与统计文本 |
| `bash -n <file>` | 检查 shell 脚本语法，不执行脚本 |
| `curl -s` / `curl -sI` | 只读 GET 请求：GitHub API、raw 文件、Release 资产、HTTP 头 |
| `ar t` / `ar p` | 列出或读取 `.deb` 内的归档成员 |
| `dpkg -s <pkg>` / `dpkg -L <pkg>` | 查询已安装包状态与文件列表 |
| `deb-get show <pkg>` | 查看 deb-get 解析结果，不安装 |
| `which <cmd>` | 查询命令路径 |
| `git status` / `git diff` / `git log` / `git show` | 查看工作区与提交历史 |
| `git remote -v` / `git branch -vv` / `git ls-remote` / `git rev-parse` | 查看远端、分支与提交引用 |

## 2. 临时目录与解包命令（仅在 `/tmp/opencode` 内执行）

```bash
mkdir -p /tmp/opencode/<name>
curl -sL -o /tmp/opencode/<name>.deb <release-asset-url>
cd /tmp/opencode/<name>
ar t ../<name>.deb
ar x ../<name>.deb
tar -xzf control.tar.gz        # 或 tar -xJf control.tar.xz / tar --zstd -xf control.tar.zst
cat control
```

清理时只允许删除本次创建的精确路径：

```bash
rm -rf /tmp/opencode/<name>
```

禁止对仓库、`$HOME`、`/` 或未确认路径执行 `rm -rf`。

## 3. 系统变更命令（需用户明确同意）

| 命令 | 说明 |
| :--- | :--- |
| `sudo deb-get update` | 刷新源清单与包脚本 |
| `sudo deb-get install <pkg>` | 安装包，会下载并调用 apt/dpkg |
| `sudo deb-get upgrade` | 升级 deb-get 管理的软件 |
| `sudo apt install <pkg>` / `sudo dpkg -i <file>.deb` | 仅在任务明确要求时使用 |

约定：

- 不主动安装、卸载或升级软件；用户明确要求后才执行。
- 优先使用 `sudo -n` 探测免密；无免密权限时报告用户，不尝试保存或修改 sudo 配置。
- 执行后报告关键输出（版本、状态、错误原因）。

## 4. Git 本地写操作（主动执行，禁止任何远程写操作）

```bash
git add eallion/packages/<pkg> eallion/manifest README.md
git commit -m "feat: <pkg>"
```

约定：

- 提交信息沿用仓库风格：`feat: <pkg>`、`fix: ...`、`docs: ...`、`chore: ...`。
- `git add` 使用明确文件路径，避免误加缓存、`.deb`、日志或临时文件。
- 提交前必须通过第 6 节校验。
- 修改完成并通过校验后，Agent 应主动执行 `git add` 与 `git commit`，无需等待额外确认。
- 用户仅在 push 前人工审核一次；提交后告知用户 commit 信息与变更摘要，由用户自行推送。
- Agent 只做本地提交，不得代为推送。
- 用户推送后，`raw.githubusercontent.com` 可能有约 5 分钟 CDN 缓存，需等待缓存刷新后再验证 `deb-get update`。

禁止命令（任何情况下均不得执行）：

- `git push` / `git push --force` / `git push -f`
- `git push --tags` / `git push --delete` / 删除远端分支或标签
- `git remote add` / `git remote remove` / `git remote set-url` 等远端配置变更
- `git reset --hard` / `git clean -fdx` / `git rebase` 等破坏或改写历史的命令
- 修改 Git 全局配置、删除或新增 SSH Key、改写远端地址
- 通过 `gh`、GitHub API 或其他工具创建、修改、删除远端 Release、分支、标签、Issue、PR 等

## 5. 禁止与高风险操作

- 不执行 `rm -rf /`、`rm -rf ~`、`rm -rf .git`、`chmod -R 777` 等破坏性命令。
- 不读取、打印、提交 `DEBGET_TOKEN`、GitHub Token、SSH 私钥等敏感信息。
- 不修改 `/etc/sudoers`、`/etc/environment` 等系统配置，除非任务明确要求并说明风险。
- 不提交 `*.deb`、`*_extract`、`*.log`、`*.tmp`、`.env` 等文件。
- 不执行来源不明的脚本或二进制。

## 6. 新增 / 修改软件包的标准流程

1. 查询上游 Release 与资产名称：

   ```bash
   curl -s "https://api.github.com/repos/<owner>/<repo>/releases?per_page=100" \
     -H "User-Agent: deb-get"
   ```

2. 下载并检查 `.deb` 元数据（临时目录内）：

   ```bash
   curl -sL -o /tmp/opencode/<pkg>.deb <asset-url>
   mkdir -p /tmp/opencode/<pkg> && cd /tmp/opencode/<pkg>
   ar x ../<pkg>.deb
   tar -xf control.tar.* && cat control
   ```

   确认 `Package`、`Version`、`Architecture`，脚本文件名必须与 `Package` 一致。

3. 修改文件：

   - 新增 `eallion/packages/<pkg>`
   - 在 `eallion/manifest` 中按字母序加入包名
   - 在 `README.md` 软件清单表格中补充对应行

4. 本地校验：

   ```bash
   bash -n eallion/packages/<pkg>

   tail -n +2 eallion/manifest | while read -r p; do
     [ -f "eallion/packages/$p" ] || echo "MISSING $p"
   done

   for p in eallion/packages/*; do
     grep -qx "$(basename "$p")" eallion/manifest || echo "UNLISTED $p"
   done
   ```

5. 用真实 Release 数据模拟稳定版 / 预发布版解析，确认下载 URL 与 `VERSION_PUBLISHED` 正确。

6. 主动本地提交（不推送）：

   ```bash
   git add eallion/packages/<pkg> eallion/manifest README.md
   git commit -m "feat: <pkg>"
   ```

   修改通过校验后直接提交，无需等待用户确认；提交后告知用户 commit 信息，由用户审核并自行 `git push`。

7. 用户推送并等待 CDN 刷新后，验证源可用：

   ```bash
   sudo deb-get update
   deb-get show <pkg>
   ```

## 7. 仓库校验规则（与 CI 保持一致）

- `eallion/manifest` 第一行必须为：
  `https://raw.githubusercontent.com/eallion/deb-get/main/eallion`
- `manifest` 中每个包名都必须存在对应的 `eallion/packages/<name>`。
- `eallion/packages/` 下的每个文件都必须登记在 `manifest` 中。
- 所有包脚本必须通过 `bash -n`。
- 包脚本无 shebang、无 `.sh` 后缀。
- `scripts/check-upstream` 必须通过，且不得报告未声明的上游重名包；有意覆盖上游同名包时必须登记在 `eallion/overrides`。
- CI `Upstream Sync` 会自动删除官方新收录的「同名且同一软件」的包并发布 Release；此操作由 GitHub 云端执行，本机 Agent 不执行任何远端写操作。

## 8. 输出与汇报约定

- 修改前先读取相关文件，保持与现有脚本风格一致。
- 执行失败时说明真实原因（如 CDN 缓存、资产命名变化、网络/权限问题），不隐瞒错误。
- 完成修改并通过校验后，主动执行本地提交；用户仅在 push 前人工审核一次。
- 涉及新增包时，汇报：包名、架构、匹配规则、版本提取方式、校验结果、是否已在本地提交。
- 不得声称已推送；推送状态只能由用户在仓库远端确认。
