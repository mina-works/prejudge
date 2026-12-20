# コンポーネント仕様

Figmaファイル「Prejudge - Version 1」の Componentsページ（`28:51`）と Dashboard UI Components フレーム（`38:19`）に実在するコンポーネントの記録。色・文字・余白の値は [design_tokens.md](design_tokens.md) を参照する。

- コンポーネントセット（Variantsあり）: 6件
- 単体コンポーネント: 39件（Variantsの各状態も1件として数える）
- ホバー・フォーカス・押下などのインタラクション状態のVariantsは、どのコンポーネントにも存在しない。

## コンポーネントセット（Variantsあり）

### Sidebar Nav（`40:243`）

説明: 「サイドバーの項目。Stateで現在地を、LabelとIconで各項目の内容を指定する。」

| プロパティ | 型 | 値 |
| --- | --- | --- |
| State | VARIANT | `Default`（未選択）/ `Active`（選択中）。初期値 `Default` |
| Label | TEXT | 初期値「レビュー担当」 |
| Icon | INSTANCE_SWAP | 初期値 Icon/clipboard-check（`28:76`）。候補はアイコン5種 |

寸法は両状態とも 198×44px。Auto Layout は水平、アイコンとラベルの間隔12px、左右padding 12px、上下中央揃え。アイコンは20×20px、ラベルは Noto Sans JP 14px / 行間22px。

- `Default`: 背景・枠線なし、ラベルはウェイト400。
- `Active`: 背景 `#F8D86A`、枠線 `#292929` 1.5px、角丸8px、ラベルはウェイト500。

### User Menu（`40:269`）

説明: 「アカウントメニューの開閉とログイン中ユーザー名の表示。」

| プロパティ | 型 | 値 |
| --- | --- | --- |
| State | VARIANT | `Closed` / `Open`。初期値 `Closed` |
| User name | TEXT | 初期値「佐藤 みなみ」 |

Trigger（開閉ボタン）は両状態とも 52×44px で、ユーザーアイコン（lucide:circle-user-round、32×32px）と下向き矢印（lucide:chevron-down、16×16px）を間隔4pxで横並び、角丸6px、背景・枠線なし。ユーザー名は Trigger には表示されず、`Open` の Menu Panel 内にのみ表示される。

Menu Panel（`Open` のみに存在）: 212×91px、白背景、枠線 `#292929` 2px、角丸10px。Auto Layout は垂直、間隔4px、padding 上下8px・左右10px。内部は上から:

1. ユーザー名テキスト（Noto Sans JP 500 / 14px / 行間22px）
2. 区切り線（高さ1px、`#E0E0E0`）
3. Logout 行（高さ40px、角丸5px、「ログアウト」Noto Sans JP 500 / 14px / 行間22px）

### Table Toggle（`41:306`）

説明: 「4件以上のときに表示する展開・折りたたみ操作。」

| プロパティ | 型 | 値 |
| --- | --- | --- |
| State | VARIANT | `Collapsed` / `Expanded`。初期値 `Collapsed` |
| Label | TEXT | 初期値「もっと見る（残り2件）」 |

寸法は両状態とも 180×28px。白背景、枠線 `#292929` 1px、角丸6px。ラベル（Noto Sans JP 500 / 13px）と矢印アイコン（12×12px）を間隔4pxで中央配置。`Collapsed` は下向き矢印、`Expanded` は上向き矢印。ラベルの文言はインスタンス側で指定する（展開時は「閉じる」）。

### Reviewer Table / Approver Table / Creator Table（`41:581` / `41:582` / `41:583`）

説明（3種共通）: 「担当別テーブルの表示状態。」テーブル内部の構成は [dashboard.md](dashboard.md) を参照する。

| セット | State（VARIANT） | 各状態の寸法 |
| --- | --- | --- |
| Reviewer Table | `Default`（初期値）/ `Empty` | Default 1136×202px（行3件）、Empty 1136×126px |
| Approver Table | `Default`（初期値）/ `Empty` | Default 1136×162px（行2件）、Empty 1136×126px |
| Creator Table | `Collapsed`（初期値）/ `Empty` / `Expanded` | Collapsed 1136×202px（行3件）、Expanded 1136×282px（行5件）、Empty 1136×126px |

Reviewer Table と Approver Table には展開状態のVariantが存在しない（Creator Table のみに `Expanded` がある）。

## 単体コンポーネント

### Summary Card（3種）

| コンポーネント | Node ID | 背景 | プロパティ |
| --- | --- | --- | --- |
| Summary Card / レビュー担当 | `38:20` | `#B9E5F4` | Count（初期値「3」）、Label（初期値「レビュー担当」） |
| Summary Card / 承認担当 | `38:23` | `#F6C58E` | Count（初期値「2」）、Label（初期値「承認担当」） |
| Summary Card / 進行中の成果物 | `38:26` | `#AEDBC3` | Count（初期値「5」）、Label（初期値「進行中の成果物」） |

寸法は3種とも 368×92px。枠線 `#292929` 2px、角丸12px。Auto Layout は垂直、間隔2px、上下左右とも中央揃え。Count は Noto Sans JP 700 / 36px、Label は Noto Sans JP 500 / 15px。件数の単位（「件」など）は付かない。

### New Artifact Button（`40:279`）

