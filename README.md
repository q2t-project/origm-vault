# Origm Vault – 構造を折り、意味を立ち上げる記述システム

> [!IMPORTANT]
> **開発終了 / Discontinued（2026-12-30）**
>
> Origm は2025年7月に実施した構造記述言語の実験的プロジェクトです。開発は終了しており、本リポジトリは研究・開発履歴として保存します。当時の概念・理論的主張は、現行の3DSLの見解や仕様を代表するものではありません。新規開発・保守・サポートは行いません。
>
> Origm is a discontinued experimental project from July 2025. This repository is retained as a historical research and development record; its concepts and claims do not represent the current 3DSL project. No further development, maintenance, or support is planned.

以下は当時の構想・実装内容の記録です。

Origm（オリグム）は、「構造がどこにあるのか？」という問い──  
すなわち、構造は世界の側にあるのか、それとも認識の行為によって生成されるのか──  
という古典的な対立を、“折り目（fold）”という単位で折り合わせる実践的記述体系です。

このVaultは、Origmに基づくテンプレート・分類語彙・構造シミュレーションなどを統合・公開する空間として設計されています。

---

## 📦 フォルダ構成

| フォルダ | 内容 |
|----------|------|
| `zettel/` | テンプレート・分類語彙・進化Zettel |
| `fold_templates/` | fold構造テンプレの設計素材 |
| `macro/` | fold_macro構造の派生・推薦テンプレ群 |
| `canvas/` | Obsidian Canvas構造（分類・テンション分布など） |
| `docs/` | GitHub Pages 用のHTML / JS / 可視化コンテンツ |
| `src/` | Pythonスクリプト、DSL変換、解析系など |
| `scripts/` | 補助ツール（diff処理、正規化、分類支援など） |
| `config/` | DataviewフィルタやGitHub Actions設定（予定） |

---

## 🧭 旧ダッシュボードの機能（記録）

- 推薦テンプレのUI選択とQuickAdd連携  
- fold_macro構造への変換スニペット  
- Canvas可視化（分類・テンション分布など）  
- テンプレ進化ルートの構造比較・逆算支援  

---

## 🔍 関連トピック（GitHubタグ）

- `obsidian`
- `template-system`
- `q2t`
- `knowledge-structure`
- `vault`
- `structure-notation`

---

## 📄 ライセンス

本Vault内のテンプレート・スクリプト・可視化素材は、以下のライセンスで公開されています：

[MIT License](LICENSE)

---

## 研究・開発履歴の保存

当時のソースコード、テンプレート、可視化素材およびコミット履歴を保存します。旧ダッシュボードとUML一覧への公開リンクは撤去しました。
