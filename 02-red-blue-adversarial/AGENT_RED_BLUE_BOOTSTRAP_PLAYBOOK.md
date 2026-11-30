# 玻尔 × 北化联合赛（BUCT P1）红蓝双列对抗自评全自动通关手册（Red-Blue Adversarial Playbook）

> **用途**：将本文档连同你**新账号的 Playground API Token**（以及可选的公开 GitHub 仓库地址）直接发给任意新的 Coding Agent（Antigravity / Claude Code / Codex / Cursor 等），该 Agent 将完全在本地通过**红蓝双列独立开发 → 交叉攻防拆台 → 三类合成压力案例盲评打分（对照白板基线）→ 胜出/融合晋级**的闭环机制，自动完成全部 10 道赛题的原创 Skill 构建、全量校验与正式提交。
> 以下内容仅为此md文件具体运作模式，没有必要阅读

---

## 0. 小白一键启动提示词（仅需填你的 API Token，直接复制给任意新 Agent）

完全不懂技术的新用户，只需把本文件发给任意新的 Coding Agent，再复制下面这几行字、把 `<你的 asp_... Token>` 换成你自己的 API Token 即可（工作目录、模型名、账号锁定与 CLI 配置全部由 Agent 自动完成）：

```text
请严格按照附件《AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md》执行，使用我提供的这个新账号 API，从零开始独立思考，完成「玻尔 × 北化联合赛（BUCT P1）」全部 10 道赛题的开发、单轮红蓝对抗选优并尽快正式提交。

- PLAYGROUND_TOKEN: <在这里粘贴你的 asp_... API Token>
- 可选公开 GitHub 仓库（没有可直接删掉这一行，不影响提交）: <https://github.com/<你的用户名>/<仓库名>>

请务必遵守：
1. 先按 Phase 0 自动新建独立工作目录、写入专属凭据与防串号封装脚本（pg_isolated），所有提交命令必须走封装脚本并强制断言提交账号就是我上面这个 Token 对应的账号，严禁误交到本机原有旧账号；
2. 每道题从官方原始题面出发从零独立思考；本地红蓝对抗严格只跑 1 轮，快速对比打分选出更优版后直接校验提交，不要多轮反复拖延，尽量并行加速尽快完成全部 10 题正式提交；
3. 导出本次真实对话并自动脱敏密钥后提交，全部完成后给我汇总 10 题的账号确认信息和 Attempt ID。
```

---

## 1. 赛事与 10 道官方赛题清单

- **赛事入口**：`https://play.bohrium.com/station/buct/p1`
- **平台 API 根地址**：`https://play.bohrium.com/api`
- **鉴权方式**：`Authorization: Bearer <PLAYGROUND_TOKEN>`
- **任务形式**：全部 10 道题均为 **Harbor Skill-Authoring 任务**（提交可被 Agent 调用的通用 Skill 及必要文本资源；平台将 Skill 安装至 `/skills/weekly-skill`，并在官方固定隐藏案例上与不加载 Skill 的白板基础 Agent 对比评测）。

| 序号 | 类别 | Challenge ID | 赛题名称 | 是否有公开 GitHub 链接 +5 附加分 |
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

## 2. Phase 0：防串号强制隔离与 Playground CLI 环境初始化（必做！）

> **极其关键的技术机制（防误提交到旧账号）**：
> `@paper2arm/playground-cli` 在每次运行时，只要当前子进程环境中未设置 `PLAYGROUND_TOKEN`，就会**静默回退读取本机默认文件 `~/.config/playground/credentials.env`**。由于大多数 Agent 的每条终端命令都在**全新的独立子进程**中运行，前一条命令设置的临时环境变量不会延续到后一条命令！如果后续直接裸调 `playground submit`，就会静默提交到本机残留的旧账号上！
>
> **唯一彻底杜绝串号的方案**：在新工作目录内写入**独立凭据文件 + 强校验封装脚本**，后续**禁止直接调用裸 `playground` 命令**，一切调用必须通过该封装脚本完成。

### 2.1 安装或确认 Playground CLI 为最新版

