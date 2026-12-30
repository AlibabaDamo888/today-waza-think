# today-waza-think

```yaml
skill: waza-think
repo: https://github.com/AlibabaDamo888/today-waza-think
for: Today (todayai.cn) local skill
category: productivity
what: "把粗糙想法变成可批准、可落地的方案：先研究再提案，过一遍简单性闸门，最后给实施交接；批准前不写代码。"
use_when:
  - "做架构前想清楚"
  - "判断该不该做这个功能"
  - "写交接文档"
not_for:
  - "修 bug"
  - "小改动"
triggers:
  - "帮我推敲下这个想法"
  - "要不要做这个"
  - "先出方案别写代码"
  - "做个设计文档"
skill_path: ~/.today/skills/user/waza-think/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-waza-think.git ~/.today/skills/user/waza-think
commands:
  - "读 references/upstream-skill.md 的完整流程（tw93/Waza）"
input: "一个想法或需求"
output: "推荐方案 + 取舍 + 实施交接"
runtime: "纯提示词"
upstream: https://github.com/tw93/Waza
upstream_stars: "7777"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tw93/Waza](https://github.com/tw93/Waza)（2026-12-28：7777 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-waza-think.git ~/.today/skills/user/waza-think
```

「先 think 一下这个方案，别写代码」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/durable-context.md
references/mode-evaluation.md
references/mode-triage.md
references/upstream-skill.md
```

## 致谢

- 上游：[tw93/Waza](https://github.com/tw93/Waza)

## 许可证

MIT，见 `LICENSE`。
