<div align="center">

# 玻尔 × 北化联合赛（BUCT P1）新 Agent 红蓝对抗全自动通关手册

**一份可直接交给任意 Coding Agent 的全流程自动化执行蓝图：本地红蓝双列对抗开发 · 交叉攻防 · 三案例盲评择优 · 一键合规提交**

[打开核心通关手册（AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md）](AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md) · [赛事主页](https://play.bohrium.com/station/buct/p1)

![Workflow](https://img.shields.io/badge/Workflow-Red--Blue_Adversarial-d73a49)
![Challenges](https://img.shields.io/badge/Coverage-10_Harbor_Skills-0969da)
![Mode](https://img.shields.io/badge/Automation-End--to--End-2da44e)

</div>

---

## 一、项目简介

本项目专门收录并介绍 **[AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md)** 这份独立通关文案。

当你希望用一个新的 Coding Agent（如 Antigravity、Claude Code、Codex、Cursor 等）搭配**新账号与新的平台 API Token** 从零重新完成「玻尔科学空间 × 北京化工大学联合赛（BUCT P1）」全部 10 道赛题（5 道科研阅读 + 5 道学术写作）时，只需要把这份 Markdown 文档和你的 API Token 交给新 Agent，它就能按内置的**本地红蓝双列对抗与内部盲评机制**全自动跑完分析、开发、自评择优、校验、脱敏轨迹导出与平台提交的全部流程。

> 提示：你只需阅读本 `README.md` 了解它的作用与用法即可；`AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md` 正文是为 Agent 设计的结构化执行指令，交给 Agent 读取执行即可，人类无需逐行细读。

---

## 二、这份文案的具体作用

### 1. 给新 Agent 提供开箱即用的“整季全自动流水线”
手册把整场赛事从 0 到 1 的所有工程环节全部标准化、可编程化，无需你每步手动下指令：
- **Phase 0（多账号隔离）**：自动安装/升级最新版 Playground CLI，通过独立 `PLAYGROUND_TOKEN` / `PLAYGROUND_CREDENTIALS_PATH` 隔离新旧账号，绝不覆盖本机原有凭据；
- **Phase 1（官方题面与榜单拉取）**：自动拉取全部 10 道赛题最新题面与 Top-3 榜单基线，防止遗漏官方修订要求；
- **Phase 2（本地红蓝双列对抗与盲评择优）**：在本地先打一轮高质量对抗赛，把弱版本和隐藏 Bug 提前消灭在提交之前；
- **Phase 3–4（Harbor 硬合规与全量自动化门禁）**：强制校验 50 文件 / 2 MB 限额、YAML frontmatter、脚本 `--help` 参数 100% 一致性、全量 `--self-test` 与递归 `verify_contract.py`；
- **Phase 5–7（可选阅读题 +5 公开链接验活、脱敏轨迹提交与二轮迭代）**：自动导出真实对话轨迹并正则脱敏全部密钥，完成 `playground trace validate`、dry-run 打包、一键正式提交以及后续查分迭代。

### 2. 本地红蓝双列对抗机制：先内部赛马，再择优提交
传统单路线开发容易陷入两种极端：要么过于简陋、相对白板基础 Agent 缺乏区分度；要么过度工程、脚本误报频发导致评测时耗光轮次。本手册让 Agent 对每道题在本地隔离目录 `arena_eval/<challenge-id>/` 中同时构建两套思路互补的候选 Skill：

| 对抗阵营 | 核心路线 | 重点拉升的评分维度 | 典型特征 |
|---|---|---|---|
| **蓝方（Blue Team）** | 稳健极简 · 直连契约流 | 可靠体验（10）、效率增益（5）、三案例下限保障 | ≤ 3 条核心命令、零私有中间 JSON 中转、直连 `/input/` 与 `/app/output/result.json`、两级严重度防误报阻塞 |
| **红方（Red Team）** | 深度算法 · 硬核审计流 | 实际效果（40）、质量增益（15）、创新增益（15）、生态贡献（10） | 白板 Agent 无法靠纯提示稳定实现的确定性 Python 算法、多张高信息密度结构化交付表、强反幻觉核查与失败模式文档 |

随后在本地自动执行三步筛选：
1. **3 类合成压力测试（`stress_cases/`）**：每题构造「标准复杂科研样例」「格式变异与边界陷阱」「残缺/冲突反幻觉压力」三类测试，模拟官方“三案例均分制”；
2. **红蓝交叉互攻（`cross_attack.md`）**：蓝方专门拆台红方的过度工程、假阳性误报与路径硬编码；红方专门拆台蓝方的漏检硬错与白板区分度不足；
3. **100 分五维盲评与冠军晋级（`scorecard.json`）**：对照无 Skill 白板基线按官方 100 分量表盲评打分。分差 ≥ 3 分者修复 P0 后晋级；势均力敌时自动融合为**冠军版（蓝方低摩擦骨架 + 红方核心算法与结构表）**，复测严格胜出后才晋级至 `submissions/` 提交（测试目录 `arena_eval/` 严格隔离，绝不打包上传）。

### 3. 防错、防泄露、可复盘
- **零密钥泄露守门**：内置 `asp_*`、`hht_*`、`sk-*`、`Bearer *` 正则脱敏与二次安全扫描，确保上传轨迹安全；
- **二轮卫冕者 vs 挑战者迭代**：平台出分后，把线上暴露的盲区补入本地压力测试集，以上一轮提交版作为蓝方卫冕者、新红方作为挑战者做单变量攻关，确保持续稳步提分不回退。

---

## 三、具体使用方式（3 步即可启动）

### 第 1 步：准备两样东西
1. 下载或直接引用本仓库的 **[AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md)**；
2. 准备好你**新账号**在玻尔平台个人页面生成的 API Token（`asp_...`），以及一个空的本地工作目录（例如 `D:\buct_p1_account2`）。

### 第 2 步：把文档 + 启动提示词交给新 Agent
打开任意新的 Coding Agent 对话，附上 `AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md`，并复制发送以下启动指令（仅需替换尖括号内容）：

```text
请严格按照附件《AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md》的完整流程，为我从零独立完成「玻尔 × 北化联合赛（BUCT P1）」全部 10 道赛题的本地红蓝双列对抗开发、对抗自评择优、全量校验与正式提交。

我的新账号配置如下：
- PLAYGROUND_API_BASE: https://play.bohrium.com/api
- PLAYGROUND_TOKEN: <替换为新账号的 asp_... Token>
- 新账号隔离工作目录: <例如 D:\buct_p1_account2>
- 可选公开 GitHub 仓库（用于 5 道阅读题 +5 附加分，如暂无可留空）: <https://github.com/<USER>/<REPO> 或 留空>
- 自报模型与框架名: --model "<模型名>" --harness "<框架名>"
```

### 第 3 步：坐等验收与查分迭代
- 新 Agent 会全自动完成环境配置、10 题红蓝对抗开发与打分择优、全量自测、轨迹脱敏校验与正式提交，并在最后返回全部 10 题的**红蓝对阵得分表**与 **`Attempt ID`**；
- 后台出分后，只需向 Agent 说“查分并按 Phase 7 启动第二轮红蓝冲榜”，即可针对低分题自动进入下一轮精准提分。

---

## 四、仓库文件说明

```text
buct-p1-red-blue-agent-playbook/
├── README.md                               # 本说明文档（中文使用方式与作用详解）
└── AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md    # 供新 Agent 直接读取执行的红蓝对抗全自动通关手册
```

---

## 五、相关项目

- 全部 10 道赛题 V4 实战成品仓库：[zongson/bohrium-buct-p1-skills](https://github.com/zongson/bohrium-buct-p1-skills)
