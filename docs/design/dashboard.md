# ダッシュボード画面仕様

Figmaの Dashboard - Default（`2:3`、1440×900px）を基準に、User Menu Open（`43:1108`）、Empty（`43:844`）、Expanded（`43:510`、1440×980px）の各状態を記録する。色・文字・余白の共通値は [design_tokens.md](design_tokens.md)、部品の詳細は [components.md](components.md) を参照する。表示条件・並び順などの機能仕様は [画面構成・一覧機能仕様](../navigation_specification.md) が正本であり、本書ではFigma上の見た目と配置のみを扱う。

スクリーンショット: [通常状態](dashboard-default.png) / [ユーザーメニュー展開](dashboard-user-menu-open.png) / [0件](dashboard-empty.png) / [展開](dashboard-expanded.png)

## 画面全体の階層とレイアウト

背景は `#FAF9F5`。画面は Header、Sidebar、Main Content の3領域で構成される。3領域とも Auto Layout の外側に絶対配置されており、画面全体を包むAuto Layoutは存在しない。

| 領域 | 位置（左上） | サイズ | 備考 |
| --- | --- | --- | --- |
| Header | (16, 8) | 1408×56px | 画面上部に浮いた帯。左右に16pxの余白 |
| Sidebar | (0, 72) | 232×828px | Headerの下、左端に接する |
| Main Content | (240, 72) | 1200×828px | Sidebarの右隣（Sidebar幅232px＋8pxの隙間） |

Expanded フレームでは画面高さが980pxになり、SidebarとMain Contentの高さが908pxに伸びる（幅と位置は同じ）。Empty フレームではMain Contentの下部に大きな空白が残る（領域の高さは通常状態と同じ828px）。

リサイズ設定は、ほぼ全ノードが constraints = LEFT/TOP、サイズは FIXED が中心で、画面幅の変化に追随する設定（Fill、右寄せ、中央寄せなど）は限定的である。Fill が指定されているのは Role accent（縦方向）、Sidebarの区切り線（横方向）、Creatorテーブルの見出し行の Spacer、Menu Panel 内の各行のみ。レスポンシブ時の見え方はFigma上に存在しない。

## Header

1408×56px、背景 `#FAF9F5`、枠線 `#292929` 2px、角丸12px。Auto Layout は水平、padding 上下7px・左右24px、両端配置（SPACE_BETWEEN）、上下中央揃え。スクリーンショット: [header.png](header.png)

