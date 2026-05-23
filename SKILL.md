---
name: report
description: Generate REPORT.md + REPORT.html for a research experiment directory. Triggered by /report or requests to write/generate an experiment report ("生成实验报告" / "出报告" / "写报告"). Enforces required sections, structured figure captions, and verification-status tags.
---

# /report

为实验目录生成 REPORT.md + REPORT.html。

## 步骤

1. 定位实验目录(参数指定 / 当前目录 / 问用户)
2. 读 `plan.md`(注意"实验前预测"段)、`results/`、`git rev-parse --short HEAD`
3. 按 `REPORT.template.md` 生成 REPORT.md
4. 按 `style-a-plus.template.html` 生成 REPORT.html
5. 输出: 两个文件路径 + 未知字段清单 + 未验证数值清单

## 规则

- 每个 section 都填,缺数据写"未知",不许省略
- 数值结论加标签: `[未验证]` / `[部分验证]` / `[完整验证]`
- 图片用相对路径,不用 base64
- 每个 figcaption 三段: **标题** + `<span class="fig-anatomy">图中元素</span>` + `<span class="fig-finding">关键发现</span>`,可选 `<span class="fig-warning">注意</span>`
- §3 每小节给 `[✓ / ✗ / 部分]` 判定
- §4.A 只填适用的分枝(达到 / 没达到 二选一)
- §4.B ≥ 2 条 insight
- §5 即使"无观察"也写出来

## REPORT.md 已存在时

问用户: 重新起草 / 只重渲染 HTML。默认后者。

## 模板文件 (同目录)

- `REPORT.template.md`
- `style-a-plus.template.html`
