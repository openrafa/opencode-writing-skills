# Upstream and License Notes

> Language: [English](upstream.md) · [中文](upstream.zh-CN.md)

This repository vendors two writing-editing skills for OpenCode:

- [blader/humanizer](https://github.com/blader/humanizer) — English
- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) — Chinese translation (also references [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop))

Both trace back to [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup.

## Vendor sources

| Upstream | Relationship | URL |
| --- | --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer) | Vendor source — English humanizer skill | https://github.com/blader/humanizer |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Vendor source — Chinese translation | https://github.com/op7418/Humanizer-zh |

## OpenCode-specific changes

RAFA changes for this bundle:

- Frontmatter aligned with OpenCode skill conventions (`allowed-tools` inline list; Cursor-only tools removed).
- Install target `~/.agents/skills/` (shared by any agent) via `scripts/install.sh`.
- Compatibility lint (`scripts/lint-opencode-compat.sh`) before publish.
- Project rules elsewhere in the suite stay **`AGENTS.md` only**.

Skill bodies are vendored as-is except frontmatter; upstream example before/after blocks are unchanged.

## License

This repository is released under the MIT License — Copyright (c) 2026
[Cyame](https://github.com/Cyame). Upstream projects keep their own licenses;
preserve their notices when redistributing.