- 左端 Brand: ロゴアイコン（lucide:message-square-check、32×32px）とサービス名「Prejudge」（Inter 700 / 24px）を間隔8pxで横並び。
- 右端 Header Actions: User Menu（[components.md](components.md#user-menu40269)）と New Artifact Button（[components.md](components.md#new-artifact-button40279)）を間隔24pxで横並び。
- ヘルプや通知などの追加アイコンはFigma上に存在しない。

### ユーザーメニュー

通常状態は Trigger（ユーザーアイコン＋下向き矢印、52×44px）のみで、ユーザー名は表示されない。展開状態（Dashboard - User Menu Open）では Menu Panel（212×91px）が Trigger の左下に重なって表示される。Panel の右端は Trigger の右端より手前にあり、Panel の左端は画面左から995pxの位置。Panel 内はユーザー名、区切り線、「ログアウト」の順（詳細は [components.md](components.md#user-menu40269)）。

なお、展開状態フレームのサンプルユーザー名は「小林 真央」で、他のフレームの「佐藤 みなみ」と異なる（サンプルデータの不整合として記録する）。

## Sidebar

232×828px、背景 `#FAF9F5`、右辺のみ `#292929` 2px の枠線。Auto Layout は垂直、間隔8px、padding 四辺16px、項目は左右中央揃え。スクリーンショット: [sidebar.png](sidebar.png)

上から順に Sidebar Nav（198×44px）を配置する。

| 順序 | ラベル | アイコン | 状態 |
| --- | --- | --- | --- |
| 1 | ダッシュボード | Icon/layout-dashboard | Active（選択中） |
| 2 | レビュー担当 | Icon/clipboard-check | Default |
| 3 | 承認担当 | Icon/stamp | Default |
| 4 | 進行中の成果物 | Icon/files | Default |
| — | 区切り線（`#BDBDBD` 1px、幅198px） | — | — |
| 5 | 完了済みの成果物 | Icon/archive | Default |

選択中（Active）と未選択（Default）の見た目の差は [components.md](components.md#sidebar-nav40243) を参照する。件数バッジやユーザー情報はSidebar内に存在しない。項目は上部に寄っており、下部は空白である。

## Main Content

1200×828px。Auto Layout は垂直、間隔16px、padding 上下24px・左右32px。内部の並びは上から:

1. ページタイトル「ダッシュボード」（Noto Sans JP 700 / 28px）
2. Summary（Summary Card 3枚の横並び）
3. Reviewer Table
4. Approver Table
5. Creator Table

### Summaryカード

368×92pxのカード3枚を間隔16pxで横並び（合計幅1136px）。左から「レビュー担当」「承認担当」「進行中の成果物」の順で、背景は各担当色。カード内は件数（36px太字、単位なし）が上、ラベル（15px）が下で、上下左右中央揃え。詳細は [components.md](components.md#summary-card3種)。

通常状態のサンプル件数はレビュー担当3、承認担当2、進行中の成果物5で、各テーブルの件数バッジ（「3件」「2件」「5件」）と一致している。Empty状態では3枚とも「0」。

### テーブル共通の構成

3テーブルとも幅1136px、白背景、枠線 `#292929` 2px、角丸12px。左端に担当色の Role accent（幅8px、高さはテーブル高さから上下2pxずつ内側）が付き、その右が Table content（padding 上下10px・左右16px、縦間隔4px）。

Table content の内部は上から:

1. Section header（高さ30px）: 見出し（Noto Sans JP 700 / 20px）と件数バッジ（Table Count、48×24px）を間隔10pxで横並び。Creatorテーブルでは右端に Table Toggle が付く場合がある。
2. Column Headers（1096×28px、背景 `#F0F0F0`、角丸4px）: 0件状態では表示されない。
3. Artifact Row（1096×36px）× 表示件数。行間隔は4px。最終行以外は下辺に `#E1E1E1` 1px の罫線。
4. 0件状態では行の代わりに Dashboard Empty State（1096×72px、メッセージ中央表示）。

テーブルの高さは内容で決まる: 行3件で202px、行2件で162px、行5件（展開時）で282px、0件で126px。行1件あたり40px（行36px＋間隔4px）。

### Reviewer Table（レビュー担当）

見出し「レビュー担当」、担当色 `#B9E5F4`。列構成:

| 列 | 幅 | 揃え | 内容 |
| --- | --- | --- | --- |
| 成果物名 | 440px | 左 | Noto Sans JP 500 / 14px |
| 作成者 | 180px | 中央 | 400 / 14px |
| 承認担当 | 180px | 中央 | 400 / 14px |
| ラウンド | 120px | 中央 | 「R1」「R2」形式 |
| レビュー期限 | 176px | 中央 | 「12月18日」形式（年・曜日・時刻なし） |

ステータス列とアクションボタン列は存在しない。通常状態では3行表示され、Table Toggle は付いていない。展開状態のVariantも存在しない。

### Approver Table（承認担当）

見出し「承認担当」、担当色 `#F6C58E`。列構成:

| 列 | 幅 | 揃え | 内容 |
| --- | --- | --- | --- |
| 成果物名 | 360px | 左 | Noto Sans JP 500 / 14px |
| 作成者 | 150px | 中央 | 400 / 14px |
| ステータス | 150px | 中央 | Badge（110×24px） |
| 自分の提出状況 | 170px | 中央 | Badge（未提出 / 提出済み） |
| ラウンド | 100px | 中央 | 「R1」「R2」形式 |
| レビュー期限 | 166px | 中央 | 「12月21日」形式 |

通常状態では2行表示。サンプルではステータス「レビュー中」＋自分の提出状況「未提出」の行と、ステータス「修正が必要」＋「提出済み」の行が描かれている。Table Toggle は付いておらず、展開状態のVariantも存在しない。

### Creator Table（進行中の成果物）

見出し「進行中の成果物」、担当色 `#AEDBC3`。列構成:

| 列 | 幅 | 揃え | 内容 |
| --- | --- | --- | --- |
| 成果物名 | 360px | 左 | Noto Sans JP 500 / 14px |
| 承認担当 | 160px | 中央 | 400 / 14px |
| レビュー担当 | 170px | 中央 | 400 / 14px。複数人の場合は「高橋 彩 ほか1名」形式 |
| ステータス | 150px | 中央 | Badge（110×24px） |
| ラウンド | 100px | 中央 | 「R1」「R2」、下書き行では「—」 |
| レビュー期限 | 156px | 中央 | 「12月18日」形式。下書き行でも日付が表示されている |

通常状態（Collapsed）では5件中3行を表示し、見出し行の右端に Table Toggle「もっと見る（残り2件）」（下向き矢印）が付く。展開状態（Expanded、Dashboard - Expanded フレーム）では5行すべてを表示し、Toggle は「閉じる」（上向き矢印）になる。展開に伴いテーブル高さは202pxから282px、画面高さは900pxから980pxに伸びる。

サンプル行には、下書き（Badge / 下書き、ラウンド「—」）、修正が必要、レビュー中の各ステータスと、複数レビュー担当の「ほか1名」表記が含まれている。

レビュー担当列の人数別の表示形式・代表として表示するUserの選定基準は、[レビュー担当列の表示仕様](../navigation_specification.md#レビュー担当列の表示仕様) に従う。

### ステータス表示

バッジは全種 110×24px、角丸6px、ラベル12px（詳細は [components.md](components.md#badge6種)）。ダッシュボード上に実際に配置されているのは「修正が必要」「下書き」「レビュー中」の3種と、自分の提出状況の「未提出」「提出済み」。「レビュー待ち」バッジはコンポーネントのみ存在し、画面上には配置されていない。完了（reviewed）を示すバッジはFigma上に存在しない。

### 0件表示（Empty）

Dashboard - Empty フレームでは、Summaryカード3枚とも「0」、3テーブルとも件数バッジ「0件」で、列見出しと行の代わりに空状態メッセージが中央表示される。テーブル高さは各126px。

| テーブル | メッセージ |
| --- | --- |
| Reviewer Table | 対応が必要なレビューはありません。 |
| Approver Table | 現在、担当している承認案件はありません。 |
| Creator Table | 進行中の成果物はありません。 |

一部のテーブルだけが0件の状態は、フレームとしては存在しない（各テーブルの Empty Variant は個別に存在する）。

## プロトタイプ遷移（interactions）

Figma上に設定されている遷移は以下の2種類のみ。いずれも画面遷移ではなく、コンポーネントのVariant切り替え（CHANGE_TO）で、アニメーション（transition）は指定されていない。

| 操作 | 遷移先 |
| --- | --- |
| User Menu の Trigger をクリック | Closed → Open |
| Open 状態の Trigger をクリック、または Esc キー | Open → Closed |
| Creator Table の Table Toggle（Collapsed）をクリック | Creator Table が Expanded になる |
| Creator Table の Table Toggle（Expanded）をクリック | Creator Table が Collapsed に戻る |

Sidebar の項目、成果物名、New Artifact Button、「ログアウト」には遷移が設定されていない（プロトタイプ上は押しても何も起きない）。成果物名のテキストには下線（textDecoration: UNDERLINE）が付いており、文字色は他の値と同じ `#292929`。

## Figma上に存在しない要素

- テーブル行内のアクションボタン（レビューする、編集、削除など）
- 検索、絞り込み、並び替えの操作UI
- ページネーション
- 期限超過・期限間近の強調表示（赤字など）。サンプルの期限はすべて通常の文字色
- ホバー、フォーカス、押下、無効状態の見た目
- 担当者のアバター画像（名前のテキストのみ）
- モバイル・狭い画面幅のレイアウト
- 完了済み成果物、担当別一覧、成果物詳細など他画面のフレーム（Page 1 にあるのはダッシュボード4状態と Reference 画像のみ）
