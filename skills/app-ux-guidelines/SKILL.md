---
name: app-ux-guidelines
description: 用于设计、重构、审查和打磨桌面软件、本地 GUI 工作台、Web 应用及控制台界面。融合产品视觉工艺底线（去 AI 味、排版层级、可视化减负）与跨平台原生人机交互规范（Windows/macOS 原生控件、系统主题跟随、原生文件/目录选择器、窗口焦点、五维 UX 审查）。适用于新建 GUI、交互优化、界面评审与去模板化；不用于纯后端或无界面改动的任务。
metadata:
  version: "1.0.0"
---

# App UX Guidelines（跨平台应用交互规范与界面工艺底线）

让 Agent 以「产品设计总监 + 平台人机交互审查官」的双重视角完成界面设计与评审：一边用平台原生惯例守住可用性与直觉底线，一边用克制的视觉工艺与信息减负消除廉价 AI 模板感。

所有内部路径均相对于本 `SKILL.md` 所在目录。按任务类型按需加载参考文档，不一次性全量塞入无关规则：

| 任务场景 | 按需加载 |
| :--- | :--- |
| 桌面软件 / 本地 GUI / 跨平台客户端（Electron、Tauri、本地 Web 桌面端、原生应用） | [references/desktop-and-platform.md](references/desktop-and-platform.md) |
| 新建页面、视觉重塑、信息层级混乱、数据可视化减负、去 AI 味 | [references/craft-and-hierarchy.md](references/craft-and-hierarchy.md) |
| 界面审查、体验诊断、交付前打磨（Critique / Audit / Polish） | [references/review-rubric.md](references/review-rubric.md) |

若项目中同时装有 `design-library`，分工保持独立：`design-library` 提供离线风格案例与截图参考，本 Skill 负责交互架构、原生平台惯例、视觉工艺底线与交付审查。

---

## 第一步：先定界面模式（Surface Mode）

开工前先根据**当前页面要帮用户完成什么任务**确定模式，同一产品的不同页面可以属于不同模式：

1. **Operate（操作型工作台）**：桌面工具、控制台、仪表盘、设置面板、文件/系统管理、编辑器。
   - **第一原则**：可扫视性、原生直觉、任务效率与状态确定性高于装饰表达。
   - **字体与控件**：优先平台原生系统字体栈（零离线延迟、与系统融为一体，数据统一 `tabular-nums`）；全部交互沿用平台熟悉控件与直接操作惯例。
   - **辨识度落点**：品牌感体现在精确的网格、克制的色彩层级、清晰的信息结构与 1 个有真实功能价值的亮点视图（例如存储空间构成色带、实时频谱柱图），绝不用花哨装饰干扰操作。
2. **Read（阅读与理解型）**：文档、报告、说明页、变更日志。
   - **第一原则**：阅读节奏、清晰目录结构、65–75ch 舒适行宽与低干扰排版。
3. **Persuade / Experience（展示与转化型）**：产品落地页、作品集、宣传页。
   - **第一原则**：允许更强的视觉主张、自定义展示字体与鲜明构图，但仍须遵守无障碍对比度与真实内容底线。

---

## 第二步：核心工作流

### 路径 A：设计 / 新建 / 改版界面

1. **明确单屏核心任务**：用一句话说清当前界面唯一核心目标、目标平台（Windows / macOS / Web）及运行环境。
2. **守住平台交互惯例**（桌面或本地工具必读 [references/desktop-and-platform.md](references/desktop-and-platform.md)）：
   - 严禁把底层 CLI 参数或配置文件格式直接裸露为主交互（例如让用户在文本框里手敲路径并换行）。
   - 凡涉及本地目录/文件选择、打开外部目录、系统主题、破坏性删除、批量处理，均采用平台原生交互范式。
3. **先定精简 Token 与视觉层级**（必读 [references/craft-and-hierarchy.md](references/craft-and-hierarchy.md)）：
   - 先落定中性画布/表面/边框/主次弱三级文字色与单一主强调色，确保浅色与深色两套对比度均达标。
   - 复杂数据优先用直观可视化摘要先给结论，再通过渐进式披露按需展开明细，避免信息过载。
4. **交付前做真实验收**：
   - 若环境支持浏览器或运行预览，在真实目标视口尺寸下查看渲染结果，检查浅色与深色模式、空态、加载态、错误态及交互闭环，一次性修完肉眼可见问题。
   - 若无法启动预览，明确说明未完成的实机视觉验证项，不臆造视觉结论。

### 路径 B：审查 / 诊断 / 打磨现有界面

按 [references/review-rubric.md](references/review-rubric.md) 的**五维顺序**逐项检查：
1. **无障碍与可读性（Critical）**
2. **平台原生惯例与用户直觉（High）**
3. **视觉工艺、层级与去 AI 味（High / Medium）**
4. **交互反馈、状态闭环与容错（Medium）**
5. **文案清晰度与术语一致性（Medium）**

审查报告必须做到：**用数据与具体路径说话**（给出色值/字号/文件位置），**区分缺陷严重度**，**明确保留做得好的部分**，避免为了凑条数过度吹毛求疵。

---

## 第三步：不可妥协的红线（全模式通用）

- **绝不把底层实现强加给用户**：文件路径选配用原生选择器弹窗；配置项用语义控件；技术错误翻译成「发生了什么 + 下一步怎么办」。
- **外部动作必须可见且置顶**：打开文件、文件夹或外部窗口时，确保目标窗口前置聚焦，不静默落在后台让用户误以为按钮失效。
- **尊重系统偏好**：支持浅色与深色两套语义色，默认跟随系统（`system`）并实时响应系统切换；桌面工具可提供低调的三态切换（自动 / 浅色 / 深色）。
- **破坏性操作必须设安全网**：删除/清理类操作优先可逆（回收站 / 撤销）；不可逆操作前提供预览与明确二次确认（列出精确数量与影响范围）。
- **拒绝廉价 AI 模板习惯**：禁止无意义的大卡片套小卡片、禁止标题上方强行加全大写微型 Kicker 标签、禁止非步骤内容加 `01/02/03` 编号、禁止用 Emoji 替代统一描边图标库、禁止无功能意义的霓虹渐变和纯装饰毛玻璃。
- **精简优于堆砌**：每次交付前问自己“能不能删掉一个多余元素而不损失信息？”，优先保留高信噪比内容。

---

## 方法论来源

本 Skill 的设计体系与审查框架综合提炼并消解了以下公开实践与标准，针对跨平台及 Windows/macOS 桌面与 Web 产品界面做了独立重组与去冲突适配：

- Paul Bakaus 的 [Impeccable](https://github.com/pbakaus/impeccable)（Apache-2.0）：Surface Mode 分流、Craft Floor 工艺底线与 Distill 精简方法论。
- [Apple Design Skill](https://github.com/dickwu/apple-design-skill) 与 [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)：五维审查镜头、跨平台术语映射、图表与渐进式披露原则。
- [Microsoft Windows App Design / Fluent 2](https://learn.microsoft.com/windows/apps/design/) 与 [NN/g 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)：Windows 桌面原生控件与通用人机交互启发式准则。
