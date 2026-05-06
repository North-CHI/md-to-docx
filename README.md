[English](README.md) | [中文](README.zh-CN.md)

# md-to-docx

Claude Code skill for creating Word documents (.docx) with **native OMML math equations** from Markdown with LaTeX-formatted formulas.

## Why

`docx-js` (the npm package used by the official `docx` skill) generates incomplete OMML XML for math equations, causing broken rendering in Word. This skill uses **Pandoc** instead, which has over a decade of battle-tested OMML generation — all formulas render as editable native Word equations.

## How It Works

```
Markdown (LaTeX math) → Pandoc → .docx (native OMML equations)
```

1. Claude writes content as a `.md` file with `$...$` (inline) and `$$...$$` (display) LaTeX math
2. Pandoc converts to `.docx` with `--mathml` flag
3. Open in Word — all formulas are native, editable, and render correctly

## Installation

```bash
# Clone to Claude Code skills directory
mkdir -p ~/.claude/skills
git clone https://github.com/North-CHI/md-to-docx.git ~/.claude/skills/md-to-docx
```

Or via cc-switch if you use it.

## Requirements

- **pandoc** ≥ 3.0 (`brew install pandoc` / `choco install pandoc` / `apt-get install pandoc`)

## Triggers

The skill auto-invokes when you say things like:
- "生成带公式的Word文档"
- "Create a Word doc with equations"
- "Write a report with math to docx"
- "写一个含公式的docx"

## Example

User: "帮我写一份关于PID控制原理的文档，含数学公式，生成docx"

Result: A professional `.docx` file with all equations rendered as native Word OMML.

## Comparison

| Feature | md-to-docx (Pandoc) | docx-js (Math components) |
|---------|---------------------|---------------------------|
| Formula quality | Native OMML, perfect in Word | Incomplete OMML, often broken |
| Formula editable | Double-click to edit in Word | Unstable |
| Complex equations | Full LaTeX support | Partial support |
| Style control | Via reference-docx template | Via JS API |

## License

MIT
