# 玻尔 × 北化联合赛（BUCT P1）极速高质量全自动通关手册（Fast-Track Playbook）

> **用途**：将本文档连同你**新账号的 Playground API Token**直接发给任意新的 Coding Agent（Antigravity / Claude Code / Codex / Cursor 等），该 Agent 将通过**共享底座 → 首题探路跑通提交 → 每题单版精造 + 1 次毒舌自审 → 其余 9 题并行量产提交**的极速高质闭环，在约 **15～25 分钟** 内从零完成全部 10 道赛题的原创 Skill 构建、全量校验与正式提交。
> 以下内容仅为此md文件具体运作模式，没有必要阅读

---

## 0. 小白一键启动提示词（仅需填你的 API Token）

```text
请严格按照附件《FAST_TRACK_AGENT_PLAYBOOK.md》执行，使用我提供的这个新账号 API，从零开始独立思考，用「共享底座 + 首题探路 + 单版精造 + 1次毒舌自审」极速方案尽快完成「玻尔 × 北化联合赛（BUCT P1）」全部 10 道赛题的开发并正式提交。

- PLAYGROUND_TOKEN: <在这里粘贴你的 asp_... API Token>
- 可选公开 GitHub 仓库（没有可直接删掉这一行，不影响提交）: <https://github.com/<你的用户名>/<仓库名>>

硬性纪律：
1. 先按 Phase 0 自动新建独立工作目录、写入专属凭据与防串号封装脚本（pg_isolated），所有提交必须走封装脚本并强制断言在线账号等于该 Token 对应账号，严禁误交到本机原有旧账号；
2. 严禁为每题写双份候选代码或造庞大仿真测试目录；每题从官方原始题面出发独立构思，只写 1 套精炼 Skill + 1 次 4 问毒舌自审就地修补；
3. 先用第 1 题跑通提交闭环拿到首个 Attempt ID，确认环境全绿后再并行推进其余 9 题并批量提交，追求简洁、快速、稳健一次通关！
```

---

## 1. 赛事与 10 道官方赛题清单

- **赛事入口**：`https://play.bohrium.com/station/buct/p1`
- **API 根地址**：`https://play.bohrium.com/api`
- **鉴权头**：`Authorization: Bearer <PLAYGROUND_TOKEN>`
- **赛题本质**：全部 10 题均为 **Harbor Skill-Authoring 任务**（平台将提交的 Skill 目录安装至 `/skills/weekly-skill`，在官方固定隐藏案例上与白板基础 Agent 对比评分）。

| 序号 | 类别 | Challenge ID | 赛题名称 | 公开 GitHub 链接 +5 附加分 |
|---|---|---|---|---|
| 01 | 阅读 | `product-arena-08-3027d350` | 阅读01｜文献文档解析 | 是（+5 分） |
| 02 | 阅读 | `product-arena-01-5a9928c1` | 阅读03｜文献翻译 | 是（+5 分） |
| 03 | 阅读 | `product-arena-06-6d8cf72b` | 阅读10｜文献总结与结构化笔记 | 是（+5 分） |
| 04 | 阅读 | `product-arena-09-0e8befd4` | 阅读14｜Nanopublication | 是（+5 分） |
| 05 | 阅读 | `product-arena-10-760d1a0b` | 阅读15｜文献知识图谱构建 | 是（+5 分） |
| 06 | 写作 | `product-arena-02-7051d92d` | 写作02｜学术语言润色 | 否 |
| 07 | 写作 | `product-arena-03-429cc14d` | 写作04｜参考文献与引用管理 | 否 |
| 08 | 写作 | `product-arena-04-4b82ad21` | 写作08｜引言与相关工作写作 | 否 |
| 09 | 写作 | `product-arena-05-64faa4a2` | 写作09｜方法与实验章节写作 | 否 |
| 10 | 写作 | `product-arena-07-865de7e4` | 写作13｜LaTeX 写作与编译 | 否 |

---

## 2. Phase 0：防串号强制隔离 + 共享底座一次性建好（~2 分钟）

