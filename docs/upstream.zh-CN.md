# 上游与许可说明

> 语言：[English](upstream.md) · [中文](upstream.zh-CN.md)

本仓库为 OpenCode vendored 两个写作编辑 skill：

- [blader/humanizer](https://github.com/blader/humanizer) — 英文
- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) — 中文翻译（亦参考 [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)）

二者均基于 [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)，由 WikiProject AI Cleanup 维护。

## Vendor 来源

| 上游 | 关系 | URL |
| --- | --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer) | Vendor 源 — 英文 humanizer | https://github.com/blader/humanizer |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Vendor 源 — 中文翻译 | https://github.com/op7418/Humanizer-zh |

## OpenCode 侧改动

RAFA 在本 bundle 上的改动：

- frontmatter 对齐 OpenCode skill 约定（`allowed-tools` 内联列表；去掉 Cursor 专属工具）。
- 通过 `scripts/install.sh` 安装到 `~/.opencode/skills/opencode-writing/`。
- 发布前跑兼容性 lint（`scripts/lint-opencode-compat.sh`）。
- 套件内其它项目规则仍只用 **`AGENTS.md`**。

skill 正文除 frontmatter 外按上游 vendored；示例 before/after 块未改。

## 许可

本仓库以 MIT License 发布 — Copyright (c) 2026 [Cyame](https://github.com/Cyame)。上游项目保留各自许可证；再分发时请保留其声明。
