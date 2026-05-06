---
name: md-to-docx
description: "Create Word documents (.docx) with native OMML math equations from Markdown with LaTeX-formatted formulas. Use when the user wants to generate a .docx document that contains mathematical formulas, equations, or scientific notation — or when docx-js produces broken formulas. Triggers on requests like: generate a docx with formulas, create a Word document with equations, write a report with math to docx, 生成带公式的Word文档, 写一个含公式的docx."
---

# Markdown + LaTeX Math → Word 文档生成

## 概述

通过 Pandoc 将包含 LaTeX 数学公式的 Markdown 文件转换为 Word 文档。Pandoc 生成的 OMML (Office Math Markup Language) 公式是 Word 原生格式，可直接在 Word 中编辑，质量远优于 docx-js 的 Math 组件。

## 触发条件

当用户要求生成包含以下内容的 .docx 文件时，使用本 skill：
- 数学公式 / 方程（分数、积分、求和、上下标、矩阵等）
- 科学计算文档
- 学术论文中的公式推导
- 任何需要 $\LaTeX$ 风格公式的 Word 文档

## 工作流程

### 第一步：编写 Markdown 文件

根据用户需求编写 Markdown 内容，使用 `$...$` (行内公式) 和 `$$...$$` (块级公式) 嵌入 LaTeX 数学表达式。

**Markdown 文件模板：**

```markdown
---
title: "文档标题"
author: "作者"
lang: zh-CN
---

# 章节标题

正文内容，行内公式 $E = mc^2$ 直接嵌入。

块级公式：

$$u(t) = K_p e(t) + K_i \int_{0}^{t} e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

## 子标题

### 表格支持

| 列1 | 列2 | 列3 |
|-----|-----|-----|
| 数据 | $公式$ | 文本 |

### 列表

- 项目一
- 项目二

1. 步骤一
2. 步骤二
```

### 第二步：转换为 DOCX

```bash
pandoc <输入文件>.md -o <输出文件>.docx \
  --from markdown+tex_math_dollars \
  --mathml \
  -V lang=zh-CN
```

参数说明：
- `--from markdown+tex_math_dollars` — 启用 `$...$` 和 `$$...$$` 数学公式语法
- `--mathml` — 将 LaTeX 公式转为 Word 原生 OMML 方程
- `-V lang=zh-CN` — 设置文档语言为简体中文
- 可选 `--reference-doc=template.docx` — 使用自定义样式模板

### 第三步：清理与验证

生成后告知用户文件位置。如需验证公式是否正确嵌入：

```bash
pandoc output.docx -t markdown | head -50
```

## LaTeX 公式参考

以下是常用数学公式的 LaTeX 语法：

### 常用结构

| 结构 | LaTeX 语法 | 渲染结果 |
|------|-----------|---------|
| 分数 | `\frac{a}{b}` | $\frac{a}{b}$ |
| 积分 | `\int_{a}^{b} f(x) dx` | $\int_{a}^{b} f(x) dx$ |
| 求和 | `\sum_{i=1}^{n} x_i` | $\sum_{i=1}^{n} x_i$ |
| 求积 | `\prod_{i=1}^{n} x_i` | $\prod_{i=1}^{n} x_i$ |
| 极限 | `\lim_{x \to \infty} f(x)` | $\lim_{x \to \infty} f(x)$ |
| 根号 | `\sqrt{x}` 或 `\sqrt[n]{x}` | $\sqrt{x}$ |
| 上标 | `x^{n}` | $x^{n}$ |
| 下标 | `x_{n}` | $x_{n}$ |
| 上下标 | `x_{i}^{2}` | $x_{i}^{2}$ |
| 括号 | `\left( \frac{a}{b} \right)` | $\left( \frac{a}{b} \right)$ |
| 偏导 | `\frac{\partial f}{\partial x}` | $\frac{\partial f}{\partial x}$ |
| 矩阵 | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` | $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ |

### 希腊字母

`\alpha \beta \gamma \delta \epsilon \theta \lambda \mu \pi \sigma \tau \phi \omega`
`\Gamma \Delta \Theta \Lambda \Pi \Sigma \Phi \Omega`

### 常用符号

`\pm \times \div \cdot \leq \geq \neq \approx \equiv \infty \to \Rightarrow \in \subset \forall \exists`

## 注意事项

- **字体设置**：中文文档推荐使用 `-V lang=zh-CN`，Pandoc 会自动选择合适的字体
- **表格公式**：Markdown 表格中可以使用 `$...$` 行内公式
- **跨行公式**：复杂公式环境（如 `\begin{align}`）Pandoc 支持有限，建议拆分为多个 `$$...$$` 块
- **不要手动转义**：Markdown 中的 `\` 直接写即可，无需像在代码字符串中那样转义
- **标题页**：`---` 包裹的 YAML 头部会自动生成标题页
- **图片**：`![caption](path/to/image.png)` 会嵌入图片

## 与 docx-js 的对比

| 特性 | md-to-docx (Pandoc) | docx-js (Math 组件) |
|------|---------------------|---------------------|
| 公式质量 | 原生 OMML，Word 完美渲染 | OMML 残缺，常渲染异常 |
| 公式可编辑 | 可在 Word 中双击编辑 | 不稳定 |
| 复杂公式 | 完整支持 | 部分支持 |
| 样式控制 | 通过 reference-docx 模板 | 通过 JS API 精细控制 |
| 表格/排版 | 良好 | 精细 |

**结论**：含公式的文档用本 skill；不含公式的纯排版文档可用 docx skill。

## 依赖

- **pandoc** (≥ 3.0)：`pandoc --version` 检查是否已安装
  - Windows: `choco install pandoc` 或从 https://pandoc.org 下载
  - macOS: `brew install pandoc`
  - Linux: `sudo apt-get install pandoc`
