# デザイントークン（実測値）

Figmaファイル「Prejudge - Version 1」（取得情報は [README.md](README.md) を参照）で実際に使われている色・タイポグラフィ・余白・角丸・ボーダー・影を集計したもの。

## 定義の状態

- **Styles: 0件。** JSONの `styles` は空であり、色・文字・効果の正式なStyles定義は存在しない。
- **Variables: 未確認。** Variablesの定義はREST APIでは取得できないため、存在の有無を確認できていない。ただし、取得した全ノードに `boundVariables`（Variablesへの紐付け）は1件もなく、値はいずれもノードに直接指定されている。
- したがって本書の値はすべて「個別に指定された値の集計」であり、正式に定義されたトークンではない。実装時は本書の値を共通変数として定義することを推奨するが、その命名や体系は本書では決めない。

## 色

塗り（fill）と線（stroke）はすべて単色（SOLID）。グラデーションは存在しない（Reference - Dashboard の画像矩形を除く）。色はHEX表記、件数はファイル全体（非表示ノードを除く）での使用ノード数。

| HEX | 主な用途 | 使用箇所の例 | 件数 |
| --- | --- | --- | --- |
| `#292929` | 文字色、輪郭線、アイコン線 | 全テキスト、Header/Sidebar/カード/テーブルの枠線 | fill 454 / stroke 185 |
| `#FFFFFF` | テーブル・メニューの背景 | 各テーブル、Menu Panel、Table Toggle、Badge / 未提出・提出済み | fill 39 |
| `#FAF9F5` | 画面・Header・Sidebarの背景 | ダッシュボード各フレーム、Header、Sidebar | fill 13 |
| `#B9E5F4` | レビュー担当の担当色（水色） | Summary Card / レビュー担当、Table Count / Reviewer、Role accent | fill 18 |
| `#F6C58E` | 承認担当の担当色（オレンジ） | Summary Card / 承認担当、Table Count / Approver、Role accent | fill 18 |
| `#AEDBC3` | 進行中の成果物の担当色（ミントグリーン） | Summary Card / 進行中の成果物、Table Count / Creator、Role accent | fill 20 |
| `#F8D86A` | 主操作・選択状態（イエロー） | New Artifact Button、Sidebar Nav（Active） | fill 14 |
| `#F0F0F0` | テーブル列見出しの背景 | Column Headers（3種） | fill 16 |
| `#E1E1E1` | テーブル行の罫線 | Artifact Row の下線 | stroke 29 |
| `#FFF0C5` | Badge / レビュー中 の背景（淡いイエロー） | ステータスバッジ | fill 15 |
| `#F9D8D5` | Badge / 修正が必要 の背景（淡いピンク） | ステータスバッジ | fill 11 |
| `#EAEAEA` | Badge / 下書き・レビュー待ち の背景（ライトグレー） | ステータスバッジ | fill 7 |
| `#94483F` | Badge / 未提出 の枠線（赤系） | 自分の提出状況バッジ | stroke 6 |
| `#77312A` | Badge / 未提出 の文字色（赤系） | 自分の提出状況バッジ | fill 6 |
| `#7E7E7E` | Badge / 提出済み の枠線（グレー） | 自分の提出状況バッジ | stroke 5 |
| `#BDBDBD` | Sidebarの区切り線 | Divider（LINE） | stroke 4 |
| `#E0E0E0` | ユーザーメニューの区切り線 | Menu Panel 内 Divider | fill 2 |

担当色は、サマリーカードの背景、テーブル左端のアクセント（Role accent）、件数バッジ（Table Count）の3箇所で共通して使われている。

## タイポグラフィ

フォントは2種類。日本語・数字は Noto Sans JP、サービス名「Prejudge」のみ Inter。letterSpacing は全テキストで 0。行間（lineHeightPx）は文字サイズの1.2倍が基本で、サイドバーのラベルとユーザーメニュー内テキストのみ14pxに対して22px。

