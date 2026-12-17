# 展覧手帖 — Muse 引き継ぎガイド

確認日：2026-12-17（JST）／確認時点の main: `e8f4e2d601f79fd5a9ae11fc9641f183bc9a2cf7`

この文書は保守担当が変わっても現行の公開先・利用者データ・自動更新を維持するための入口です。詳細な障害履歴・運用手順は既存の [MAINTENANCE.md](./MAINTENANCE.md) を参照してください。

## 1. 構成と公開先

- リポジトリ：[yuko0405salut-code/tenran-techo](https://github.com/yuko0405salut-code/tenran-techo)（公開、main）
- 公開サイト：[展覧手帖](https://yuko0405salut-code.github.io/tenran-techo/)
- GitHub Pages の静的サイト。現行の収集処理は Python 標準ライブラリのみで、外部の有料 API キーや ChatGPT サービスを直接呼び出さない。ビルド用フレームワークや独自バックエンドはない。
- `index.html`：画面とダイアログ。現在読み込む JS は `data.js` と `app-backup-v3.js`。
- `style.css`：デザイン・レスポンシブ表示。
- `app-backup-v3.js`：**現行本体**。一覧、検索、会期・地域フィルター、詳細、カレンダー、手入力、お気に入り、鑑賞記録、写真、バックアップ、対応展示の公式 Instagram 埋め込み。
- `app.js`：現行 HTML では読み込まれない旧版。現行本体と取り違えない。
- `data.js`：`window.EXHIBITIONS`（展覧会配列）、`window.COLLECTION_STATUS`（最終取得処理と施設別結果・料金取得状況）。自動更新対象。
- `collect.py`：公式サイトを取得し、会期・リンク・料金を検証、既存のカタログを更新。
- `.github/workflows/update.yml`：収集、保存、Pages デプロイ。
- `museum-cover.jpg`、`apple-touch-icon.png` など：既存の画像・アイコン。

## 2. 自動更新・公開手順

[Update official exhibitions](https://github.com/yuko0405salut-code/tenran-techo/actions/workflows/update.yml) が cron `17 21 * * *`（UTC）で毎朝 6:17 JST 以降に実行される。手動の Run workflow（workflow_dispatch）と main の update.yml 変更でも実行する。通常の data.js や文書のコミットはこの push トリガーの対象外。

1. checkout@v4、setup-python@v5（Python 3.12）、`python collect.py`。
2. data.js の差分だけを github-actions[bot] が main にコミット／push。
3. index.html、style.css、data.js、app-backup-v3.js、既存の対象画像を _site にコピー。
4. upload-pages-artifact@v3 → GitHub API で github-pages artifact が 1 件見えるまで最大 12 回・5 秒間隔で待機 → deploy-pages@v4。
5. [Actions](https://github.com/yuko0405salut-code/tenran-techo/actions) と公開ページのフッターで更新結果を確認する。

GitHub 標準の pages build and deployment の実行履歴もある。Settings の Pages Source 設定そのものは今回再確認できていないので、変更しない。2026-12-16 21:09 JST の [収集・公開実行](https://github.com/yuko0405salut-code/tenran-techo/actions/runs/49793160861) は成功、21:20 JST の [標準 Pages 実行](https://github.com/yuko0405salut-code/tenran-techo/actions/runs/49795019221) も成功。最終収集記録は 21:09:34 JST。過去の deploy-pages の artifact 0 件エラーは待機処理追加（924489a）で対応済み。障害時は古い run の無条件再実行より最新 main から原因を確認し、必要なら手動で Run workflow。

## 3. 収集対象と兵庫県立美術館の 503

自動取得：兵庫県立美術館、大阪中之島美術館、京都国立博物館、神戸市立博物館、アサヒグループ大山崎山荘美術館。京都市京セラ美術館・国立西洋美術館は手動確認分。

- 2026-12-16 の data.js の実績は兵庫県立美術館 HTTP 503、他4館は取得成功（順に大阪6、京都国立27、大山崎3、神戸1件）。件数は検出数であり新規掲載件数ではない。料金取得は成功8・確認できず3・失敗0。
- HTTP 503 は取得元の応答エラー。原因は未確定で、展覧手帖自体の公開障害とは区別する。
- collect.py は施設ごとの例外、0件、解析失敗ではその施設の既存掲載を削除せず COLLECTION_STATUS に失敗を記録。ほかの施設の取得を続ける。全施設が失敗した場合は非ゼロ終了（ローカルの data.js は書き換えるが Actions のコミット・公開には進まない）。料金の取得状況は別に更新される場合がある。
- 503 を成功と偽装したり、空配列で上書きしたりしない。公式サイトの復旧を待つ。必要なら担当者が公式情報で確認した会期・URLのみ手動補正し、既存IDを保つ。大量の再試行・アクセス制限回避はしない。
- 入場料は公式の一般・当日料金欄から確認できた場合のみ採用し、不明と失敗を区別する。推測は禁止。

## 4. 無断変更してはいけないもの

- 所有者・リポジトリ名・main・公開URL・Pages設定、Actions 権限（contents: write / actions: read / pages: write / id-token: write）、定期実行・concurrency・artifact 待機など。
- 展覧会ID（お気に入り・記録・写真の対応付け）。終了した掲載を一括削除しない。collector は名称等で照合し、既存 ID を維持する設計。名称変更などでは重複・記録の孤立がないか確認。
- IndexedDB の DB名 tenran-techo、version 1、store notebook、key state。旧 localStorage キー tenran-techo-v1、バックアップ format tenran-techo / version 4、favorites / records / photos / custom の互換性・検証およびマージ動作。
- 利用者が保存した写真や鑑賞記録は端末・ブラウザ内に保存。変更前は当該ブラウザで「手帖を書き出す」を案内する。公開リポジトリへ実データ、個人情報、APIキー、トークン、バックアップを登録しない。
- デザイン・表紙画像・既存機能はユーザーの依頼なく変更しない。旧 app.js に差し替えない。

## 5. 保守手順と ChatGPT 課金終了後の維持条件

- 所有権は現在の所有者に残す。MuseのGitHubアカウントに対象リポジトリへの書き込み権限を与えるには、所有者が Collaborators で招待 → Muse 側で受諾。利用する GitHub App/連携にも当該リポジトリの Contents 書き込み権限が必要な場合がある。
- 受諾後の実証は Muse 自身の接続で、一時作業ブランチに小さな文書変更をコミットし push する。main や公開設定には触れない。成功した commit URL を報告。403 の場合はアカウントの受諾状況、接続先・権限・インストール対象・ブランチ保護を確認する。必要に応じテスト枝を整理。
- 本番修正は最新 main を取り込み、作業ブランチで小さく変更し差分を確認する。強制 push はしない。
- ローカル検証はコピー上で `python -m py_compile collect.py`、`node --check app-backup-v3.js`（Node がある場合）、`python -m http.server 8000`。collect.py の実行は data.js を上書きし公式サイトへアクセスするため、必要時のみコピーで実施。
- 公開後は Actions、最終取得時刻、施設別結果、一覧・検索・フィルター・詳細、テストデータで記録・写真・書き出し・読み込みを確認する。本番の実データを消さない。
- 現行コード・ワークフローは ChatGPT の契約に依存していない。GitHub アカウント、リポジトリ、Pages 公開、Actions 定期実行・権限、公式情報の取得可能性が維持されている限り、GPT の有料契約を終了しても自動更新・公開は継続できる。GitHub 側の利用条件・実行停止やポリシー変更、長期間の未更新、外部サイトの仕様変更には注意し、定期的に Actions と公開サイトを点検する。
- 招待・書き込みテストの完了は実際の権限と結果で判断する。本書の存在だけでは権限付与は完了していない。

詳細：[MAINTENANCE.md](./MAINTENANCE.md)。今回の引き継ぎ文書追加は本体コードや公開設定の変更を伴わない。
