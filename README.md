# today-founder-offer

```yaml
skill: founder-offer
repo: https://github.com/AlibabaDamo888/today-founder-offer
for: Today (todayai.cn) local skill
category: work
what: "把产品做成「无法拒绝的报价」：列出买家达成目标路上的每个障碍→每个障碍给一个方案→只留「便宜交付、买家看重」的→加上诚实的赠品、能兑现的保证、真实的紧迫感和一个说得出嘴的名字；用价值公式打分。"
use_when:
  - "「我的产品报价怎么设计」「怎么让客户觉得值」"
  - "做套餐、加保证、起名字"
not_for:
  - "定价数字（用 founder-pricing）"
  - "广告投放执行"
triggers:
  - "报价怎么设计"
  - "怎么让客户觉得值"
  - "套餐怎么搭"
  - "起个报价名字"
skill_path: ~/.today/skills/user/founder-offer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-founder-offer.git ~/.today/skills/user/founder-offer
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/founder-skill）"
input: "产品/服务描述 + 目标客户"
output: "完整报价结构 + 价值打分 + 名字"
runtime: "纯提示词"
upstream: https://github.com/Jakeschincariol/founder-skill
upstream_stars: "7,247"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)（2026-12-28：7,247 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-founder-offer.git ~/.today/skills/user/founder-offer
```

说「帮我设计一份报价：线上写作训练营，699 元目标」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)

## 许可证

MIT，见 `LICENSE`。
