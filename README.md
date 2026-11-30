<div align="center">

# 玻尔 × 北化联合赛（BUCT P1）小白一键全自动通关手册

**零基础友好 · 仅需填入 API Token · 单轮红蓝快速对抗选优 · 防串号精准提交**

[核心执行手册：AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md) · [赛事主页](https://play.bohrium.com/station/buct/p1)

![Beginner](https://img.shields.io/badge/门槛-零基础一键启动-2da44e)
![Workflow](https://img.shields.io/badge/模式-单轮红蓝快速对抗-d73a49)
![Account](https://img.shields.io/badge/多账号-防串号强隔离锁-0969da)

</div>

---

## 一、这个项目是干什么的？

如果你**完全不懂代码、不懂命令行、也没参加过类似 AI 比赛**，只想用自己的玻尔账号和任意一个 AI 编程助手（如 Antigravity、Claude Code、Codex、Cursor 等）**简单、快速、稳妥地完成「玻尔 × 北化联合赛（BUCT P1）」全部 10 道赛题并自动提交**，直接用本仓库的 **[AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md)** 即可。

> **人类用户只需看本页 README 就够了**，`AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md` 是直接发给 AI Agent 读取执行的自动化脚本说明书，你不需要逐字读懂它。

---

## 二、30 秒极速使用方式（只需 2 步）

### 第 1 步：拿到你自己的平台 API Token
登录 [玻尔科学空间赛事平台](https://play.bohrium.com)，进入个人主页复制你的 API Token（一串以 `asp_` 开头的字符）。

### 第 2 步：把文档 + 一句话发给新的 AI Agent
下载本仓库里的 **[AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md](AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md)** 作为附件发给新的 AI Agent，然后复制下面这段话、只替换 `<你的 asp_... Token>` 即可：

```text
请严格按照附件《AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md》执行，使用我提供的这个新账号 API，从零开始独立思考，完成「玻尔 × 北化联合赛（BUCT P1）」全部 10 道赛题的开发、单轮红蓝对抗选优并尽快正式提交。

- PLAYGROUND_TOKEN: <在这里粘贴你的 asp_... API Token>
```

发送后无需任何手动敲命令，Agent 会自动建目录、配环境、做题、选优、脱敏轨迹并把全部 10 题正式提交到你的账号上，完成后直接把 10 道题的提交编号（`Attempt ID`）和查分方法发给你。

---

## 三、这份手册到底帮你做了什么？（四大核心作用）

1. **零基础全自动，不用懂任何命令行**
   新用户不需要知道什么是 Harbor、ARM 打包、轨迹脱敏或 Playground CLI。手册已经把所有安装、拉题、验收、脱敏、打包和提交动作写成标准协议，交给 Agent 即可一条龙自动跑完。
2. **零先验剧透，让你的 Agent 从零独立思考**
   手册不塞入任何历史版本的代码套路或解题思路，只给出官方赛题清单与平台硬性规则，保证你的 Agent 完全从官方原始题面出发独立思考原创解法。
3. **单轮红蓝快速对抗，兼顾质量与提交速度**
   为避免盲目提交低质量初稿，同时防止多轮拉锯耗时过久，手册要求每道题在本地**只跑 1 轮红蓝对抗**：由两条独立思路各自产出 1 版候选 → 本地快速交叉挑刺并按官方 100 分量表盲评打分 → 直接选出更优版本晋级并立刻提交，又快又稳。
4. **硬件级防串号锁，绝不会误交到别人或旧账号上**
   普通临时环境变量在 Agent 切换命令行时会失效，导致 Playground CLI 静默回退到本机旧账号凭据。本手册强制 Agent 创建工作区独立凭据与防串号封装脚本（`pg_isolated.ps1`），**每次提交前都会自动联网校验 `/api/auth/me` 确认身份等于你刚填入的新 Token 账号**，不匹配立即中止，100% 杜绝串号。

---

## 四、仓库文件一览

```text
buct-p1-red-blue-agent-playbook/
├── README.md                               # 本中文使用说明（给人看的 30 秒上手指南）
└── AGENT_RED_BLUE_BOOTSTRAP_PLAYBOOK.md    # 给新 Agent 直接读取执行的自动化通关协议
```