| フォント | ウェイト | サイズ | 行間 | 主な用途 | 件数 |
| --- | --- | --- | --- | --- | --- |
| Noto Sans JP | 700 | 36px | 43.2px | Summary Card の件数 | 15 |
| Noto Sans JP | 700 | 28px | 33.6px | ページタイトル「ダッシュボード」 | 4 |
| Inter | 700 | 24px | 29.0px | サービス名「Prejudge」 | 4 |
| Noto Sans JP | 700 | 20px | 24px | テーブル見出し（レビュー担当など） | 19 |
| Noto Sans JP | 700 | 16px | 19.2px | New Artifact Button の「新規作成」 | 5 |
| Noto Sans JP | 500 | 15px | 18px | Summary Card のラベル | 15 |
| Noto Sans JP | 500 | 14px | 16.8px | 成果物名、列見出し | 133 |
| Noto Sans JP | 400 | 14px | 16.8px | テーブル内の値、空状態メッセージ | 166 |
| Noto Sans JP | 500 | 14px | 22px | Sidebar Nav（Active）のラベル、ユーザーメニュー内テキスト | 9 |
| Noto Sans JP | 400 | 14px | 22px | Sidebar Nav（Default）のラベル | 17 |
| Noto Sans JP | 500 | 13px | 15.6px | 件数バッジ「3件」、Table Toggle のラベル | 29 |
| Noto Sans JP | 500 | 12px | 14.4px | ステータスバッジのラベル | 44 |

## 余白

Auto Layout の間隔（itemSpacing）と内側余白（padding）の実測値。頻出する値は 2 / 4 / 8 / 10 / 12 / 16 / 20 / 24 / 32px。

| 値 | 主な使用箇所 |
| --- | --- |
| 2px | Summary Card 内の件数とラベルの間隔、New Artifact Button 内のアイコンと文字の間隔 |
| 4px | テーブル内部（Table content）の縦間隔、Table Toggle のラベルと矢印の間隔、ユーザーメニューのアイコン間隔・Menu Panel 内の縦間隔 |
| 8px | Sidebar の項目間隔、Brand（ロゴとサービス名）の間隔、テーブルセルの左右padding |
| 10px | テーブル見出しと件数バッジの間隔、Table content の上下padding、Menu Panel の左右padding、New Artifact Button の上下padding |
| 12px | Sidebar Nav のアイコンとラベルの間隔、Sidebar Nav の左右padding |
| 16px | Main Content の縦間隔と Summary Card 間の間隔、Sidebar の四辺padding、Table content の左右padding |
| 20px | New Artifact Button の左右padding |
| 24px | Main Content の上下padding、Header の左右padding、Header Actions の間隔 |
| 32px | Main Content の左右padding |
| 7px | Header の上下padding（他と異なる値） |
| 13px | New Artifact Button のアイコン群の間隔（他と異なる値） |
| 436px | Header の itemSpacing（SPACE_BETWEEN と併用されており、実質は両端配置。固定間隔としては扱わない） |

## 角丸

| 値 | 主な使用箇所 | 件数 |
| --- | --- | --- |
| 12px | Header、Summary Card、テーブル外枠、Table Count（件数バッジ） | 60 |
| 8px | Sidebar Nav（Active）、New Artifact Button | 10 |
| 6px | ステータスバッジ、Table Toggle、ユーザーメニューの Trigger | 57 |
| 4px | Column Headers（列見出し帯） | 16 |
| 10px | Menu Panel | 2 |
| 5px | Logout 行、Componentsページのコンポーネントセット枠（画面要素ではない） | 8 |

## ボーダー

線の色は基本 `#292929`、配置は内側（INSIDE）。太さは用途で使い分けられている。

| 太さ | 主な使用箇所 |
| --- | --- |
| 2px | Header、Summary Card、テーブル外枠、New Artifact Button、Menu Panel、Sidebar の右辺のみ |
| 1.5px | Sidebar Nav（Active） |
| 1px | Table Toggle、Badge / 未提出・提出済み、テーブル行の下線（`#E1E1E1`）、Sidebar の区切り線（`#BDBDBD`） |

アイコンの線幅は 1.33〜2.67px の範囲で、アイコンごとに異なる（Lucideアイコンを拡大・縮小して配置しているため）。画面要素のボーダーとは区別する。

## 影・効果

- **影（effects）は存在しない。** 全ノードで effects の指定は0件。
- 不透明度（opacity）の指定もなく、全要素が不透明。
