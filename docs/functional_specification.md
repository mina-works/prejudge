# Artifact 機能仕様

本書は成果物とレビューの既存仕様、およびVersion 1のレビュー期限の要件を扱う。画面構成と担当別一覧は [画面構成・一覧機能仕様](navigation_specification.md) を参照する。

## 閲覧認可

- 成果物詳細とレビュー履歴は、ログイン済みの閲覧可能なユーザーに公開する。`draft` はCreatorのみ、その他の状態はCreator・現在のReviewer・現在のApproverが閲覧できる。
- 担当者の認可は現在の担当割り当てで判定する。担当が変更された場合、外れた担当者は過去のレビューを提出していても、その履歴を根拠に閲覧権限を得ない。
- 成果物詳細のレビュー集計、レビュー一覧・詳細には共通の公開条件を適用する。Creatorは他の担当者の提出直後からそのレビューを確認できる。現在のReviewer・Approverは、過去ラウンドを閲覧でき、現在ラウンドは本人のレビュー提出が成功してから閲覧できる。閲覧可能な成果物の中で、公開前のレビュー詳細URLを直接指定した場合は404を返す。
- 成果物の詳細を閲覧できない場合は既存の成果物一覧へ遷移する。下書きの詳細にはレビュー履歴へのリンクを表示しない。

---

## 作成
### 実行できるUser
- ログイン済みUser

### 実行条件
- title 必須
- review_deadline 必須。過去の期限は指定できない
- approver 必須
- ReviewerとApproverには、同じユーザーを選択できない
- CreatorはReviewer・Approverになれない
- ReviewCondition 必須
  - purpose 必須
  - target 必須
  - tone 必須

### 成功時
- Artifactが保存される
- Artifactにapprover・reviewerとして選択したUserを保存できる
- ArtifactにReviewConditionが保存される
- 成果物が作成された旨のflashメッセージが表示される
- Artifact詳細ページに遷移する
- ステータスがdraftになる

### 失敗時
#### ログインUser + 実行条件が満たされていない
→ バリデーションによる更新失敗
- 入力内容に応じたエラーメッセージが表示される
- Artifact作成画面が表示される

#### 未ログイン
→ 認証によるアクセス拒否
- ログイン画面へ遷移する
- ログインが必要である旨のエラーメッセージが表示される

---
## 更新
### 実行できるUser
- ArtifactのCreator

### 実行できる状態
- draft
- revision_required

### 実行条件
- 作成時と同じ

### 成功時
- Artifactが編集した内容で保存される
- approver・reviewerとして選択したUserを保存できる
- 成果物が更新された旨のflashメッセージが表示される
- Artifact詳細ページに遷移する

### 失敗時
#### Creator + draft + 実行条件が満たされていない
→ バリデーションによる更新失敗
- 入力内容に応じたエラーメッセージが表示される
- Artifact編集画面が表示される
- 422 Unprocessable Entity

#### Creator以外 + 編集可能状態
- draft
- revision_required

→ 認可による操作拒否
- Creatorだけが編集・更新できるエラーメッセージが表示される
- 既存の成果物一覧画面へ遷移する

#### Creator + 編集不可状態
- pending_review
- reviewing
- reviewed

→ 状態による操作拒否
- 編集できないエラーメッセージが表示される
- Artifact詳細画面が表示される

---
## 提出
### 実行できるUser
- ArtifactのCreator

### 実行できる状態
- draft

### 実行条件
- ファイルが添付されている
- ReviewConditionが登録されている
- ReviewConditionのpurpose・target・toneが有効

### 成功時
- 成果物が提出された旨のflashメッセージが表示される
- Artifact詳細ページに遷移する
- ステータスがpending_reviewになる

### 失敗時
#### Creator + draft + ファイル添付なし
→ バリデーションによる更新失敗
- ファイルが添付されていないエラーメッセージが表示される
- 成果物詳細画面が表示される

#### Creator以外 + draft
→ 認可による操作拒否
- Creatorだけが提出できるエラーメッセージが表示される
- 既存の成果物一覧画面へ遷移する

#### Creator + 提出不可状態
- pending_review
- reviewing
- revision_required
- reviewed

→ 状態による操作拒否
- 現在の状態ではArtifactを提出できない旨のエラーメッセージが表示される
- Artifact詳細画面が表示される

---
## 再提出
### 実行できるUser
- ArtifactのCreator

### 実行できる状態
- revision_required

### 実行条件
- ファイルが添付されている
- ReviewConditionが登録されている
- ReviewConditionのpurpose・target・toneが有効

### 成功時
- 成果物が再提出された旨のflashメッセージが表示される
- Artifact詳細ページに遷移する
- ステータスがpending_reviewになる
- roundが1増える

### 失敗時
#### Creator + revision_required + 実行条件が満たされていない
→ バリデーションによる再提出失敗
- 入力内容に応じたエラーメッセージが表示される
- Artifact詳細画面が表示される

#### Creator以外 + revision_required
→ 認可による操作拒否
- Creatorだけが再提出できるエラーメッセージが表示される
- 既存の成果物一覧画面へ遷移する

#### Creator + 再提出不可状態
- draft
- pending_review
- reviewing
- reviewed

→ 状態による操作拒否
- 現在の状態ではArtifactを再提出できない旨のエラーメッセージが表示される
- Artifact詳細画面が表示される

---
## 削除
### 実行できるUser
- ArtifactのCreator

### 実行できる状態
- draft

### 成功時
- 成果物が削除された旨のflashメッセージが表示される
- Artifact一覧ページに遷移する
- リダイレクト時のHTTPステータスコードとして 303 See Other を返す

