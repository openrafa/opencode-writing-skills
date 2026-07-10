# OpenCode Writing Skills

[English](README.md) · [中文](README.zh-CN.md)

用于去除中英文 AI 写作痕迹的 OpenCode skills。安装到 `~/.opencode/skills/`，不附带 live 凭证。

**套件入口：** [opencode-methodology](https://github.com/openrafa/opencode-methodology) → [从零安装](https://github.com/openrafa/opencode-methodology/blob/main/docs/install-from-scratch.zh-CN.md)。

RAFA 把这个 bundle 当作完整方案的一层：上游 humanizer skills，加上 RAFA 的安装脚本、兼容性 lint 和文档，打包进 OpenCode。

## 归属说明

| 类型 | 上游 |
| --- | --- |
| **Vendored from** — 英文 humanizer | [blader/humanizer](https://github.com/blader/humanizer) |
| **Vendored from** — 中文翻译 | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) |
| 参考 | [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) |
| OpenCode 打包 | 由 [Cyame](https://github.com/Cyame) 在本仓库维护 |

完整说明：[`docs/upstream.zh-CN.md`](docs/upstream.zh-CN.md) · [English](docs/upstream.md)。

## 快速开始

1. 安装 [OpenCode](https://opencode.ai)。可选：[OMOS](https://github.com/code-yeongyu/oh-my-openagent)。
2. 克隆并安装：

```bash
git clone https://github.com/openrafa/opencode-writing-skills.git
cd opencode-writing-skills
bash scripts/install.sh --dry-run
bash scripts/install.sh
# → ~/.opencode/skills/opencode-writing/
```

3. 重载 OpenCode。让 Agent 人性化一段草稿，或说「去除 AI 痕迹」。
4. 按语言选 skill：英文用 `humanizer`，中文用 `humanizer-zh`。

### 会落到磁盘的内容

```text
~/.opencode/skills/opencode-writing/
├── humanizer/
└── humanizer-zh/
```

## 这是什么 / 不是什么

**是：** vendored 的写作编辑 skills；OpenCode frontmatter 与安装布局。

**不是：** 替你定语气的工具；也不保证改完就能直接发布、不用再读一遍。

## 文档

| 主题 | English | 中文 |
| --- | --- | --- |
| 上游 / vendor | [upstream.md](docs/upstream.md) | [upstream.zh-CN.md](docs/upstream.zh-CN.md) |

## 许可

MIT — Copyright (c) 2026 [Cyame](https://github.com/Cyame)。见 [`LICENSE`](LICENSE)。上游项目保留各自许可证；再分发时请保留其声明。