> **防串号必读**：`@paper2arm/playground-cli` 在子进程缺少 `PLAYGROUND_TOKEN` 时会静默回退读取 `~/.config/playground/credentials.env`（旧账号）。由于 Agent 每条终端命令都在独立子进程运行，**禁止裸调 `playground`**，一切调用必须经由本工作区的 `pg_isolated` 封装脚本。

### 2.1 安装/校准最新版 Playground CLI
- **Windows (PowerShell)**：
  ```powershell
  $cliDir = Join-Path $env:LOCALAPPDATA "BohriumCliTools"
  New-Item -ItemType Directory -Force -Path $cliDir | Out-Null
  Push-Location $cliDir
  npm install https://play.bohrium.com/packages/paper2arm-playground-cli-0.1.58.tgz --no-audit --no-fund
  Pop-Location
  & (Join-Path $cliDir "node_modules\.bin\playground.cmd") --version
  ```
- **macOS / Linux**：`curl -fsSL https://play.bohrium.com/install.sh | bash && playground --version`

### 2.2 写入独立凭据、锁定目标账号并创建 `pg_isolated.ps1`

```powershell
$workRoot = "<自动新建的独立工作目录，例如 D:\buct_p1_fast_run>"
$newToken = "<用户提供的 asp_... PLAYGROUND_TOKEN>"

New-Item -ItemType Directory -Force -Path `
  "$workRoot\.secrets", "$workRoot\scripts", "$workRoot\challenges", `
  "$workRoot\submissions", "$workRoot\bundles", "$workRoot\shared" | Out-Null

# 1. 专属凭据文件（绝不修改 ~/.config/playground/credentials.env，绝不打包进 submissions/）
"PLAYGROUND_TOKEN=$newToken" | Set-Content -Encoding UTF8 "$workRoot\.secrets\credentials.env"

# 2. 立即核验并锁定新账号 user.id
$me = Invoke-RestMethod -Uri "https://play.bohrium.com/api/auth/me" -Headers @{ Authorization = "Bearer $newToken" }
if (-not $me.id) { throw "无效 Token：/api/auth/me 未返回账号信息" }
$me | ConvertTo-Json -Depth 5 | Set-Content -Encoding UTF8 "$workRoot\.secrets\locked_account.json"
Write-Output "LOCKED TARGET ACCOUNT: id=$($me.id) | name=$($me.name)"
```

创建 `<workRoot>\scripts\pg_isolated.ps1`（Linux/macOS 等价编写 `pg_isolated.sh`）：

```powershell
param([Parameter(ValueFromRemainingArguments = $true)][string[]]$PgArgs)
$ErrorActionPreference = "Stop"
$workRoot = Split-Path -Parent $PSScriptRoot
$credFile = Join-Path $workRoot ".secrets\credentials.env"
$lockFile = Join-Path $workRoot ".secrets\locked_account.json"
$pg = Join-Path $env:LOCALAPPDATA "BohriumCliTools\node_modules\.bin\playground.cmd"

$tokenLine = (Get-Content $credFile | Where-Object { $_ -match "^PLAYGROUND_TOKEN=" } | Select-Object -First 1)
$token = $tokenLine.Substring("PLAYGROUND_TOKEN=".Length).Trim()
$locked = Get-Content $lockFile -Raw | ConvertFrom-Json

$env:PLAYGROUND_API_BASE = "https://play.bohrium.com/api"
$env:PLAYGROUND_CREDENTIALS_PATH = $credFile
$env:PLAYGROUND_TOKEN = $token
Remove-Item Env:PLAYGROUND_AGENT_KEY_FILE -ErrorAction SilentlyContinue

if ($PgArgs.Count -gt 0 -and $PgArgs[0] -eq "submit") {
    $liveMe = Invoke-RestMethod -Uri "https://play.bohrium.com/api/auth/me" -Headers @{ Authorization = "Bearer $token" }
    if ($liveMe.id -ne $locked.id) {
        throw "ABORT ACCOUNT MISMATCH: expected $($locked.id) ($($locked.name)), got $($liveMe.id) ($($liveMe.name))!"
    }
    Write-Host "[ACCOUNT LOCK VERIFIED] Submitting as id=$($liveMe.id) name=$($liveMe.name)" -ForegroundColor Green
}

& $pg @PgArgs
exit $LASTEXITCODE
```

