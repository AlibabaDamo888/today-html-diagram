---
name: html-diagram
description: "用自包含 HTML 画图：选对模型（流程/拓扑/状态/层级/时间线/数量）与渲染方式（内联 SVG、HTML/CSS 布局、canvas），让关系一眼看懂。用户说「画个流程图」时用。"
metadata:
  version: "today.1"
  today:
    category: visual
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# html-diagram（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：画流程、架构、状态机、时间线
- **用**：要能悬停看细节的图
- **用**：对比几种方案的关系图
- **不用**：数据统计图表的严谨分析
- **不用**：纯装饰插图

## 怎么做

1. 先定模型：要表达关系、顺序、拓扑、状态、层级还是数量。
2. 定渲染方式：简单关系用内联 SVG；卡片式关系用 CSS 布局；动态/大量元素才用 canvas。
3. 画：标签直接标在元素旁，颜色要有含义，少用图例。
4. 加必要的悬停/点击细节；核对窄屏与导出截图。

## 规则

- 图要自证：不看说明也能读。
- 颜色不超过需要，且不只靠颜色区分。
- 内联 SVG，禁用外链库。
