# Prejudge デザイン仕様（Figma由来）

Prejudge Version 1 のダッシュボード画面について、Figmaファイル「Prejudge - Version 1」から取得したデザイン情報を文書化したもの。ChatGPT / Codex / Muse などのAIが、毎回Figmaを参照しなくても実装・レビューできるようにすることを目的とする。

画面構成・表示条件・並び順などの機能仕様は既存の [画面構成・一覧機能仕様](../navigation_specification.md) と [Artifact 機能仕様](../functional_specification.md) が正本であり、本書はそれらを置き換えない。視覚面の方針は [画面デザイン方針](../design_guidelines.md) を参照する。本書は「Figma上に実際に描かれている値と構造」の記録である。両者の食い違いは [discrepancies.md](discrepancies.md) に分けて記録し、どちらが正しいかは判断しない。

## 制作予定の承認済みデザイン

[独立一覧画面デザイン仕様](list_screens.md) に4種類の一覧画面（通常・0件の計8フレーム）の承認済み制作方針と再開手順を記録する。こちらはFigma未制作の仕様であり、以下の実測記録とは区別する。

## 参照情報

| 項目 | 内容 |
| --- | --- |
| Figmaファイル | Prejudge - Version 1 |
| Figma URL | https://www.figma.com/design/YX83IQ7uG6sdD8fwuw0wpw/Prejudge---Version-1 |
| fileKey | `YX83IQ7uG6sdD8fwuw0wpw` |
| ファイル最終更新日時 | 2026-12-16T12:36:20Z（JSONの `lastModified`） |
| 取得日時 | 2026-12-17 23:18 JST |
| 取得方法 | Figma公式REST API `GET /v1/files/{fileKey}` で取得したファイルJSON（約1.5MB）を解析。数値はすべてJSONから実測した |
| コンポーネント数 | components 39件、componentSets 6件 |
| Styles | 0件（正式なStyles定義なし） |
| Variables | REST APIでは取得できないため未確認（詳細は [design_tokens.md](design_tokens.md)） |

### 対象フレームとNode ID

Page 1:

| フレーム | Node ID | サイズ |
| --- | --- | --- |
| Dashboard - Default | `2:3` | 1440×900 |
| Dashboard - User Menu Open | `43:1108` | 1440×900 |
| Dashboard - Empty | `43:844` | 1440×900 |
| Dashboard - Expanded | `43:510` | 1440×980 |
| Reference - Dashboard（画像の矩形） | `2:2` | 1672×941 |

Componentsページ（`28:51`）:

| フレーム | Node ID | サイズ |
| --- | --- | --- |
| Dashboard UI Components | `38:19` | 1190×2714 |

ダッシュボード各フレーム内の主要ノード（Defaultの場合）: Header `2:5`、Sidebar `2:6`、Main Content `2:7`。他のフレームでも同じ構造・同じ寸法で複製されている。

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| [README.md](README.md)（本書） | 目的、参照情報、スクリーンショット一覧 |
| [design_tokens.md](design_tokens.md) | 色・タイポグラフィ・余白・角丸・ボーダー・影の実測値と使用箇所 |
| [components.md](components.md) | 実在するコンポーネントとVariants、共通化候補 |
| [dashboard.md](dashboard.md) | ダッシュボード画面固有の仕様（階層、レイアウト、各要素、表示状態） |
| [list_screens.md](list_screens.md) | 独立一覧4画面の承認済み制作方針（Figma未制作） |
| [discrepancies.md](discrepancies.md) | 既存の機能仕様・デザイン方針とFigmaデザインの食い違い一覧 |

共通の値（色・文字・余白など）は [design_tokens.md](design_tokens.md) に、共通部品は [components.md](components.md) に集約し、[dashboard.md](dashboard.md) からは相対リンクで参照して重複させない。

## レビュー登録画面（制作前）

[review_registration.md](review_registration.md) にレビュー登録画面の承認済み制作方針、判定・理由・コメントの表示と入力条件、過去履歴、提出確認、Figma制作・検収と実装設計の引き継ぎを記録する。Figma未制作の仕様であり、実測記録とは区別する。

## スクリーンショット

このフォルダに、Figmaの実フレームから書き出した画像を置く（AIによる再現画像ではない）。

| ファイル | 内容 | 対象Node |
| --- | --- | --- |
| [dashboard-default.png](dashboard-default.png) | ダッシュボード通常状態 | `2:3` |
| [dashboard-user-menu-open.png](dashboard-user-menu-open.png) | ユーザーメニュー展開状態 | `43:1108` |
| [dashboard-empty.png](dashboard-empty.png) | 全テーブル0件の状態 | `43:844` |
| [dashboard-expanded.png](dashboard-expanded.png) | Creatorテーブル展開状態 | `43:510` |
| [header.png](header.png) | Header単体 | `2:5` |
| [sidebar.png](sidebar.png) | Sidebar単体 | `2:6` |
| [components.png](components.png) | Dashboard UI Components フレーム | `38:19` |

## 注意事項

- 本書の数値は取得時点のFigmaファイルの実測値である。Figma側を変更した場合は再取得して更新する。
- Figma上のサンプルデータ（成果物名、担当者名、件数、期限など）は見た目の確認用の例であり、業務ロジックの根拠にはしない。
- 「Figma上に存在しない」「未確認」と書いた項目は、取得したJSONの範囲で確認できなかったものである。存在しないことを推測で補わない。

## 成果物詳細画面（制作前）

[artifact_detail.md](artifact_detail.md) に成果物詳細画面の承認済み制作方針、表示・操作条件、代表7画面と状態コンポーネントの制作範囲、再開手順を記録する。Figma未制作の仕様であり、上記の実測記録とは区別する。

## レビュー詳細画面・過去のレビュー履歴（制作前）

[review_detail.md](review_detail.md) に現在ラウンド全件・個別詳細・過去ラウンド切替の承認済み制作方針、共通カード、寸法・Variants・Auto Layout・代表状態、既存コードとの照合結果を記録する。Figma未制作の仕様であり実測記録とは区別する。Approver固定の制作前提と現行更新機能との差・未確定の強制方法も同書に記録する。
