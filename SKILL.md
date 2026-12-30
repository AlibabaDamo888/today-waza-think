---
name: waza-think
description: "把粗糙想法变成可批准、可落地的方案：先研究再提案，过一遍简单性闸门，最后给实施交接；批准前不写代码。用户说「帮我推敲下这个想法」时用。"
metadata:
  version: "today.1"
  today:
    category: productivity
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# waza-think（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：做架构前想清楚
- **用**：判断该不该做这个功能
- **用**：写交接文档
- **不用**：修 bug
- **不用**：小改动

## 怎么做

1. 复述目标与约束，列出关键未知。
2. 调研后给 1 个推荐方案（可带 1 个备选），写清理由。
3. 过简单性闸门：能更小吗？能不做吗？
4. 用户批准后给实施交接（步骤、文件、验收）。

## 规则

- 批准前不出代码、不搭脚手架。
- 给明确观点，并说明什么证据会让我改主意。
- 方案里不藏未验证的假设。