### 2.3 一次性构建 2 个全季共享工具（10 题直接复用，省 40% 耗时）
1. **`shared/verify_contract.py`**：零依赖 Python 3 通用契约验收器，负责校验 `/app/output/result.json` 与 `/input/case.json` 中的 `case_id` 及 `output_contract` 必填结构完全匹配（带 `--self-test`），后续直接复制到全部 10 题的 `scripts/` 下复用。
2. **`scripts/validate_all.py`**：一键全局质检脚本，扫描 `submissions/<cid>/` 校验：UTF-8 编码、文件数 `<= 50`、单文件 `<= 500 KB`、总大小 `<= 2 MB`、无符号链接、无 `__pycache__`/`.secrets`、YAML frontmatter 合法、`SKILL.md` CLI 命令与脚本 `--help` 100% 一致、全部 `*.py --self-test` 退出码 `0`。

---

## 3. Phase 1：一次性拉取全部 10 道官方最新题面（~30 秒）

```powershell
$credLine = (Get-Content "$workRoot\.secrets\credentials.env" | Where-Object { $_ -match "^PLAYGROUND_TOKEN=" } | Select-Object -First 1)
$token = $credLine.Substring("PLAYGROUND_TOKEN=".Length).Trim()
$headers = @{ Authorization = "Bearer $token" }

$ids = @(
  "product-arena-08-3027d350", "product-arena-01-5a9928c1", "product-arena-06-6d8cf72b",
  "product-arena-09-0e8befd4", "product-arena-10-760d1a0b", "product-arena-02-7051d92d",
  "product-arena-03-429cc14d", "product-arena-04-4b82ad21", "product-arena-05-64faa4a2",
  "product-arena-07-865de7e4"
)
foreach ($cid in $ids) {
  $c = Invoke-RestMethod -Uri "https://play.bohrium.com/api/challenges/$cid" -Headers $headers
  $c | ConvertTo-Json -Depth 10 | Set-Content -Encoding UTF8 "$workRoot\challenges\$cid.json"
  $c.content | Set-Content -Encoding UTF8 "$workRoot\challenges\$cid.md"
  Write-Output "Fetched $cid | $($c.title)"
}
```

---

## 4. Phase 2：首题探路 → 其余 9 题「单版精造 + 1 次毒舌自审」并行量产

> **速度与质量双保险纪律**：
> - **零先验剧透**：每题必须通读拉取的 `challenges/<cid>.md`，独立思考原创方案；
> - **严禁双份重写**：每题**只产出 1 套精炼 Skill**，绝不建 `red_candidate/`/`blue_candidate/` 或几十个仿真测试目录；
> - **体量克制、直击痛点**：单题目标 5–7 个干净 UTF-8 文件、开发耗时控制在 **1.5～3 分钟/题**；若当前 Agent 支持并行子代理，将剩余 9 题拆成 3–5 组并行推进，总时长控制在 **15～25 分钟**！

### Step 2.1 首题探路（Canary Run，~4 分钟）
先任选 1 道题（建议选结构清晰的写作题）完整走通 **设计 → 编写 → 1 次毒舌自审 → `validate_all.py` → 导出脱敏轨迹 → `pg_isolated.ps1 submit` 拿到第 1 个 `Attempt ID`**，立刻验证整个提交链路、账号锁定与轨迹格式 100% 畅通。

### Step 2.2 每题「单版精造」标准流程（从零思考，只写 1 版）
对每道题在 `submissions/<cid>/` 下精简交付：
1. **30 秒脑内选型（不写多余代码）**：读完 `challenges/<cid>.md` 后，先问自己“基础白板模型在本题最容易错在哪里？哪 1 个轻量级零依赖 Python 脚本能给它带来最大确定性增益？”，确定最稳的一条路线直接落地。
2. **精简标准目录（5–7 个 UTF-8 文本文件）**：
   - `SKILL.md`：合法 YAML frontmatter（`name`/`description`），紧凑清晰的执行步骤（明确写清 `/skills/weekly-skill`、`/input/case.json`、`task.md`、`/app/work`、`/app/output/result.json`、`case_id`、`output_contract`、64 请求 / 900 秒预算纪律、异常处理与 `verify_contract.py` 终检）；
   - `scripts/<domain_tool>.py`：零外部强依赖（仅用标准库 + 按需探测容器工具优雅降级），内置简短但覆盖正反用例的 `--self-test`；
   - `scripts/verify_contract.py`：直接复制 `shared/verify_contract.py`；
   - `README.md`：简明架构、依赖、自检命令与适用边界（兼顾生态贡献分）；
   - `examples/minimal_example.md`：最小合成调用示例（醒目标注为示例，非正式评测答案）。

