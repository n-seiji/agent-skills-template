# AGENTS.md

この repo は **skills 配布用 plugin marketplace のサンプル & テンプレート**。
アプリケーションコードは無い。

## 構成ルール

- skills の正本は `plugins/*/skills/<name>/` の実体。編集はここで行う
  (Codex の installer が symlink を実体化しないため)
- repo ルートの `skills/<name>` は symbolic link。実体を置かない
- symlink は repo 内相対パス (`../plugins/<plugin>/skills/<name>`) を維持する
- skill を追加したら: `plugins/<plugin>/skills/<name>/SKILL.md` 作成 →
  `skills/<name>` から symlink → 必要なら marketplace index / plugin.json を更新
- SKILL.md の frontmatter (name / description) は必須

## この repo 自体の再現方法

`plugins/example/skills/create-skills-marketplace/SKILL.md` に scaffold 手順がある。
