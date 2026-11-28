---
name: deeper
description: 在执行或重写任务提示前，通过四步专业纵深分析（顶尖从业者隐含做法、最原始一手材料、具体方法与工具、独立客观验收标准）将任务做深而非做大，并输出重写后的高标准执行提示。适用于需要提升专业深度、消除表面化交付、重构提示词或高要求工程与设计任务。
metadata:
  version: "1.0.0"
---

# Deeper（任务纵深深化法）

用于把一个已有任务或提示从“常规完成”推进到“顶尖专业水准”——**聚焦纵深与 rigor（严谨度），严禁无谓扩张范围（scope creep）**。

## 核心原句

> I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I'm not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.

## 执行流程

在动手执行或派发子代理 / 外部模型前，先按以下 5 步完成纵深拆解，保持简洁、具体、可验证：

1. **顶尖专业人士的隐含动作**：指出该领域一流从业者在此处必然会做、但原需求尚未明确提出的关键动作（直指决定质量上限的隐性工艺或工程判断，避免堆砌新功能）。
2. **最原始的一手材料**：明确应直接从哪些未经转述的一手源头出发（如真实运行态、原始 DOM/CSS/二进制资产、系统原生规范、实测数据、Git 历史、真实日志），取代已被二手消化过的总结或臆测。
3. **具体方法与工具**：列出落地所需的精确技术手段、度量方式与工具链（如对比度计算、自动化测试、构建检查、实机视口渲染与截图比对、像素级测量），拒绝泛泛而谈。
4. **独立于你我的客观验收标准**：定义能够独立证明结果正确的外部判据（如构建与单测通过、WCAG 对比度数值达标、实机渲染零跳动与零截断、特定 DOM/样式断言、静态与视觉回归检查），确保结果靠事实自证。
5. **重写后的精确任务提示（Rewritten Prompt）**：将上述 1–4 点直接融合成一份边界清晰、指令具体、可直接执行的纵深版 Prompt，并按此执行或派发给执行模型。

## 使用约束

- **做深，不做大**：范围保持在原任务边界内；新增的每一项要求都必须服务于把现有交付做得更扎实、更专业、更经得起检验。
- **直接落到行动**：完成四步拆解与 Prompt 重写后，若用户要求直接推进任务，立即按重写后的 Prompt 组织执行与独立验收。