### Step 2.3 1 次「红军 4 问毒舌自审」（~30 秒/题，就地修完即定稿）
每题写完后，不另建测试工程，立刻用挑刺视角快速自问 4 个致命问题，发现硬伤当场修改并重跑 `--self-test` 即可结束本题：
1. **输入变体防崩**：如果隐藏案例的文件名、目录层级或 JSON/文本格式和预期不同，脚本会自动探测适配还是直接崩溃？
2. **反误报检查**：校验逻辑是否会把合法的学术表达、等价单位或正常编号误判为致命报错并阻断输出？
3. **真实白板增益**：相比不加载 Skill 的基础模型，这套 Skill 是否真给出了可复核的确定性检查/结构化输出，而不是空泛套话？
4. **CLI 与契约 100% 一致**：`SKILL.md` 里写的每一个命令和 `--flag` 是否与脚本 `--help` 逐字一致，且最后一定会核验 `result.json` 的 `case_id` 与 `output_contract`？

---

## 5. Phase 3：全量验收、可选 GitHub +5、脱敏轨迹与一键批量提交

### 5.1 运行全局门禁
执行 `python -B "$workRoot\scripts\validate_all.py"`，确保全部 10 题 `PASS`、所有 `--self-test` 为 `rc=0`、零 `__pycache__`、零预制答案。

### 5.2 （可选）5 道阅读题公开 GitHub +5 附加分
若用户提供了公开 GitHub 仓库：仅复制说明文档与 `submissions/` 到纯净目录推送（绝不含 `.secrets/` 或轨迹），为 5 道阅读题写入 `GITHUB_URL.txt`（第 1 行目录链接，第 2 行 `SKILL.md`）并免登录实测 HTTP 200；若未提供则直接跳过，不留占位文件。

### 5.3 导出真实脱敏轨迹并批量提交剩余 9 题
将本次真实会话导出为 Format 2 JSONL（每行 `{"role": ..., "content": ...}`）至 `$workRoot\bundles\session_trace.jsonl`，正则脱敏全部 `asp_*`、`hht_*`、`sk-*`、`Bearer *` 并确认零残留后，通过 `pg_isolated.ps1` 校验并批量提交：

```powershell
# 1. 零密钥泄露检查 + 官方轨迹验证
if (Select-String -Path "$workRoot\bundles\session_trace.jsonl" -Pattern "asp_[0-9a-fA-F]{4,}|hht_[0-9a-zA-Z]{10,}|sk-[0-9a-zA-Z]{16,}" -Quiet) {
  throw "ABORT: secret leaked in trace!"
}
& "$workRoot\scripts\pg_isolated.ps1" trace validate --trace "$workRoot\bundles\session_trace.jsonl"

# 2. 批量提交全部尚未提交的题目（每次提交自动强制核验新账号身份）
foreach ($cid in $remainingIds) {
  & "$workRoot\scripts\pg_isolated.ps1" submit `
    --challenge-id $cid `
    --outputs "$workRoot\submissions\$cid" `
    --skill "$workRoot\submissions\$cid" `
    --trace "$workRoot\bundles\session_trace.jsonl" `
    --model "<MODEL_NAME>" `
    --harness "<HARNESS_NAME>" `
    --bundle-out "$workRoot\bundles\$cid-arm.zip"
}

# 3. 汇总核验全部 10 题已归属新账号
& "$workRoot\scripts\pg_isolated.ps1" auth status
& "$workRoot\scripts\pg_isolated.ps1" attempt list --limit 15
```

---

## 6. Phase 4：提交后查分

平台后台评测完成后，运行以下命令即可查看全部 10 题最新分数：
```powershell
& "$workRoot\scripts\pg_isolated.ps1" attempt list --limit 15
```
