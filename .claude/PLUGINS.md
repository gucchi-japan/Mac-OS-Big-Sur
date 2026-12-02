# 導入済み Claude Code プラグイン / スキル

このリポジトリを Claude Code で開くと、`.claude/settings.json` に登録したマーケットプレイスの追加とプラグインの有効化を求められます（承認すると自動でインストールされます）。
`.claude/skills/` 以下のスキルは、このリポジトリ内でそのまま使えます。

| # | 名前 | 入手元 | 導入方法 |
|---|------|--------|----------|
| 1a | ヒューマイザー JA | [gonta223/humanizer-ja](https://github.com/gonta223/humanizer-ja) (MIT) | `.claude/skills/humanizer-ja` |
| 1b | 読みやす (yomiyasu) | [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu) | プラグイン `yomiyasu@yomiyasu` |
| 2 | diagram-design | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | プラグイン `diagram-design@diagram-design` |
| 3 | minorun-marp | [minorun365/minorun-marp-skill](https://github.com/minorun365/minorun-marp-skill) (Apache-2.0) | `.claude/skills/minorun-marp`（`theme/` と `tools/` を同梱） |
| 4 | Anthropic 公式 Office スキル | [anthropics/skills](https://github.com/anthropics/skills) | プラグイン `document-skills@anthropic-agent-skills` |
| 5 | Answer me with HTML | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) | プラグイン `answer-me-with-html@answer-me-with-html` |
| 6 | HyperFrames (HeyGen) | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | プラグイン `hyperframes@hyperframes` |
| 7 | agent-desktop (Vercel Labs) | [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0) | `.claude/skills/agent-desktop`, `agent-desktop-macos`（本体 CLI は別途インストール） |
| 8 | Apple / macOS アプリ開発 | [rshankras/claude-code-apple-skills](https://github.com/rshankras/claude-code-apple-skills) | プラグイン `apple-skills@indie-apple-stack` |
| 9 | REA | [morluto/rea](https://github.com/morluto/rea) | プラグイン `rea@rea` |
| 10 | grill-me ほか | [mattpocock/skills](https://github.com/mattpocock/skills) | プラグイン `mattpocock-skills@mattpocock` |
| 11 | Superpowers | [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | プラグイン `superpowers@superpowers-marketplace` |
| 12 | LLM Council | [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) | ライセンス表記が無いため同梱していません（下記参照） |
| 13 | Elephant-Goldfish Model (Google) | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | プラグイン `egm@egm` |
| 14 | book-to-skill | [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) (MIT) | `.claude/skills/book-to-skill` |
| 15 | Obsidian Skills | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | プラグイン `obsidian@obsidian-skills` |

## 補足

- **agent-desktop**: スキルは CLI を呼び出す手順書です。Mac で `npm install -g agent-desktop` を実行し、ターミナルにアクセシビリティ権限を付与してから使います。
- **LLM Council**: 自分の環境だけで使う場合は、Mac で次を実行します。
  `git clone https://github.com/aiwithremy/claude-skills-llm-council ~/.claude/skills/llm-council`
- **minorun-marp**: スライドを作るフォルダに `theme/` と `tools/` をコピーして使います。PDF 化には `@marp-team/marp-cli` が必要です。
- **book-to-skill**: PDF/EPUB の抽出に Python の依存パッケージが必要です（初回実行時に案内されます）。
