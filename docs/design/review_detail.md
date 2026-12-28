# レビュー詳細画面デザイン仕様（制作前）

2026-12-28 記録。基本デザイン8項目とラウンド間のApprover固定前提は本人確認済み。以下の寸法・部品名・補助状態は制作初期設定（Figma実測値ではない）。Figma未制作・最終検収未実施。

- 機能・認可: [Artifact 機能仕様](../functional_specification.md)、[画面構成・一覧機能仕様](../navigation_specification.md)
- 共通デザイン: [画面デザイン方針](../design_guidelines.md)、[実測トークン](design_tokens.md)、[既存部品](components.md)、[成果物詳細](artifact_detail.md)、[レビュー登録](review_registration.md)、[一覧画面](list_screens.md)
- コード照合: main のコミット [56cb474](https://github.com/mina-works/prejudge/commit/56cb47427a5620266b9c8f90d6cecc026c2cc1c1)（2026-12-28確認）。既存認可、状態遷移、Review/ReviewIssueのデータ構造を変更しない。

## 1. 目的・画面構成

Creatorは修正・次回制作に活かすため指摘を一括確認し、Reviewer/Approverは自身の提出内容や公開済みの他者の判断を確認する。既存の Reviews#index と Reviews#show を維持する方向とし、一覧をカードによる全文表示に拡充する。具体的なRoutingはRails設計で決定する。

| 画面 | 対象 | 主な導線 |
| --- | --- | --- |
| 現在のレビュー詳細 | 現在ラウンドの公開済みレビュー全件 | 成果物詳細の「レビュー詳細を見る」 |
| 個別レビュー詳細 | 認可済みの1件（現在/過去） | レビュー登録成功時、自分のレビュー詳細へ。全件画面の氏名リンクからも参照 |
| 過去のレビュー履歴 | 選択した過去ラウンドの公開済みレビュー全件 | 成果物詳細の「過去のレビュー履歴を見る」、レビュー登録画面の同リンク（別タブ） |

全件画面は1カラム、集計の下にレビューカードを並べる。未提出の担当者や提出進捗カードは表示しない。個別詳細は同じReview Cardを1件表示し、集計は置かない。提出済みレビューを編集・削除・取り消す操作は追加しない。

## 2. 公開条件・取得範囲（既存機能維持）

全画面・直接URLへのアクセスに既存の Artifact#viewable_by? と Artifact#viewable_reviews を適用する。公開対象を確定した集合からラウンドで絞り込み、集計とカードの対象を一致させる。

| 閲覧者 | 現在ラウンド | 過去ラウンド |
| --- | --- | --- |
| Creator（下書き以外） | 提出直後から公開（全員の提出を待たない） | 公開 |
| 現在のReviewer/Approver、本人未提出 | 非公開 | 公開 |
| 現在のReviewer/Approver、本人提出済み | 公開 | 公開 |
| 担当外・元担当者（現在担当外） | 閲覧不可 | 閲覧不可 |

下書きはCreatorのみ閲覧可能、履歴への導線なし。現行コードではCreatorのReview index直接アクセスは可能（通常は0件）。未ログイン・成果物閲覧不可・閲覧できない個別Reviewの直接指定（404）の処理は既存仕様を維持する。他の成果物のReview IDも取得不可。

- 「修正が必要」は再提出前のため、原因となったレビューは現在ラウンドに属する。完了時は最終ラウンドを現在として扱う。再提出直後は新しいcurrent_roundに切り替わり、前回のレビューは過去になる。
- 現在のレビューへのリンクは公開済みかつ1件以上の場合のみ。R1は履歴リンク非表示。R2以降の過去履歴は現在が非公開・0件でも閲覧可能。登録画面からの別タブ遷移は過去だけを対象とする。
- 直接アクセス等で現在ラウンドが非公開なら、数値（0件含む）・カード・氏名・理由・コメントを一切表示しない。成果物詳細の非公開状態を再利用する制作初期案とし、具体的なURLや不正パラメータ時の応答はRails設計で確定する。
- レビュー結果の閲覧に期限判定を追加しない。登録可否の期限と閲覧認可は別。
- 履歴上のReviewは現在のReviewer割り当てだけで絞り込まない。閲覧者が認可されていれば、過去に担当していた人の提出済みレビューも表示する。

## 3. 役割の表示・並び順

本人確認済み: R1とR2以降でApproverは変更されない前提とする。ApproverのReviewを先頭、次にReviewerのReviewを提出日時（reviews.created_at）昇順で並べる。同時刻は reviews.id 昇順を制作・実装設計の初期案とする。判定結果で並べ替えない。Approverが未提出ならReviewerから表示する。過去ラウンドも同じ並び。

Reviewにはrole列がなく、ArtifactReviewerが現行の役割を持つ。Approver固定前提が成立する場合は、レビューのuser_idが成果物の固定ApproverのIDと一致するかで判定でき、それ以外の提出者はReviewerとして表示できる。元Reviewerもカード対象に含む。現在の担当者一覧との一致をReviewer表示の要件にしない。

**現行コードとの差・要確認:** Artifact#editable? はrevision_requiredも許可し、ArtifactsController#update はapprover_idとreviewer_idsを受け取り、Artifact#replace_review_members! で担当割り当てを再登録する。現行機能仕様の更新条件にもApprover固定の強制規則はない。したがってラウンド間のApprover固定は現行実装では保証されていない。Figmaは本人が示した固定前提で制作する。初回提出後のApprover変更を禁止する機能にするか、運用前提にするか、サーバー側の強制・既存データの確認方法は別途承認のうえ実装設計する。本PRでは更新機能を変更しない。役割の履歴を持たないデータについて、固定前提が破られた場合は当時の役割を現在の割り当てだけから復元できない。変更履歴を捏造せず、実装前に整合を確認する。

## 4. 共通レイアウト・制作初期値

既存ダッシュボードと成果物詳細・レビュー登録の共通仕様に準拠。新しい画面背景・共通部品を重複作成しない。

| 要素 | 寸法・設定 |
| --- | --- |
| 基準フレーム | 1440×900px、背景 #FAF9F5 |
| Header | x16 / y8、1408×56px、既存黒枠を維持 |
| Sidebar | x0 / y72、232×828px（基準） |
| Main Content | x240 / y72、1200×828px（基準）、縦Auto Layout |
| 内側余白 | 左右32px・上下24px、縦gap16px |
| 有効幅 | 1136px、カード全幅1カラム |
| カード | #FFFFFF、#292929 2px内側枠、角丸12px、padding16px、縦gap16px |
| 内部罫線 | #E1E1E1 1px |
| 文字 | Noto Sans JP、#292929、ページタイトル28px/700、見出し20px/700、本文14px/400、項目名14px/500 |
| 行高 | 見出し1.2倍、本文・長文22px（初期値）、補助情報12px/18px、#666666 |
| ボタン | 共通Primary/Secondary、高さ40px、横Hug、左右padding16、角丸8、枠1.5px、14px/500 |

Main Contentの並び（上から）:
1. 共通Flash（発生時のみ。レビュー登録成功時は「レビューを提出しました」）
2. 「← 成果物詳細へ戻る」リンク（下線または明瞭なリンク表現）
3. ページタイトル（現在のレビュー詳細／レビュー詳細／過去のレビュー履歴）
4. 成果物名とラウンド（R1等）。過去画面は現在ラウンドと閲覧中ラウンドを区別する。
5. 過去画面のみラウンド切替行
6. 全件画面のみレビュー結果集計（公開済み・1件以上の場合）
7. レビューカード一覧または個別1件（空・非公開時は状態メッセージ）
8. 個別画面のみ全件へのリンクボタン（右寄せ）

Sidebar選択状態は成果物詳細の実際の遷移元を優先する。役割で推測して変更しない。遷移元情報の保持はRails設計で検討。戻り先リンクはいずれも対象成果物詳細を基本にする。過去履歴を別タブで開いた場合も元の入力フォームを保持する。ID、レビュー条件・添付ファイルの再掲、未提出者、編集操作は置かない。

## 5. Review Card（共通部品）

上からヘッダー・区切り線・判定結果・条件付き理由・コメント。全件画面・個別画面・過去履歴で同一部品を利用する。

| 領域 | Auto Layout / 内容 |
| --- | --- |
| 外枠 | 縦、幅Fill、高さHug、padding16、gap16 |
| ヘッダー | 横、幅Fill、高さHug、左右両端配置、gap8。左=役割バッジ・氏名・本人ラベル（該当時）、右=提出日時 |
| 役割バッジ | 横Hug、高さ24px、角丸6px、左右8px、12px/500、Reviewer #B9E5F4、Approver #F6C58E、文字 #292929 |
| 氏名 | 14px/500、長い名前は折り返し。全件画面は個別詳細リンク（下線）、個別では通常文字 |
| 本人ラベル | 「あなたのレビュー」12px、#666666（対象review.user_idが本人のとき） |
| 提出日時 | reviews.created_at、YYYY/MM/DD HH:mm（制作例: 2026/12/25 14:30）、12px/400、#666666。タイムゾーンはアプリ設定に従う |
| 区切り線 | 幅Fill、1px #E1E1E1 |
| 判定行 | 横、幅Fill、高さHug、gap12、中央揃え。項目名「判定結果」とResult Badge |
| Result Badge | 横Hug（基準min幅120px、必要なら拡張）、高さ32px、左右12px、角丸8px、14px/500・中央配置 |
| 理由領域 | 縦、幅Fill、高さHug、gap8。「違和感の理由」14px/500。理由リスト背景 #FAF9F5、padding12、角丸8、縦gap8 |
| 理由行 | 横、幅Fill、高さHug、gap8、静的な16pxチェックアイコン＋14px本文、複数行は上揃え |
| コメント領域 | 縦、幅Fill、高さHug、gap4。「コメント」14px/500、本文14px/22px。改行保持・折り返し |

| 判定 | 表示 | 背景 |
| --- | --- | --- |
| ok | OK | #DDEEE2 |
| uneasy | 違和感あり | #FFF0C5 |
| ng | NG | #F9D8D5 |

Result Badgeの文字は#292929。登録画面の判定カードと色は共通だが、ここでは閲覧専用であり、選択枠・radio・hoverによる選択表現は付けない。理由行のチェックも選択操作ではない。OKの場合は理由領域を非表示にし、違和感あり・NGは保存済みの理由だけを登録画面と同じ日本語ラベル（5種類）で示す。理由はenum定義順を制作初期案とする。コメントが空白・未入力の場合は「コメントはありません。」を#666666で表示。
既存コードでは違和感あり・NGで理由なしの保存が可能なため、既存データを表示する場合は「違和感の理由は登録されていません。」と表示する初期案（理由を推測したり、カードを隠したりしない）。新規登録で理由1件以上必須にする承認済み仕様と区別する。

## 6. 集計・ラウンド切替・空状態

### Review Result Summary
[成果物詳細の集計](artifact_detail.md#現在のレビュー結果第3段全幅) と同じ部品。幅Fill、高さHug、外枠は共通カード。見出し20px/700（現在画面「現在のレビュー結果」、過去画面「R2のレビュー結果」等）。対象ラウンドを明示する。
- 集計行は横Auto Layout、gap12、等幅Fill×3、各小カード縦中央揃え、padding12、gap4、角丸8px。判定の背景色は上記と同じ、結果名14px/500、件数28px/700、単位「件」14px。1件以上の公開レビューがあるときに3種類すべての件数を表示し、該当なしは0件。
- 集計は選択・絞り込みボタンではない。表示カードの件数と一致し、承認結果や状態遷移を決定する表示ではない。
- 集計対象が0件なら成果物詳細と同じ空状態「まだレビューはありません。」を表示し、3つの数値は出さない。非公開時は空状態と区別し、鍵アイコン＋「自分のレビュー提出後に公開されます。」（集計・カードなし）。
- 過去履歴0件は「表示できる過去のレビューはありません。」を制作初期案とする。R1には通常の履歴導線を出さない。選択ラウンドに記録がない場合は空状態とし、別ラウンドの結果を混ぜない。

### ラウンド切替
[list_screens.md](list_screens.md) の完了済み一覧の絞り込みボタンを再利用する。過去履歴だけに配置し、現在ラウンドより前のラウンドを降順（R3ならR2、R1）で表示する。初期選択は直前ラウンド。単一選択で集計・カード・対象ラウンド表示を同時に切り替える。個別の過去レビューから戻るときは、そのレビューのラウンドを選択した履歴へ移動する初期案。現在ラウンドはタブに含めない。
- 横Auto Layout、幅Fill、gap8、左揃え、各ボタン横Hug、高さ40px、左右16px、角丸8、#292929 1.5px枠、14px/500。
- 選択中 #F8D86A、未選択 #FFFFFF、文字 #292929。多ラウンドは折り返し（複数行、gap8）を初期案とし、切り詰めない。色以外にも選択状態を識別できる枠/文字の視覚差と実装の現在選択属性を用意する。操作はキーボードで可能にする。

### 個別詳細からの全件導線
対象が現在のラウンドなら共通Primary「現在のレビューをすべて見る」。過去ラウンドなら「このラウンドのレビューをすべて見る」（表示対象に合わせる制作初期案）。右揃え、幅Hug、高さ40px。リンク先にも同じ認可を適用する。自分以外のレビューでも閲覧できる同一ラウンドの全件へ戻れる。非公開の現在ラウンドへの導線は設けない。

## 7. Figmaの制作設定

対象: [Prejudge - Version 1](https://www.figma.com/design/YX83IQ7uG6sdD8fwuw0wpw/Prejudge---Version-1)、fileKey YX83IQ7uG6sdD8fwuw0wpw。Dashboard - Default (2:3) を複製し、Header (2:5)、Sidebar (2:6)、Main Content (2:7)、Sidebar Nav (40:243)、User Menu (40:269)、New Artifact Button (40:279) を参照。Header・Sidebarは既存記録上単体のマスターではない。Componentsページ (28:51) に必要な新規部品のみまとめる。Node IDは既存記録値、新規フレームのIDは未取得。

### Auto Layout階層
- Main Content：縦、幅1200 Fixed（基準）、左右32/上下24 padding、gap16、高さは内容に応じ拡張。
- ページヘッダー：縦、Width Fill、Height Hug、gap8。長い成果物名は折り返し。
- 集計／レビュー一覧／個別詳細：縦、Width Fill、Height Hug、gap16。カードの幅1136（基準）、固定高さなし。
- ヘッダー行は左右両端に配置し、氏名が長い場合は日時を下段へ折り返す初期案。役割バッジや日時の文字を縮小しない。理由・コメントはテキスト幅Fill、高さAuto、行数制限・省略なし。
- 900pxを超えるものはフレームを縦に延ばすかスクロールの見本で全文を確認する。狭幅画面の切替幅はRails設計に残す。

### 部品とVariants / Properties（初期命名）
| 部品 | 状態・プロパティ |
| --- | --- |
| Review Card | Result=OK/Uneasy/NG、Role=Reviewer/Approver（ネストしたBadge）、Self=True/False、Name/SubmittedAt/Comment=Text、HasComment=True/False。理由行はネストして必要数を配置、OKは理由非表示 |
| Role Badge | Role=Reviewer/Approver（成果物詳細の共通コンポーネントを再利用） |
| Review Result Badge | Result=OK/Uneasy/NG、表示専用 |
| Review Issue Display Row | Label=Text、表示専用。登録画面の選択行とは別 |
| Review Result Summary | 対象ラウンドと3件数をTextプロパティ、成果物詳細と共通化。状態は下記と分離 |
| Review Visibility State | State=Empty/Locked、適切なアイコンと説明、Emptyの文言変更可 |
| Filter Tab | Selected=True/False、Label=Text、Hover/Focusは既存部品に準拠（一覧から再利用） |
| Button / Flash | 成果物詳細・登録画面の既存共通部品を利用 |

全組合せを独立Variantにせず、Text・Boolean・ネスト部品を使う。理由なし既存データの例・長文・空コメント・本人マークの有無は部品の状態サンプルで確認する。Variables/Stylesが既に存在すれば適切な既存定義を参照し、なければ共通色を制作時に整理する。実測トークンへの未制作値の混入を避ける。

### 代表フレーム（制作初期案：6画面＋状態部品）
| フレーム名 | 検収対象 |
| --- | --- |
| Review Detail - Current Partial | R1、Creator、Approverの違和感ありとReviewerのOKが提出済み（他Reviewer未提出）。集計1/1/0、未提出者非表示 |
| Review Detail - Current Empty | R2再提出直後、Creator、現在0件。過去レビューを集計しない |
| Review Detail - Individual Success | R2、Reviewer本人のOK、コメントなし、Success Flash、集計なし、全件への導線 |
| Review Detail - Individual NG | R2、Approver本人、NG、理由複数と長文、集計なし |
| Review Detail - History R2 | 現在R3、R2選択、Approverの違和感あり・ReviewerのOKを表示。現在ラウンドの本人が未提出でも閲覧可 |
| Review Detail - History R1 | 同じR3のR1選択、ApproverのNGとReviewerのOKなど、R1だけに切替 |

架空データで同一成果物・同一Approverを用意する。History R1/R2は各ラウンドが完了し、ApproverがNGまたは違和感ありのため再提出済みという整合したデータとする。ReviewerのNGはサンプルに使用しない。修正が必要・完了の現在ラウンド、Approver未提出、Reviewer 0名、元Reviewerの履歴、非公開Locked、過去0件、理由なし既存データ、大きい件数、長い名前・コメント・全5理由、フォーカス等は既存6フレームまたは状態コンポーネントの組み合わせで検証する。

## 8. 制作再開・検収

- AGENTS.md のMCP利用ルールに従い、既存部品の確認と制作処理・品質検査をまとめる。先に成果物詳細・登録・一覧の共通部品が制作済みか確認し、なければ承認済み仕様に合う共通定義を作る。
- 既存フレームを複製→共通部品確認→新規部品→基準画面→代表状態→R1/R2切替、個別から全件へのPrototype→一括検収の順。現行ダッシュボード等の見た目を意図なく変更しない。
- 検収: 1440px基準の位置・幅・余白・揃え、1カラム、はみ出し/折り返し/全文、全カードでの役割・判定色、判定/選択を色だけに依存しないこと、フォーカス、役割・ラウンドのサンプル整合、空と非公開の区別、集計と表示件数、Flash、リンク遷移。Prototypeで認可が保証されるわけではないのでRails側でテストする。
- 新規Node ID・スクリーンショット・Figma実測値・未検証項目を制作後に記録し、本人の最終承認を得る。MCP上限到達時は停止し、完了/未完了を報告する。

## 9. 現行コード照合・Rails実装引き継ぎ（未実装）

| 確認箇所 | 現行 | 対応方針 |
| --- | --- | --- |
| [Artifact Model](../../app/models/artifact.rb) | viewable_by? / viewable_reviews、current_round_reviews、再提出時round増加 | 公開条件・状態遷移維持。対象ラウンドで絞り込む |
| [ReviewsController](../../app/controllers/reviews_controller.rb) | indexは公開済み全ラウンドをround, created_at, id昇順でgroup_by。showは認可済み集合からfind。成功時個別へredirect | indexで現在/過去の表示範囲を分離し、Approver優先、集計。showのfindとredirectを維持 |
| [index](../../app/views/reviews/index.html.erb) / [show](../../app/views/reviews/show.html.erb) | 一覧はラウンドごとの表（氏名リンク、判定、コメント）、個別は理由とコメント | 共通Review Card、集計・切替、戻る導線、役割/日時/本人表示を追加 |
| [Review](../../app/models/review.rb) / [ReviewIssue](../../app/models/review_issue.rb) | Reviewにround/result/comment/user/created_at、ReviewIssueにissue_type。OKの理由不可、最低1件必須は未実装 | 既存enum、日本語ラベル、保存仕様を維持。既存の理由なしデータも表示 |
| [ArtifactReviewer](../../app/models/artifact_reviewer.rb) / [schema](../../db/schema.rb) | 役割は現在の担当割り当てのみ、Reviewにroleなし | Approverについては第3節。履歴用ModelやDB変更を前提にしない |
| [ArtifactsController](../../app/controllers/artifacts_controller.rb) / [詳細View](../../app/views/artifacts/show.html.erb) | すべての公開ラウンドを集計表示、下書き以外で一覧リンク | 成果物詳細の承認済み仕様に従い、現在集計と過去導線を分離 |
| [routes](../../config/routes.rb) / [ja.yml](../../config/locales/ja.yml) | nested reviews index/show/new/create。結果ラベルは既に「違和感あり」 | 既存Action活用を優先。現在/過去のURL切替・日付・導線文言を実装設計で整理 |

実装候補: 認可済みRelationを出発点とし、現在/過去の明示的な絞り込み、集計とカードを同じ集合から生成する。includes(:user, :review_issues) 等でN+1を避ける。役割判定用Approver IDは1回取得し、カードごとの問い合わせを避ける。既存index利用・GETクエリパラメータでラウンド切替可能か検討。URL値をそのまま信用せず正の整数・過去範囲等を確認する。無効URLの具体応答は実装設計で決定。Viewは共通Partialで表示、CSS Flex/Gridを用いる。新規フレームワークは不要。

学習価値の高い設計はミナさんが担当候補: 認可済みRelationから現在/過去へ絞り込む責務、Approver優先の並び順、集計と取得対象の一致、N+1対策、URLパラメータの検証。方針確定後、反復的なERB/CSS・Partial・i18n・テストはCodexに委任する。

既存 [ReviewsControllerテスト](../../test/controllers/reviews_controller_test.rb) には閲覧認可、現在提出後の公開、再提出後の過去のみ公開、0件、別ArtifactのReview ID拒否がある。維持したうえで、画面/取得範囲を分ける際に以下を追加・更新する。
- Creatorへの即時公開、Reviewer/Approverの未提出時は現在の集計・内容・直接URLを非公開、提出後の公開、認可外・他Artifactを拒否。
- R1履歴リンクなし、R2以降の過去別タブ、R3のR2/R1切替（現在を混ぜない）、修正が必要の現在ラウンド、再提出直後の0件、完了の最終ラウンド。
- 提出済みだけを表示、Approver先頭、Reviewer提出日時順・同時刻、Approver自身が未提出のケース、担当変更前のReviewerの記録は認可済み閲覧者に表示。
- 結果別件数とカード一致、非公開と0件の区別、OK理由非表示、違和感あり・NG複数理由、既存理由なし、コメント空/長文、本人表示、個別画面集計なし、現在/過去の個別から全件へ遷移。登録成功Flash・既存redirectを維持。
- Approver固定をサーバー側で強制するかの承認後、必要な更新/R1-R2のテストを設計する。

今回は仕様書のみ。Railsコード・DB・Figmaは変更しておらず、テスト実行も未実施。
