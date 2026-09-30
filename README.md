# Writing Skills (shared agent bundle)

[English](README.md) · [中文](README.zh-CN.md)

Skills for stripping AI writing patterns from English and Chinese text. Installed into `~/.agents/skills/` as the **common pack** so any default agent launch (OpenCode, pi, omp) can humanize drafts; no live credentials included. Wiki skills are a separate opt-in profile — see [skill profiles](https://github.com/openrafa/opencode-methodology/blob/main/docs/skill-profiles.md).

**Suite hub:** [opencode-methodology](https://github.com/openrafa/opencode-methodology) → [Get started](https://github.com/openrafa/RAFA#get-started).

RAFA ships this bundle as one layer of the multi-tool stack: upstream humanizer skills, repackaged for any agent with an install script, compat lint, and docs.

## Attribution

| Kind | Upstream |
| --- | --- |
| **Vendored from** — English humanizer | [blader/humanizer](https://github.com/blader/humanizer) |
| **Vendored from** — Chinese translation | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) |
| Reference | [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) |
| Agent packaging | Maintained here by [Cyame](https://github.com/Cyame) |

Full notes: [`docs/upstream.md`](docs/upstream.md) · [中文](docs/upstream.zh-CN.md).

## Getting started

### Option A — skills CLI (any agent, 74+ supported)

```bash
npx skills add openrafa/opencode-writing-skills
# → symlinked into your agent's skill directory (e.g. ~/.config/opencode/skills/)
# pick a single skill:
npx skills add openrafa/opencode-writing-skills --skill humanizer
```

### Option B — clone and install (RAFA common pack)

1. Pick an agent runtime that loads skills from `~/.agents/skills/` (OpenCode, pi, omp — see [tool layering](https://github.com/openrafa/opencode-methodology/blob/main/docs/tool-layering.md)).
2. Clone and install:

```bash
git clone https://github.com/openrafa/opencode-writing-skills.git
cd opencode-writing-skills
bash scripts/install.sh --dry-run
bash scripts/install.sh
# → ~/.agents/skills/  (humanizer, humanizer-zh)
```

3. Ask the Agent to humanize a draft, or say "remove AI writing patterns" / "去除 AI 痕迹".
4. Pick the skill by language: `humanizer` for English, `humanizer-zh` for Chinese.

### What lands on disk

```text
~/.agents/skills/
├── humanizer/
└── humanizer-zh/
```

## What this is / is not

**Is:** vendored writing-editing skills; agent-neutral frontmatter and install layout.

**Is not:** a tone coach that replaces your judgment; not a guarantee that output is publish-ready without a second read.

## Docs

| Topic | English | 中文 |
| --- | --- | --- |
| Upstream / vendor | [upstream.md](docs/upstream.md) | [upstream.zh-CN.md](docs/upstream.zh-CN.md) |

## License

MIT — Copyright (c) 2026 [Cyame](https://github.com/Cyame). See [`LICENSE`](LICENSE). Upstream projects keep their own licenses; preserve their notices when redistributing.