### 失敗時
#### Creator以外 + draft
→ 認可による操作拒否
- Creatorだけが削除できるエラーメッセージが表示される
- 既存の成果物一覧画面へ遷移する

#### Creator + 削除不可状態
- pending_review
- reviewing
- revision_required
- reviewed

→ 状態による操作拒否
- 現在の状態ではArtifactを削除できない旨のエラーメッセージが表示される
- Artifact詳細画面が表示される
- リダイレクト時のHTTPステータスコードとして 303 See Other を返す

---
## 操作権限・状態一覧

| 操作 | User | draft | pending_review | reviewing | revision_required | reviewed |
| --- | --- | --- | --- | --- | --- | --- |
| 編集 | Creator | ○ | × | × | ○ | × |
| 提出 | Creator | ○ | × | × | × | × |
| 再提出 | Creator | × | × | × | ○ | × |
| 削除 | Creator | ○ | × | × | × | × |
| 編集 | Reviewer・Approver | × | × | × | × | × |
| 提出 | Reviewer・Approver | × | × | × | × | × |
| 再提出 | Reviewer・Approver | × | × | × | × | × |
| 削除 | Reviewer・Approver | × | × | × | × | × |

Artifact作成
→ ログイン済みUserなら可能
→ 作成後はdraft

---
## Review

### Review作成可能なUser
- Reviewerとして選択されたUser
- Approverとして選択されたUser

### Review作成不可のUser
- Creator
- Reviewer・Approverどちらにも選択されていないUser

### Reviewの登録条件

- `pending_review` または `reviewing` の成果物が対象。成果物・担当者・ラウンドの組み合わせごとに1件登録できる。
- 登録時に成果物の現在ラウンドを記録する。過去ラウンドの提出状況は、現在ラウンドの登録可否に影響しない。
- 結果は必須。Reviewerは `ok` または `uneasy`、Approverは `ok`、`uneasy`、`ng` から選ぶ。
- 表示ラベルは全画面で `ok` =「OK」、`uneasy` =「違和感あり」、`ng` =「NG」とする。enumの値は変更しない。
- `uneasy` または `ng` の場合は、既存のReviewIssueの選択肢から1項目以上を登録することが必須。複数選択可。空の値は件数に含めない。
- `ok` の場合はReviewIssueを登録できない。コメントはすべての結果で任意とする。
- ReviewとReviewIssueは既存のトランザクション内で保存する。登録条件を満たさない場合はReview・ReviewIssue・Artifactの状態変更を確定しない。
- 期限の扱いは [レビュー期限](#レビュー期限) を参照する。

### Review登録の成功・失敗

- 成功時は本人のReview詳細画面に遷移し、レビューを提出した旨のFlashを表示する。提出後の編集・取消は提供しない。
- 入力不備で保存できなかった場合は登録画面を422で再表示し、結果・有効な理由選択・コメントを保持してエラーを表示する。
- 認証・認可による操作拒否は既存の遷移を維持する。登録条件はUIだけでなくサーバー側でも強制する。

**現行実装との差（2026-12-28）:** [Review](../app/models/review.rb) と [ReviewIssue](../app/models/review_issue.rb) では結果必須・ReviewerのNG禁止・OKのReviewIssue禁止・トランザクション保存は実装済みだが、違和感あり・NGのReviewIssue最低1件必須は未実装。入力保持・エラー表示も新画面で対応する。画面の表示・操作は [レビュー登録画面](navigation_specification.md#レビュー登録画面) を参照する。

### Review作成後の状態遷移

#### 最初のReviewが作成された場合
- pending_review → reviewing

#### 現在ラウンドでReviewer全員とApproverのReviewが完了した場合
- Approverがok → reviewed
- Approverがuneasyまたはng → revision_required

最終状態への遷移には全員の提出が必要。Approverが先に提出しても、割り当てられたReviewerの提出を待つ。Reviewerの結果の種類は最終状態に影響しない。

[状態遷移図](state_diagram.drawio.png)と[補足図](read_me.drawio.png)は参考資料。図の「提出」は作成後の下書きに対する提出操作に対応する。また、最終状態を決めるのはApproverの結果であり、実際に最終状態へ遷移するのは現在ラウンドの最後の担当者が提出したときとなる。

## レビュー期限

**Version 1の要件**として、レビュー期限を過ぎた成果物へのレビュー登録を禁止する。期限延長や遅延履歴の管理は [Version 2以降](navigation_specification.md#version-2以降に延期する機能) を参照する。

**現行実装との差**として、[Artifact](../app/models/artifact.rb)には成果物保存時の期限バリデーションがある。[Review](../app/models/review.rb)および[ReviewsController](../app/controllers/reviews_controller.rb)には期限を直接確認する処理がない。レビュー登録時に成果物の状態が変わる場合は成果物保存時に期限が検証されるが、状態を更新しない場合には同じ検証を通らない。Version 1の実装設計では、状態遷移の有無にかかわらずレビュー登録を拒否できるようにする。

---
## ReviewCondition

### 設定するUser
- ArtifactのCreator

### 登録タイミング
- Artifact作成時に登録する

### 必須項目
- purpose
- target
- tone

### Artifactとの関係
- 1つのArtifactにつき1つのReviewConditionを持つ

### 表示
- Artifact詳細画面に表示する
- Creator・Reviewer・Approverがレビュー条件を確認するために使用する

### ステータスごとのReviewConditionの変更可否

#### draft
変更できる

#### pending_review
変更できない

#### reviewing
変更できない

#### revision_required
変更できる

#### reviewed
変更できない
