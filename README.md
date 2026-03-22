# Life Gacha

> Add a little surprise to each day — make every day count.

## What is this

An Agent Skill for AI agents like openclaw.

The idea: every morning, draw a random activity from your card pool. In the evening, reflect on whether you did it. On Sunday, get a weekly summary. The "gacha" ritual adds a little anticipation to each day.

## Features

- **Daily draw** — 1 card on weekdays, 2 on weekends; supports extra draws and rerolls
- **Evening check-in** — agent gently asks how your day went at 11pm and records your answer
- **Weekly review** — Sunday summary of what you did this week, written with encouragement
- **Custom card pool** — tell the agent anytime to update cards, weights, or draw counts

## How to use

Search for and install **life-gacha** on [ClaWHub](https://clawhub.ai), then type in your agent:

```
/life-gacha
```

The agent will introduce the skill, walk you through the card pool, and set up the three scheduled tasks automatically.

## Data

All records are saved locally in `data/` as plain Markdown — readable and editable anytime.

```
data/
└── 2026-03/
    └── week-12.md
```

Weekly file format:

```markdown
## 2026-03-22 Sat

**Today's draw**

- Have a meal with a friend

**Daily note**

Talked for a long time, felt great

---

# Weekly review (week 12)
...
```

## Design principles

- Minimal implementation, keep it simple
- Everything configurable in `config.yaml`
- Your data stays local, in plain Markdown

---

# 人生扭蛋机

> 给每天加一点惊喜，让每天不要白活。

## 这是什么

这是一个 Agent Skill，供 openclaw 等 AI Agent 使用。

核心思路：每天早上从卡池里随机抽一件小事，晚上回顾有没有做到，周日生成本周小结。用"抽卡"这个仪式感，让自己对每天多一点期待。

## 功能

- **每日抽卡** — 工作日抽 1 张，休息日抽 2 张，支持再抽和重抽
- **每日回访** — 晚上 11 点，agent 温柔问你今天过得怎样，记录下来
- **周回顾** — 周日生成本周小结，用鼓励的语气回顾这周的收获
- **自定义卡池** — 随时告诉 agent 帮你改卡池内容、权重、抽卡数量

## 使用方式

在 [ClaWHub](https://clawhub.ai) 中搜索并安装 **life-gacha**，然后在你的 agent 中输入：

```
/life-gacha
```

Agent 会介绍这个 Skill 的用途，引导你查看和修改卡池，并自动设置好三个定时任务。

## 数据结构

所有记录保存在本地 `data/` 目录，纯文本 Markdown，随时可以直接读写。

```
data/
└── 2026-03/
    └── week-12.md
```

每个周文件的格式：

```markdown
## 2026-03-22 周六

**今日扭蛋**

- 和朋友约一顿饭

**今日小记**

聊了很久，很开心

---

# 本周回顾（第 12 周）
...
```

## 设计原则

- 最小实现，保持简单，不过度设计
- 卡池、规则、时间全部在 `config.yaml` 里，随时可改
- 记录是你自己的，存在本地，格式是普通 Markdown