167×44px（Hug）。背景 `#F8D86A`、枠線 `#292929` 2px、角丸8px。Auto Layout は水平、padding 上下10px・左右20px、中央揃え。内部は「＋」アイコン（lucide:plus、20×20px）、ファイルアイコン（lucide:file-text、20×20px）、「新規作成」テキスト（Noto Sans JP 700 / 16px）の順で、アイコン群の間隔は13px、ファイルアイコンと文字の間隔は2px。テキストの先頭にはタブ文字が含まれている。

### Table Count（3種）

| コンポーネント | Node ID | 背景 |
| --- | --- | --- |
| Table Count / Reviewer | `41:309` | `#B9E5F4` |
| Table Count / Approver | `41:312` | `#F6C58E` |
| Table Count / Creator | `41:315` | `#AEDBC3` |

寸法は3種とも 48×24px（固定）、角丸12px、枠線なし。Total プロパティ（初期値「3件」「2件」「5件」）を Noto Sans JP 500 / 13px で中央表示する。幅が固定のため、件数が2桁以上になった場合の見え方はFigma上に存在しない。

### Column Headers（3種）

1096×28px、背景 `#F0F0F0`、角丸4px。列構成と列幅は [dashboard.md](dashboard.md) の各テーブルを参照する。見出しテキストは Noto Sans JP 500 / 14px。成果物名の列のみ左揃え、他の列は中央揃え。セルの左右padding は8px。

### Artifact Row（3種）

1096×36px。下辺のみ `#E1E1E1` 1px の罫線（最終行は罫線なしのインスタンスがある）。成果物名は Noto Sans JP 500 / 14px で下線（UNDERLINE）付き、その他の値は 400 / 14px。成果物名の列のみ左揃え、他の列は中央揃え。セルの左右padding は8px。

テキストプロパティ:

- Artifact Row / Reviewer（`41:261`）: 成果物名、作成者、承認担当、ラウンド、レビュー期限
- Artifact Row / Approver（`41:275`）: 成果物名、作成者、ラウンド、レビュー期限、およびステータスと自分の提出状況の INSTANCE_SWAP（バッジ差し替え）
- Artifact Row / Creator（`41:291`）: 成果物名、承認担当、レビュー担当、ラウンド、レビュー期限、およびステータスの INSTANCE_SWAP

バッジ差し替えの候補は、ステータスが Badge 4種（修正が必要 / 下書き / レビュー中 / レビュー待ち）、自分の提出状況が Badge 2種（未提出 / 提出済み）。

### Dashboard Empty State（`41:295`）

1096×72px。Message プロパティ（初期値「対応が必要なレビューはありません。」）を Noto Sans JP 400 / 14px で上下左右中央に表示する。背景・枠線・アイコンはない。

### Badge（6種）

寸法は全種 110×24px（固定）、角丸6px、ラベルは Noto Sans JP 500 / 12px で中央表示。

| コンポーネント | Node ID | 背景 | 枠線 | 文字色 |
| --- | --- | --- | --- | --- |
| Badge / 修正が必要 | `38:30` | `#F9D8D5` | なし | `#292929` |
| Badge / 下書き | `38:32` | `#EAEAEA` | なし | `#292929` |
| Badge / レビュー中 | `38:34` | `#FFF0C5` | なし | `#292929` |
| Badge / レビュー待ち | `38:36` | `#EAEAEA` | なし | `#292929` |
| Badge / 未提出 | `38:38` | `#FFFFFF` | `#94483F` 1px | `#77312A` |
| Badge / 提出済み | `38:40` | `#FFFFFF` | `#7E7E7E` 1px | `#292929` |

Badge / レビュー待ち はマスターのみ存在し、ダッシュボードのどのフレームにも配置されていない。

### Icon（6件）

全て20×20px、線色 `#292929`。

| コンポーネント | Node ID | 使用箇所 |
| --- | --- | --- |
| Icon/layout-dashboard | `40:207` | Sidebar「ダッシュボード」 |
| Icon/clipboard-check | `28:76` | Sidebar「レビュー担当」 |
| Icon/stamp | `28:75` | Sidebar「承認担当」 |
| Icon/files | `28:74` | Sidebar「進行中の成果物」 |
| Icon/archive | `28:73` | Sidebar「完了済みの成果物」 |
| Icon/archive（同名の重複） | `28:77` | 未使用（どのフレームにも配置されていない） |

Header とボタン内のアイコン（lucide:message-square-check、lucide:circle-user-round、lucide:chevron-down、lucide:plus、lucide:file-text）はコンポーネント化されておらず、各フレーム内に直接配置されている。

## コンポーネント化されていない要素（共通化候補）

以下はダッシュボード各フレームに複製配置されているが、コンポーネントではない。共通化する場合は候補として扱い、現時点の仕様としては各フレームの実測値を正とする。

| 要素 | 状態 |
| --- | --- |
| Header（1408×56px） | 4フレームに複製。内部の Brand、Header Actions も非コンポーネント |
| Sidebar（232×828px、Expanded では高さ908px） | 4フレームに複製。内部の項目は Sidebar Nav コンポーネント |
| Main Content、Summary（カードの並び）、Section header（見出し＋件数バッジ） | フレーム内の通常フレーム |
| Role accent（テーブル左端の担当色バー、幅8px） | テーブルコンポーネント内部の通常フレーム |
| ページタイトル「ダッシュボード」 | テキスト単体 |
| Divider（Sidebarの区切り線、Menu Panel の区切り線） | 個別配置 |
