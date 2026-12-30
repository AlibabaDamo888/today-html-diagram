# today-html-diagram

```yaml
skill: html-diagram
repo: https://github.com/AlibabaDamo888/today-html-diagram
for: Today (todayai.cn) local skill
category: visual
what: "用自包含 HTML 画图：选对模型（流程/拓扑/状态/层级/时间线/数量）与渲染方式（内联 SVG、HTML/CSS 布局、canvas），让关系一眼看懂。"
use_when:
  - "画流程、架构、状态机、时间线"
  - "要能悬停看细节的图"
  - "对比几种方案的关系图"
not_for:
  - "数据统计图表的严谨分析"
  - "纯装饰插图"
triggers:
  - "画个流程图"
  - "画张架构图"
  - "状态机图"
  - "做个交互图"
skill_path: ~/.today/skills/user/html-diagram/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-html-diagram.git ~/.today/skills/user/html-diagram
commands:
  - "读 references/upstream-skill.md 的完整流程（plannotator/effective-html）"
input: "要画的关系或过程"
output: "单文件 HTML/SVG 图"
runtime: "提示词 + 写文件"
upstream: https://github.com/plannotator/effective-html
upstream_stars: "4511"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [plannotator/effective-html](https://github.com/plannotator/effective-html)（2026-12-28：4511 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-html-diagram.git ~/.today/skills/user/html-diagram
```

「把我们这套流程画成一张能点的图」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
references/upstream-skill.md
```

## 致谢

- 上游：[plannotator/effective-html](https://github.com/plannotator/effective-html)

## 许可证

MIT，见 `LICENSE`。
