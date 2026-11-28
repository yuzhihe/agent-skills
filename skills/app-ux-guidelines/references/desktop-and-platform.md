# 桌面与跨平台原生交互惯例（Desktop & Platform Conventions）

在开发或评审 Windows / macOS 桌面应用、Electron / Tauri 客户端或本地 Web 桌面工作台时加载本文档。核心目标：**消灭 CLI / 配置文件思维残留，让软件按用户的桌面直觉工作。**

---

## 1. 杜绝 CLI 与配置文件思维裸露

GUI 的职责是把底层配置和命令翻译成直接操作，而非把文本文件直接搬进输入框：

- **本地路径 / 文件夹 / 文件选择**：
  - **主交互**：提供明确按钮（如「添加目录」「选择文件」），调用操作系统原生现代对话框（Windows 使用 Vista+ `IFileOpenDialog`，避免古老的 `FolderBrowserDialog`；macOS 使用 `NSOpenPanel`；Tauri/Electron 使用原生 dialog API）。
  - **选中即生效**：选完后立即去重加入可视化列表（每条展示简洁名称、弱化完整路径、定位打开按钮与独立移除按钮）。
  - **辅助入口**：手输通配符或批量粘贴多行文本路径可保留，但必须折叠在「高级：直接编辑配置文件」或次级展开区内，绝不作为主流程首屏控件。
- **命令行开关转语义控件**：用清晰的开关、分段控件或分组复选框表达业务含义，CLI 标志名（如 `--system`）仅作辅助小标签，不强迫用户记忆参数。
- **禁止暴露内部实现术语**：用用户认知的词命名按钮与状态（例如「移入回收站」「保存更改」），不用「Submit」「Execute payload」「OK」。

---

## 2. 窗口焦点与系统联动（Windows / macOS 必查）

- **外部打开必须前台置顶**：
  - 点击「在资源管理器 / Finder 中显示」时，必须确保目标窗口弹出在最前面并高亮选中目标文件。
  - **Windows 关键坑点**：隐藏后台进程（如无黑框启动的 Node/Python/PowerShell 服务）直接 `spawn("explorer.exe")` 常因 `windowsHide: true` 或 Windows Foreground Lock 被压在浏览器窗口后方。必须关闭 `windowsHide`、采用 `SHOpenFolderAndSelectItems` 或枚举对应 Explorer `HWND` 并执行前景置顶序列（`AllowSetForegroundWindow` + `AttachThreadInput` + 瞬时置顶取消置顶 + `SetForegroundWindow`）。
  - 原生文件/目录选择弹窗从后台服务唤起时，同样须挂载置顶宿主句柄（`TopMost` owner），避免弹窗藏在主窗口后面造成“界面卡死”假象。
- **单实例与窗口复用**：桌面启动器再次双击时，优先复用并聚焦已有后端/窗口，不重复拉起冲突进程或静默报错。
- **进程与权限卫生**：
  - 日常功能默认以标准权限运行，仅在需要管理员权限的操作上明确标示并提供一键按需提权重启，提权交接时保持原端口并平滑切换。
  - 取消长任务或退出应用时清理整棵子进程树，不留僵尸后台进程。

---

## 3. 主题与外观偏好

- **默认跟随系统**：始终提供浅色与深色两套经过对比度验证的语义色板，首次启动默认 `system`（监听 `prefers-color-scheme` 实时同步系统深浅色变化）。
- **防首屏闪烁**：Web 壳桌面应用在 HTML `<head>` 同步预写主题属性，避免深色系统下启动闪白。
- **可选三态切换**：工具型桌面应用允许在低干扰位置（如侧边栏底部或设置页）提供三段式切换（**自动 / 浅色 / 深色**），兼顾跟随系统与独立环境光需求。

---

## 4. 直接操作、多选与效率惯例

- **列表批量操作**：任何面向文件、缓存、安装包、应用或清理项的列表，默认评估是否需要多选（行首复选框 + 表头全选/半选状态 + 选中后浮现批量操作条显示已选数与合计体积）。受保护项目（如系统盘符根目录 `C:\`）明确禁用勾选并给出提示原因。
- **渐进式披露（Progressive Disclosure）**：
  - 高频核心操作始终直接可见；低频配置、高级选项、完整原始日志放入折叠面板或可展开抽屉。
  - 单屏避免同时塞入多个相互竞争的折叠按钮或嵌套弹窗。
- **键盘与指针细节**：
  - 所有交互元素具备清晰 `:hover` 与 `:focus-visible` 态，支持回车提交与 `Esc` 关闭弹窗。
  - 路径与代码输入框关闭英文拼写检查（`spellCheck={false}`），避免出现干扰视觉的红色波浪线。

---

## 5. 反馈、进度与破坏性操作保护

- **长任务不黑盒**：超过 300ms 的扫描或执行任务立即显示明确进度状态与「取消」按钮；涉及多步骤执行时提供实时可读日志流（自动剥离终端 ANSI 颜色码并统一 UTF-8，避免中文乱码）。
- **克制使用弹窗**：轻提示（已保存、已加入白名单）用非阻断 Toast 或行内状态更新，绝不弹出需要点击“确定”的模态框打断操作。
- **破坏性动作两步走**：
  - 清理、删除、卸载等操作优先走**「先预览（Dry-run）→ 展示影响范围 → 二次确认」**；
  - 凡可逆操作默认走系统回收站（而非直接永久删除），若底层引擎可能永久删除，必须在确认框里用醒目语义色明示后果。

---

## 6. 跨平台术语速查（设计意图映射）

| 设计意图 | Windows / Fluent | macOS / HIG | Web / Electron / Tauri |
| :--- | :--- | :--- | :--- |
| 一级多模块导航 | NavigationView 侧边栏 | Sidebar + Split View | 固定紧凑侧栏（≤2 级）+ 主工作区 |
| 文件/目录选择 | `IFileOpenDialog` (`FOS_PICKFOLDERS`) | `NSOpenPanel` | 原生 Dialog Bridge / `dialog.showOpenDialog` |
| 在文件管理器定位 | `SHOpenFolderAndSelectItems` + 前景置顶 | `NSWorkspace.activateFileViewerSelecting` | 原生 Shell Bridge / `shell.showItemInFolder` |
| 语义色系统 | Fluent Theme Resources | System Semantic Colors | CSS Custom Properties（Light/Dark 双套） |
| 主题模式切换 | 跟随系统 / 浅色 / 深色 | 跟随系统（或设置内切换） | `prefers-color-scheme` + 三态 Segmented Control |
| 渐进式展开 | Expander | Disclosure Triangle | `<details>` / 折叠抽屉 |
