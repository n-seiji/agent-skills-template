# agent-skills-template

Claude Code / Codex の**両方**に skills を公開する plugin marketplace リポジトリの
サンプル & テンプレート。

English: [README.md](README.md)

## ポイント

- **skill の実体は plugin 配下** (Codex の installer が symlink を実体化しないため)。repo ルートの `skills/` は発見用の symlink (二重管理しない)
- `.claude-plugin/` + `.agents/plugins/` の 2 つの marketplace index で
  Claude Code / Codex 両対応
- 「このようなリポジトリを作る」ための skill
  ([skills/create-skills-marketplace](skills/create-skills-marketplace/SKILL.md))
  を同梱。agent にこの skill を読ませればこの構成を再現できる

## 構成

```
├── skills/                          # 発見用 symlink → plugins/example/skills/*
│   ├── hello -> ../plugins/example/skills/hello
│   └── create-skills-marketplace -> ../plugins/example/skills/create-skills-marketplace
├── plugins/example/
│   ├── .claude-plugin/plugin.json   # Claude Code 用
│   ├── .codex-plugin/plugin.json    # Codex 用
│   ├── commands/                    # (任意) Claude Code の slash command wrapper
│   └── skills/*                     # ★ skill の実体 (real files)
├── .claude-plugin/marketplace.json  # Claude Code marketplace index
├── .agents/plugins/marketplace.json # Codex marketplace index
├── AGENTS.md / CLAUDE.md (symlink)
└── docs/installation.md
```

## インストール

[docs/installation.md](docs/installation.md) を参照。

```
# Claude Code
/plugin marketplace add n-seiji/agent-skills-template
/plugin install example@agent-skills-template

# Codex
codex plugin marketplace add n-seiji/agent-skills-template
codex plugin add example@agent-skills-template
```

## このテンプレートから新しいリポジトリを作る

GitHub の "Use this template" を使うか、agent に
[skills/create-skills-marketplace/SKILL.md](skills/create-skills-marketplace/SKILL.md)
を読ませて scaffold させる。

⭐ **このテンプレートを参考にリポジトリを作ったら、この repo に star (favorite) をお願いします!**

## License

MIT
