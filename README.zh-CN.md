[English](README.md) | [中文](README.zh-CN.md)

# md-to-docx

一个 Claude Code Skill，通过 Markdown + LaTeX 公式 → Pandoc → Word 原生 OMML 方程的方式，生成带数学公式的 `.docx` 文档。

## 为什么需要这个 Skill

官方 `docx` skill 底层使用 `docx-js` 生成 OMML 数学公式，但生成的 XML 不完整，导致 Word 打开后公式渲染异常（乱码、错位、无法编辑）。本 skill 改用 **Pandoc** —— 一个经过十多年打磨的文档转换工具，生成的 OMML 方程在 Word 中完美渲染、可双击编辑。

## 工作原理

```
Markdown 文档 (LaTeX 数学公式) → Pandoc 转换 → .docx (Word 原生 OMML 方程)
```

1. Claude 根据你的需求，将内容写成 `.md` 文件，数学公式使用 `$...$`（行内）和 `$$...$$`（块级）LaTeX 语法
2. Pandoc 一键转换为 `.docx`，公式转为 Word 原生 OMML 格式
3. 用 Word 打开即可——所有公式都是原生方程，可编辑、排版正常

## 安装

```bash
# 克隆到 Claude Code 的 skills 目录
mkdir -p ~/.claude/skills
git clone https://github.com/North-CHI/md-to-docx.git ~/.claude/skills/md-to-docx

# 如果使用 cc-switch
# 将仓库克隆到 ~/.cc-switch/skills/ 并创建符号链接
```

## 依赖

- **pandoc** ≥ 3.0
  - macOS: `brew install pandoc`
  - Windows: `choco install pandoc` 或从 https://pandoc.org 下载
  - Linux: `sudo apt-get install pandoc`

## 自动触发

当你对 Claude 说出以下类似的话时，此 Skill 会自动加载：

- "生成一份带公式的 Word 文档"
- "写一个含数学公式的 docx"
- "帮我做一份 PID 控制原理的报告，要 docx 格式"
- "Create a Word document with math equations"

## 使用示例

> 用户：帮我写一份关于 PID 控制原理的文档，含数学公式，生成 docx

Claude 会自动编写 Markdown 文件（含 LaTeX 公式），然后执行：

```bash
pandoc PID_report.md -o PID_report.docx \
  --from markdown+tex_math_dollars \
  --mathml \
  -V lang=zh-CN
```

生成的 `.docx` 中，所有公式（积分、分数、求和、上下标等）均为 Word 原生方程。

## 对比

| 特性 | md-to-docx (Pandoc) | docx-js (Math 组件) |
|------|---------------------|---------------------|
| 公式渲染质量 | 原生 OMML，Word 完美渲染 | OMML 残缺，经常显示异常 |
| 公式可编辑性 | 双击即可在 Word 中编辑 | 不稳定 |
| 复杂公式支持 | 完整 LaTeX 语法 | 部分支持 |
| 样式/排版控制 | 通过 reference-docx 模板 | 通过 JS API 精细控制 |
| 适用场景 | **需要公式的文档** | 纯排版（无公式）文档 |

## 支持的 LaTeX 公式

| 结构 | LaTeX 语法 |
|------|-----------|
| 分数 | `\frac{a}{b}` |
| 积分 | `\int_{a}^{b} f(x) dx` |
| 求和 | `\sum_{i=1}^{n} x_i` |
| 根号 | `\sqrt{x}` 或 `\sqrt[n]{x}` |
| 上下标 | `x^{n}`, `x_{n}`, `x_{i}^{2}` |
| 括号 | `\left( \frac{a}{b} \right)` |
| 偏导 | `\frac{\partial f}{\partial x}` |
| 极限 | `\lim_{x \to \infty} f(x)` |
| 矩阵 | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` |
| 希腊字母 | `\alpha \beta \gamma \theta \lambda \mu \pi \sigma \phi \omega` |

## 许可

MIT
