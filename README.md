<div align="center">

# 玻尔 × 北化联合赛（BUCT P1）新手上手指南

**零基础友好 · 防串号隔离 · 双路线全自动 Agent 通关方案合集**

[🚀 方案一：极速高质量版（推荐首选）](01-fast-track/) · [⚔️ 方案二：红蓝双列对抗版（深度打磨）](02-red-blue-adversarial/) · [赛事主页](https://play.bohrium.com/station/buct/p1)

![Beginner](https://img.shields.io/badge/定位-新手零门槛上手指南-2da44e)
![Tracks](https://img.shields.io/badge/包含路线-极速单版_%2B_红蓝对抗-0969da)
![Account](https://img.shields.io/badge/多账号-防串号强隔离锁-8250df)

</div>

---

## 一、本指南包含什么？

本仓库是面向「**玻尔科学空间 × 北京化工大学联合赛（BUCT P1）**」全部 10 道赛题的**新手全自动上手指南**。你不需要懂代码、不需要懂命令行，只要准备好自己在玻尔平台个人中心生成的 API Token（`asp_...`），从下面**两套独立方案中任选一份 `.md` 手册**直接发给你的 AI Coding Agent（Antigravity / Claude Code / Codex / Cursor 等），它就能从零独立思考、自动开发、自检脱敏并把全部 10 道题提交到你的账号上。

> **两个版本共享同一套底层保障**：
> - **零先验剧透**：不含任何历史版本的解题代码套路，要求 Agent 从官方原始题面出发独立思考；
> - **硬件级防串号锁**：内置独立凭据文件与 `pg_isolated.ps1` 封装脚本，每次提交前强制联网校验 `/api/auth/me`，绝不会因环境变量丢失而静默误交到本机原有旧账号；
> - **全流程免手工**：自动安装/校准 Playground CLI、拉题、校验 Harbor 规范、导出脱敏真实对话轨迹并完成正式提交。

---

## 二、两个子项目怎么选？（按你的时间、目标与额度对号入座）

请根据你当前的**时间紧迫度、Token 额度与参赛目标**，选择下面对应的 `.md` 文件交给新的 Agent：

| 对比维度 | 🚀 方案一：极速高质量版（**强烈推荐默认首选**） | ⚔️ 方案二：红蓝双列对抗版（深度探索 / 不赶时间可选） |
|---|---|---|
| **子项目目录** | [01-fast-track/](01-fast-track/) | [02-red-blue-adversarial/](02-red-blue-adversarial/) |
| **交给 Agent 的核心文件** | **[FAST_TRACK_AGENT_PLAYBOOK.md](01-fast-track/FAST_TRACK_AGENT_PLAYBOOK.md)** | **[AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](02-red-blue-adversarial/AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md)** |
| **核心运作模式** | 共享底座 → 首题探路跑通提交 → 每题单版精造 + 1 次「红军 4 问毒舌自审」→ 其余 9 题并行量产提交 | 每题独立构建「红方 + 蓝方」两套完整 Skill → 构造本地合成测试集 → 交叉挑刺 + 100 分盲评 → 择优晋级提交 |
| **预计总耗时（10 题）** | **约 15～25 分钟** | **约 1.5～2+ 小时（容易跑很久甚至触及会话上下文上限）** |
| **Token 消耗** | **低（1× 基准）** | **高（约为极速版的 3～5 倍，消耗非常可观）** |
| **核心优势** | 速度极快、一次跑通不易卡死、先交 1 题验通链路、兼顾高完成度与高稳健性 | 两套差异化方案同台竞争，适合深度挖掘边界问题与高质量打磨 |
| **主要缺陷** | 仅探索单条主路线，极限上限略依赖单次架构选型 | **耗时极长、Token 消耗极大**，自费 API 额度紧张或赶截止时间时极易跑不完 |
| **适合人群** | ✅ 完全不懂的新手<br>✅ 想尽快稳妥交完 10 题拿分<br>✅ 使用自有付费额度或临近截止时间 | ✅ 不赶时间、想看双方案博弈<br>✅ **建议在玻尔平台上使用官方免费赠送的额度完成**<br>✅ 已有初版成绩后挑单题深度冲榜 |

> **⚠️ 重要提醒（关于方案二红蓝对抗版）**：
> 红蓝双列对抗由于每道题都要完整开发两套候选方案并执行本地测试与盲评，存在**耗时长（2 小时以上很常见）与 Token 消耗大**的明显缺陷。**如果你不赶时间、又不想消耗自己昂贵的商业 API 额度，强烈建议先用方案一快速交完兜底，或者直接在玻尔平台上使用官方免费赠送的额度来跑方案二！**

---

## 三、30 秒极速启动步骤（小白照抄即可）

1. **获取你的 API Token**：登录 [玻尔科学空间赛事平台](https://play.bohrium.com)，在个人主页复制你的 API Token（以 `asp_` 开头）。
   <img width="1024" height="566" alt="image" src="https://github.com/user-attachments/assets/fd91198d-27f6-4906-b980-29fc39d0ec69" />

3. **选定 1 份 `.md` 手册**：
   - 想最快稳妥交完 10 题 → 下载 **[01-fast-track/FAST_TRACK_AGENT_PLAYBOOK.md](01-fast-track/FAST_TRACK_AGENT_PLAYBOOK.md)**；
   - 不赶时间、用玻尔平台免费赠送额度深度跑红蓝对抗 → 下载 **[02-red-blue-adversarial/AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](02-red-blue-adversarial/AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md)**。
4. **发给任意新的 AI Agent**：把选好的 `.md` 文件作为附件发给新 Agent，并复制该子项目 `README.md` 里的 3 行一键启动提示词（只填入你的 `asp_...` Token）发送即可。

---

## 四、仓库结构一览

```text
buct-p1-beginner-guide/
├── README.md                                                  # 本总览指南（选型对比与 30 秒上手）
├── 01-fast-track/                                             # 🚀 方案一：极速高质量版（推荐首选）
│   ├── README.md                                              # 极速版中文说明与一键启动词
│   └── FAST_TRACK_AGENT_PLAYBOOK.md                           # 给 Agent 读取执行的极速通关协议
└── 02-red-blue-adversarial/                                   # ⚔️ 方案二：红蓝双列对抗版（深度打磨）
    ├── README.md                                              # 红蓝版中文说明、耗时/Token 警示与一键启动词
    └── AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md                   # 给 Agent 读取执行的红蓝对抗协议
```

---

## 五、相关参考

- 全部 10 道赛题 V4 实战开源作品集：[zongson/bohrium-buct-p1-skills](https://github.com/zongson/bohrium-buct-p1-skills)
