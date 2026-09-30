# Writing Skills（共享 Agent Skill 包）

[English](README.md) · [中文](README.zh-CN.md)

用于去除中英文 AI 写作痕迹的 skills。作为 **common 包**安装到 `~/.agents/skills/`，默认启动的 agent（OpenCode、pi、omp）都能用来润色草稿；不附带 live 凭证。Wiki skills 是另一套按需 profile — 见 [skill profiles](https://github.com/openrafa/opencode-methodology/blob/main/docs/skill-profiles.zh-CN.md)。

**套件入口：** [opencode-methodology](https://github.com/openrafa/opencode-methodology) → [快速开始](https://github.com/openrafa/RAFA#get-started)。

RAFA 把这个 bundle 当作多工具方案的一层：上游 humanizer skills，加上 RAFA 的安装脚本、兼容性 lint 和文档，打包给任意 agent 使用。

## 归属说明

| 类型 | 上游 |
| --- | --- |
| **Vendored from** — 英文 humanizer | [blader/humanizer](https://github.com/blader/humanizer) |
| **Vendored from** — 中文翻译 | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) |
| 参考 | [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) |
| Agent 打包 | 由 [Cyame](https://github.com/Cyame) 在本仓库维护 |

完整说明：[`docs/upstream.zh-CN.md`](docs/upstream.zh-CN.md) · [English](docs/upstream.md)。

## 快速开始

### 方式一 — skills CLI（任意 agent，支持 74+ 运行时）

```bash
npx skills add openrafa/opencode-writing-skills
# → 符号链接到对应 agent 的 skill 目录（如 ~/.config/opencode/skills/）
# 只装单个 skill：
npx skills add openrafa/opencode-writing-skills --skill humanizer
```

### 方式二 — 克隆安装（RAFA common 包）

1. 选择一个从 `~/.agents/skills/` 加载 skill 的 agent 运行时（OpenCode、pi、omp — 见[工具分层](https://github.com/openrafa/opencode-methodology/blob/main/docs/tool-layering.zh-CN.md)）。
2. 克隆并安装：

```bash
git clone https://github.com/openrafa/opencode-writing-skills.git
cd opencode-writing-skills
bash scripts/install.sh --dry-run
bash scripts/install.sh
# → ~/.agents/skills/  （humanizer、humanizer-zh）
```

3. 让 Agent 人性化一段草稿，或说「去除 AI 痕迹」。
4. 按语言选 skill：英文用 `humanizer`，中文用 `humanizer-zh`。

### 会落到磁盘的内容

```text
~/.agents/skills/
├── humanizer/
└── humanizer-zh/
```

## 这是什么 / 不是什么

**是：** vendored 的写作编辑 skills；agent 中立的 frontmatter 与安装布局。

**不是：** 替你定语气的工具；也不保证改完就能直接发布、不用再读一遍。

## 文档

| 主题 | English | 中文 |
| --- | --- | --- |
| 上游 / vendor | [upstream.md](docs/upstream.md) | [upstream.zh-CN.md](docs/upstream.zh-CN.md) |

## 许可

MIT — Copyright (c) 2026 [Cyame](https://github.com/Cyame)。见 [`LICENSE`](LICENSE)。上游项目保留各自许可证；再分发时请保留其声明。