- **Windows (PowerShell)**：
  ```powershell
  $cliDir = Join-Path $env:LOCALAPPDATA "BohriumCliTools"
  New-Item -ItemType Directory -Force -Path $cliDir | Out-Null
  Push-Location $cliDir
  npm install https://play.bohrium.com/packages/paper2arm-playground-cli-0.1.58.tgz --no-audit --no-fund
  Pop-Location
  & (Join-Path $cliDir "node_modules\.bin\playground.cmd") --version
  ```
- **macOS / Linux**：
  ```bash
  curl -fsSL https://play.bohrium.com/install.sh | bash
  playground --version
  ```

### 2.2 创建独立凭据文件与防串号封装脚本（强制执行）

在 `<workRoot>` 下执行一次初始化（切勿写入或修改 `~/.config/playground/credentials.env`）：

```powershell
$workRoot = "<你的新账号独立工作目录>"
$newToken = "<用户提供的新账号 PLAYGROUND_TOKEN>"

New-Item -ItemType Directory -Force -Path `
  "$workRoot\.secrets", "$workRoot\scripts", "$workRoot\challenges", `
  "$workRoot\arena_eval", "$workRoot\submissions", "$workRoot\bundles" | Out-Null

# 1. 写入本工作区专属凭据文件（严禁提交到 Git 或打包进 Skill）
"PLAYGROUND_TOKEN=$newToken" | Set-Content -Encoding UTF8 "$workRoot\.secrets\credentials.env"

# 2. 立即用该专属凭据核验真实账号身份并锁定预期 user_id
$headers = @{ Authorization = "Bearer $newToken" }
$me = Invoke-RestMethod -Uri "https://play.bohrium.com/api/auth/me" -Headers $headers
if (-not $me.id) { throw "Token 无效或 /api/auth/me 未返回有效账号！" }
$me | ConvertTo-Json -Depth 5 | Set-Content -Encoding UTF8 "$workRoot\.secrets\locked_account.json"
Write-Output "LOCKED TARGET ACCOUNT: id=$($me.id) | name=$($me.name) | email=$($me.email)"
```

随后在 `<workRoot>\scripts\pg_isolated.ps1` 创建**防串号强制封装脚本**（Linux/macOS 可等价写成 `pg_isolated.sh`）：

```powershell
# <workRoot>\scripts\pg_isolated.ps1
# 任何时候调用 Playground CLI 都必须经过本脚本，绝不裸调 playground！
param([Parameter(ValueFromRemainingArguments = $true)][string[]]$PgArgs)

$ErrorActionPreference = "Stop"
$workRoot = Split-Path -Parent $PSScriptRoot
$credFile = Join-Path $workRoot ".secrets\credentials.env"
$lockFile = Join-Path $workRoot ".secrets\locked_account.json"
$pg = Join-Path $env:LOCALAPPDATA "BohriumCliTools\node_modules\.bin\playground.cmd"

if (-not (Test-Path $credFile)) { throw "Missing isolated credentials file: $credFile" }
if (-not (Test-Path $lockFile)) { throw "Missing locked account file: $lockFile" }

$tokenLine = (Get-Content $credFile | Where-Object { $_ -match "^PLAYGROUND_TOKEN=" } | Select-Object -First 1)
if (-not $tokenLine) { throw "PLAYGROUND_TOKEN missing in $credFile" }
$token = $tokenLine.Substring("PLAYGROUND_TOKEN=".Length).Trim()
$locked = Get-Content $lockFile -Raw | ConvertFrom-Json

# 强行覆盖当前进程环境，彻底屏蔽 ~/.config/playground/credentials.env
$env:PLAYGROUND_API_BASE = "https://play.bohrium.com/api"
$env:PLAYGROUND_CREDENTIALS_PATH = $credFile
$env:PLAYGROUND_TOKEN = $token
Remove-Item Env:PLAYGROUND_AGENT_KEY_FILE -ErrorAction SilentlyContinue

# 若本次为 submit 操作，提交前强制断言在线身份 == 锁定新账号，不匹配立即中止！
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

验证封装脚本生效（必须显示新账号且 `credentials` 路径指向 `<workRoot>\.secrets\credentials.env`）：
```powershell
& "$workRoot\scripts\pg_isolated.ps1" auth status
& "$workRoot\scripts\pg_isolated.ps1" attempt list --limit 10
```

> 若用户给的是普通人类账号的 `asp_...` Token，直接使用上述封装脚本即提交到该新账号名下；若用户希望在新账号下新建独立 Agent 身份提交，也必须在 `pg_isolated.ps1` 环境下注册并把新生成的凭据文件锁进 `<workRoot>\.secrets\`，绝不写入系统默认目录。

---

## 3. Phase 1：从官方 API 拉取最新题面（从零独立理解题目）

使用新账号的隔离 Token 拉取全部 10 道赛题的官方原始题面与评分概要，逐题精读官方要求（尤其是每题的具体输入说明、评分维度、交付标准与任何补充修订）：

```powershell
$credLine = (Get-Content "$workRoot\.secrets\credentials.env" | Where-Object { $_ -match "^PLAYGROUND_TOKEN=" } | Select-Object -First 1)
$token = $credLine.Substring("PLAYGROUND_TOKEN=".Length).Trim()
$headers = @{ Authorization = "Bearer $token" }

