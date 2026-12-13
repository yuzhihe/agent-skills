# Agent Skills

A collection of reusable Agent Skills for Codex, Antigravity, Claude Code, Cursor, and other agents that support the Agent Skills format.

这是一个 Agent Skills 集合，面向 Codex、Antigravity、Claude Code、Cursor 以及其他支持 Agent Skills 格式的 Agent。

## Available skills

| Skill | Purpose |
| --- | --- |
| `clarify` | 厘清模糊表达，纠正术语与概念偏差，在必要时对齐含义。 |
| `vocab-story-generator` | 灵活解析不同软件导出的英文单词、短语和短句，排除历史已用条目后续写格式统一的情境助记文章。 |
| `cantonese-vocab-story-generator` | 把粤语词语、短语和短句转化为现代香港口语故事，并支持历史去重、增量续写与完整覆盖核验。 |
| `design-library` | 从内置网站案例、截图和实测样式中选择设计参考，支持离线使用、按任务检索和按需扩库。 |
| `app-ux-guidelines` | 跨平台应用交互规范与界面工艺底线：融合 Windows/macOS 原生交互惯例、去 AI 味视觉底线、数据可视化减负与五维 UX 审查。 |
| `deeper` | 在执行或重写任务提示前，通过四步专业纵深分析（顶尖从业者隐含做法、最原始一手材料、具体方法与工具、独立客观验收标准）将任务做深并输出高标准执行提示。 |
| `render-to-ui` | 视觉锚定式迭代界面设计法：通过多方向概念生图、图生图材质与比例双升维、多模态看图编码、7 项实机交互工艺深审与生产对接，落地高辨识度前端与桌面界面。 |
| `handofff` | 将项目整理或刷新为极简的跨 Agent 通用交接结构（`AGENTS.md`、`项目进度.md`、`tools/`），方便在 Codex、OpenCode、Antigravity 等工具间无缝接续。 |

## Repository structure

```text
agent-skills/
├── README.md
└── skills/
    ├── clarify/
    │   └── SKILL.md
    ├── vocab-story-generator/
    │   └── SKILL.md
    ├── cantonese-vocab-story-generator/
    │   └── SKILL.md
    ├── design-library/
    │   ├── SKILL.md
    │   ├── library/
    │   ├── references/
    │   └── scripts/
    ├── app-ux-guidelines/
    │   ├── SKILL.md
    │   └── references/
    ├── deeper/
    │   └── SKILL.md
    ├── handofff/
    │   └── SKILL.md
    └── render-to-ui/
        ├── SKILL.md
        └── references/
```

## Install

Replace `<github-user>` with the GitHub account that owns the repository.

List the available skills:

```powershell
npx skills add <github-user>/agent-skills --list
```

Install one skill interactively:

```powershell
npx skills add <github-user>/agent-skills --skill clarify
```

Install `clarify` globally for Codex and Antigravity:

```powershell
npx skills add <github-user>/agent-skills --skill clarify -g -a codex -a antigravity
```

If PowerShell blocks `npx.ps1`, run the same command with `npx.cmd` instead of `npx`.

## Compatibility

Each skill uses the portable `SKILL.md` format with YAML frontmatter. Basic instructions are designed to work across compatible agents, while installation paths and agent-specific features may vary by host and version.
