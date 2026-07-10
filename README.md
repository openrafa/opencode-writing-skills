# OpenCode Writing Skills

[English](README.md) · [中文](README.zh-CN.md)

OpenCode skills for stripping AI writing patterns from English and Chinese text. Install into `~/.opencode/skills/`; no live credentials included.

**Suite hub:** [opencode-methodology](https://github.com/openrafa/opencode-methodology) → [Install from scratch](https://github.com/openrafa/opencode-methodology/blob/main/docs/install-from-scratch.md).

RAFA ships this bundle as one layer of a full OpenCode stack: upstream humanizer skills, repackaged for OpenCode with an install script, compat lint, and docs.

## Attribution

| Kind | Upstream |
| --- | --- |
| **Vendored from** — English humanizer | [blader/humanizer](https://github.com/blader/humanizer) |
| **Vendored from** — Chinese translation | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) |
| Reference | [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) |
| OpenCode packaging | Maintained here by [Cyame](https://github.com/Cyame) |

Full notes: [`docs/upstream.md`](docs/upstream.md) · [中文](docs/upstream.zh-CN.md).

## Getting started

1. Install [OpenCode](https://opencode.ai). Optional: [OMOS](https://github.com/code-yeongyu/oh-my-openagent).
2. Clone and install:

```bash
git clone https://github.com/openrafa/opencode-writing-skills.git
cd opencode-writing-skills
bash scripts/install.sh --dry-run
bash scripts/install.sh
# → ~/.opencode/skills/opencode-writing/
```

3. Reload OpenCode. Ask the Agent to humanize a draft, or say "remove AI writing patterns" / "去除 AI 痕迹".
4. Pick the skill by language: `humanizer` for English, `humanizer-zh` for Chinese.

### What lands on disk

```text
~/.opencode/skills/opencode-writing/
├── humanizer/
└── humanizer-zh/
```

## What this is / is not

**Is:** vendored writing-editing skills; OpenCode frontmatter and install layout.

**Is not:** a tone coach that replaces your judgment; not a guarantee that output is publish-ready without a second read.

## Docs

| Topic | English | 中文 |
| --- | --- | --- |
| Upstream / vendor | [upstream.md](docs/upstream.md) | [upstream.zh-CN.md](docs/upstream.zh-CN.md) |

## License

MIT — Copyright (c) 2026 [Cyame](https://github.com/Cyame). See [`LICENSE`](LICENSE). Upstream projects keep their own licenses; preserve their notices when redistributing.
