# /report — 科研实验报告生成 Skill

为 Claude Code 提供 `/report` 命令,一键为实验目录生成结构化的 `REPORT.md` + `REPORT.html`(Tufte-modern 风格)。

## 设计目标

- **强制结构**:实验参数、三段式验证(成功 / 好 / 验证猜想)、独立反思、容易被忽略的角落——5 节都填,缺数据写"未知"
- **图表纪律**:每张图必须有 *标题 + 图中元素 + 关键发现*(+ 可选 *注意*)的三段式 figcaption,杜绝"看不懂图"
- **验证诚实**:数值结论挂 `[未验证 / 部分验证 / 完整验证]` 标签
- **美学**:Tufte-modern 衬线 + 墨绿主调 + 赭石强调,含 stat strip / finding callout / mark 高亮 / winner row / pull quote 等组件

## 安装

```bash
git clone https://github.com/<you>/report-skill ~/.claude/skills/report
```

或 Windows:

```powershell
git clone https://github.com/<you>/report-skill $env:USERPROFILE\.claude\skills\report
```

Claude Code 启动时会自动发现 `~/.claude/skills/report/SKILL.md`。

## 使用

在实验目录下(含 `plan.md` + `results/`):

```
/report
```

或指定路径:

```
/report experiments/2026-05-17-some-experiment/
```

输出:
- `REPORT.md` — Markdown 源
- `REPORT.html` — 渲染后样式

## 文件

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 触发器 + 工作流 + 规则 |
| `REPORT.template.md` | Markdown 结构模板(5 节强制) |
| `style-a-plus.template.html` | HTML 样式 + 组件库 |

## 配套全局规则

建议在 `~/.claude/CLAUDE.md` 加一条"验证纪律":

```markdown
## 验证纪律

- 没有量化对比 + 反例确认前,不要说"工作正常 / 已验证 / 修复完成"
- 调参没达标时,显式上报 gap(目标 vs 实测),不要静默继续调
- 不要把"趋势对但没到目标"包装成成功
```

与本 skill 里的 `[未验证 / 部分验证 / 完整验证]` 标签一致。