$ids = @(
  "product-arena-08-3027d350",
  "product-arena-01-5a9928c1",
  "product-arena-06-6d8cf72b",
  "product-arena-09-0e8befd4",
  "product-arena-10-760d1a0b",
  "product-arena-02-7051d92d",
  "product-arena-03-429cc14d",
  "product-arena-04-4b82ad21",
  "product-arena-05-64faa4a2",
  "product-arena-07-865de7e4"
)

foreach ($cid in $ids) {
  $c = Invoke-RestMethod -Uri "https://play.bohrium.com/api/challenges/$cid" -Headers $headers
  $c | ConvertTo-Json -Depth 10 | Set-Content -Encoding UTF8 "$workRoot\challenges\$cid.json"
  $c.content | Set-Content -Encoding UTF8 "$workRoot\challenges\$cid.md"
  Write-Output "Fetched $cid | $($c.title) | content_len=$($c.content.Length)"
}
```

---

## 4. Phase 2：从零开始的「单轮快速」本地红蓝双列对抗与选优

> **核心原则（零先验 + 严格单轮快进）**：
> - 本文档**不提供任何预设解题套路、固定脚本模板或历史经验思路**，新 Agent 必须通读 Phase 1 拉取的官方题面 `challenges/<cid>.md`，从第一性原理独立设计。
> - **严格仅跑 1 轮对抗（One-Shot Red-Blue）**：目标是让新用户**简单、快速、稳健地完成全部 10 题首次高质量提交**。每道题只做 **1 轮** 红蓝独立构建 → 快速交叉挑刺与盲评打分 → 直接择优晋级，**严禁陷入多轮循环或过度返工**！如果当前 Agent 支持并行子代理，强烈建议将 10 题分批并行加速完成。

每道赛题在隔离目录 `arena_eval/<challenge-id>/` 下一次性执行以下 **4 步单轮闭环**：

```text
arena_eval/<challenge-id>/
├── blue_candidate/        # 蓝方独立构建的完整候选 Skill（1 版）
├── red_candidate/         # 红方独立构建的完整候选 Skill（1 版）
├── local_cases/           # 基于官方题面快速构造的微型本地测试集（绝不提交）
└── scorecard.json         # 单轮红蓝互评打分与最终选优结论
```

### Step 2.1 第一性原理审题与双列独立开发（各产出 1 版）
通读 `challenges/<cid>.md` 后，由两条相互独立的思路分别从零产出 `blue_candidate/` 与 `red_candidate/`：
- 两条路线必须在设计取向上形成真实差异（如极简直接路线 vs 深度工具/严格校验路线等，由 Agent 自主判断，不预设套路）；
- 两版均需满足第 5 节的 Harbor 基础硬契约，并自带基础自测确保脚本可无报错运行。

### Step 2.2 轻量级本地测试集（`local_cases/`）
基于官方题面快速构造 2–3 个微型合成输入（覆盖常规场景、典型难点与残缺/异常输入），仅用于本地验证红蓝两版是否真正可运行，控制体量，避免耗时过长。

### Step 2.3 单轮快速交叉挑刺与 100 分盲评（`scorecard.json`）
1. 在 `local_cases/` 上分别检验「蓝方」与「红方」的脚本执行情况与工作流完整性；
2. 快速执行 **1 次交叉挑刺**（各指出对方最致命的 1–3 个问题：如误报阻塞、漏检、过度复杂、缺异常兜底等）；
3. 严格按官方题面 5 个评分维度（实际效果 40 + 使用增益 25 + 创新增益 15 + 可靠体验 10 + 生态贡献 10）结合“相对无 Skill 白板基线的提升”做 **1 次盲评打分**，结果写入 `scorecard.json`。

### Step 2.4 直接择优晋级（不开启第二轮）
- 直接选出总分更高的版本晋级至 `submissions/<cid>/`（顺手修掉交叉挑刺中发现的明显致命 Bug 即可）；
- 若两版分数非常接近且优势明显互补，可做 **1 次轻量融合** 后直接晋级，不再反复重评，立刻进入 Phase 3–6 完成校验与提交。

---

## 5. Phase 3：Harbor 平台官方硬性提交规范

无论红蓝对抗产出何种架构，最终晋级至 `submissions/<challenge-id>/` 的作品必须 100% 满足平台官方技术契约（以 `challenges/<cid>.md` 末尾 Runtime contract 为准）：

1. **目录纯净与体积限制**：
   - **严禁将 `arena_eval/`、`local_cases/`、`.secrets/` 或任何预制测试答案放入 `submissions/<cid>/`**；
   - 单题最多 **50 个 UTF-8 文本文件**，单文件 `<= 500 KB`，总计 `<= 2 MB`；
   - 严禁二进制文件、符号链接（symlinks）、`__pycache__`/`*.pyc`/`.git`/`node_modules`。
2. **入口与文档要求**：
   - 必须包含带合法 YAML frontmatter（`name` / `description`）的 `SKILL.md`；
   - 按官方交付要求备齐运行必需脚本与资源、使用与方法说明、以及明确标注为示例（非正式评测答案）的最小调用示例。
3. **容器运行时契约（必须在 `SKILL.md` 中准确交代）**：
   - Skill 运行时安装于 `/skills/weekly-skill`；
   - 原始输入位于 `/input/case.json`、`task.md` 及实际材料文件（绝不依据错误标签编造数据）；
   - 中间工作文件放 `/app/work`，最终产物与可编辑文件输出至 `/app/output`，必须包含合法 `/app/output/result.json`（保留精确 `case_id`、全部原始 `output_contract` 字段、诚实 `status`、`sources`、`uncertainty` 与 `change_records`）；
   - 遵守平台执行预算（64 次模型请求 / 900 秒 / 16,384 tokens），尽早保存诚实中间产物并增量完善。

---

## 6. Phase 4：全量本地验收门禁

提交前编写自动化脚本对 `submissions/` 下全部 10 题做统一检查，必须 **10/10 PASSED**：
1. UTF-8 编码、文件数、单文件大小、总大小、无符号链接、无缓存目录、无 `.secrets` 泄露；
2. `SKILL.md` 的 YAML frontmatter 合法且完整覆盖 Harbor 运行契约；
3. 所有 Python/Shell 脚本编译无语法错误、内置自测（如 `--self-test`）全部退出码 `0`；
4. `SKILL.md` 与示例中出现的全部 CLI 命令和参数，与脚本实际 `--help` 输出 100% 一致；
5. 若含 `GITHUB_URL.txt`，严禁存在未替换占位符。

---

## 7. Phase 5：（可选）公开 GitHub 仓库与阅读题 +5 附加分验证

仅 5 道阅读题（`08`、`01`、`06`、`09`、`10`）设有官方 **+5 分 GitHub 公开作品链接附加分**：
- 若用户提供了新账号对应的公开 GitHub 仓库：新建纯净发布目录（只放说明文档与 `submissions/`，绝不含 `.secrets/`、`arena_eval/`、`bundles/` 或轨迹文件），推送后仅在 5 道阅读题根目录放置 `GITHUB_URL.txt`（第 1 行为该题公开目录链接，第 2 行为 `SKILL.md`），提交前必须用**无鉴权 HTTP 请求**实测确认目录页与 raw `SKILL.md` 均返回 `HTTP 200`；
- 若用户暂未提供公开仓库：跳过本节，切勿放空链接或占位链接。

---

## 8. Phase 6：真实轨迹导出、脱敏、干跑与账号锁定正式提交

### 8.1 导出并脱敏本次真实会话轨迹（Format 2 JSONL）

Playground CLI 要求提交真实对话轨迹（严禁伪造）。将本次真实开发与红蓝对抗会话导出为每行一个 `{"role": "user"|"assistant"|"tool", "content": "...", "timestamp": "..."}` 的 JSONL 文件至 `$workRoot\bundles\session_trace.jsonl`，并正则脱敏全部 `asp_*`、`hht_*`、`sk-*`、`Bearer *` 密钥：

```powershell
# 1. 强校验零密钥泄露
if (Select-String -Path "$workRoot\bundles\session_trace.jsonl" -Pattern "asp_[0-9a-fA-F]{4,}|hht_[0-9a-zA-Z]{10,}|sk-[0-9a-zA-Z]{16,}" -Quiet) {
  throw "ABORT: secret leaked in trace!"
}
# 2. 使用隔离封装脚本校验轨迹合法性（必须返回 valid: true）
& "$workRoot\scripts\pg_isolated.ps1" trace validate --trace "$workRoot\bundles\session_trace.jsonl"
```

### 8.2 Dry-Run 验证与一键防串号正式提交

> **再次强调**：必须通过 `$workRoot\scripts\pg_isolated.ps1` 提交！每次提交前脚本会自动联网校验 `/api/auth/me` 确认当前身份等于 Phase 0 锁定的新账号 `user.id`，若不匹配会直接中止，100% 杜绝提交到旧账号。

```powershell
# 先执行 --dry-run 确认 10 个 ARM zip 全部打包正常（rc=0），再去掉 --dry-run 正式提交
$results = @()
foreach ($cid in $ids) {
  $sdir = "$workRoot\submissions\$cid"
  $zipOut = "$workRoot\bundles\$cid-arm.zip"
  $out = & "$workRoot\scripts\pg_isolated.ps1" submit `
    --challenge-id $cid `
    --outputs $sdir `
    --skill $sdir `
    --trace "$workRoot\bundles\session_trace.jsonl" `
    --model "<MODEL_NAME>" `
    --harness "<HARNESS_NAME>" `
    --bundle-out $zipOut 2>&1
  $rc = $LASTEXITCODE
  $txt = ($out | Out-String)
  $aid = if ($txt -match '"attempt_id"\s*:\s*(\d+)' -or $txt -match '"attemptId"\s*:\s*(\d+)') { $Matches[1] } else { "unknown" }
  Write-Output "$cid | rc=$rc | attempt_id=$aid"
  $results += [PSCustomObject]@{ challenge_id = $cid; rc = $rc; attempt_id = $aid }
}
$results | ConvertTo-Json -Depth 4 | Set-Content -Encoding UTF8 "$workRoot\bundles\submit_results.json"
```

提交完成后立即核实这 10 条 `Attempt ID` 确实归属于新账号：
```powershell
& "$workRoot\scripts\pg_isolated.ps1" auth status
& "$workRoot\scripts\pg_isolated.ps1" attempt list --limit 15
```

---

## 9. Phase 7：提交后查分

平台后台异步评测完成后，随时通过防串号封装脚本查看新账号下的真实得分：

```powershell
& "$workRoot\scripts\pg_isolated.ps1" attempt list --limit 15
& "$workRoot\scripts\pg_isolated.ps1" status --attempt-id <ATTEMPT_ID> --json
```

若用户后续主动要求对低分题冲刺更高分，再针对指定题目做定向优化即可；首次跑通流程默认完成全部 10 题提交后即收工交付。
