# 展覧手帖 — 保守・引き継ぎメモ

最終確認：2026-12-16（JST）

## 1. 基本情報
- リポジトリ：`yuko0405salut-code/tenran-techo`（公開、main ブランチ）
- 公開先：[展覧手帖](https://yuko0405salut-code.github.io/tenran-techo/)
- GitHub Pages 上の静的サイト。サーバー側のアプリやデータベース、外部の有料 API キーは、現在のコード構成では不要。
- 公開 URL とリポジトリ所有者は維持する。移管、公開設定変更、権限の拡大は別途所有者と相談する。

## 2. ファイル構成
| ファイル | 役割 |
| --- | --- |
| index.html | 画面・ダイアログ・読み込み。現行 JS は app-backup-v3.js |
| style.css | デザイン、レスポンシブ表示 |
| app-backup-v3.js | 検索・絞り込み・詳細・手入力・お気に入り・鑑賞記録・写真・バックアップ・カレンダー |
| app.js | 旧版とみられる JS。現行 index.html は読み込まない。無断削除・差し替え禁止 |
| data.js | window.EXHIBITIONS（展覧会情報）と window.COLLECTION_STATUS（取得結果） |
| collect.py | Python 標準ライブラリで公式サイトを取得し data.js を更新 |
| .github/workflows/update.yml | 定期収集、コミット、Pages 公開処理 |
| museum-cover.jpg / apple-touch-icon.png | 表紙・ホーム画面のアイコン |

## 3. 自動更新と公開
- Actions → [Update official exhibitions](https://github.com/yuko0405salut-code/tenran-techo/actions/workflows/update.yml)。
- cron は `17 21 * * *`（UTC）＝翌日 JST 06:17。GitHub の実行待ちで遅れることがある。
- workflow_dispatch で手動実行可能。main の update.yml に変更をコミットした場合も自動で検証実行する（data.js の更新コミットで再帰起動しない）。
- Python 3.12 で `python collect.py` を実行。差分がある場合だけ data.js を bot が main にコミット・push。
- Prepare website が index.html / style.css / data.js / app-backup-v3.js と既存画像を _site にコピー。
- upload-pages-artifact@v3 → Wait for Pages artifact metadata（最大12回、5秒間隔。GitHub API から github-pages 成果物が1件見えるまで待機）→ deploy-pages@v4。
- 2026-12-16 時点では、main 更新に伴う別の GitHub 標準の pages build and deployment も成功している。Pages の公開方式・Source は独断で変更しない。
- workflow の contents: write / actions: read / pages: write / id-token: write は各処理に必要。権限、concurrency、公開手順を安易に変更しない。

## 4. 取得データ
自動取得対象：兵庫県立美術館、大阪中之島美術館、京都国立博物館、神戸市立博物館、アサヒグループ大山崎山荘美術館。
京都市京セラ美術館・国立西洋美術館は手動確認分を掲載（自動更新対象外）。
- collector は会期・公式リンクを検証し、同一施設・展覧会に対応する既存の ID を維持して更新する。終了分を単純に消さない。
- 一般・当日料金は施設ごとに指定した料金欄から確認できた場合のみ採用（不明・失敗を区別）。推測や別の料金による補完はしない。
- 一部施設の取得失敗・解析不能・0件時は既存の展覧会情報を保持し、COLLECTION_STATUS に失敗を記録。少なくとも1施設成功すれば処理継続。全施設失敗時は collect.py が非ゼロ終了し Actions も失敗。
- 兵庫県立美術館の HTTP 503 は 2026-12-16 時点で継続中。公開障害ではない。取得失敗を成功と偽装せず、既存情報と ID を維持する。公式サイトの回復待ち、必要時は公式情報を人が確認して手動補正する。連続アクセスやアクセス制限の回避は行わない。

## 5. 触ってはいけない箇所
- 既存展覧会の id（お気に入り・鑑賞記録・写真の関連付けに使用）。名称変更・会期更新でも ID は保持し、終了展覧会を一括削除しない。
- 保存領域：IndexedDB の DB 名 tenran-techo、バージョン 1、object store notebook、キー state。旧 localStorage キー tenran-techo-v1 の読み込み互換性を維持する。
- バックアップ形式：format tenran-techo / version 4、favorites / records / photos / custom 等。読み込みの検証・マージ仕様と写真保存を壊さない。利用者の実データを GitHub に登録しない。
- 公開 URL・所有者・画像・デザインを明示の依頼なしで変えない。ブラウザ保存はオリジンに依存するため移転時は事前に書き出しを案内する。
- APIキー、トークン、個人の鑑賞記録、写真、バックアップ JSON を公開リポジトリへコミットしない。

## 6. 障害対応・変更手順
1. Actions の最新実行を開き、失敗ステップとエラーを確認。data.js の bot コミットと別の Pages 実行も確認。
2. 2026-12-16 の障害：collect.py、commit、Prepare website、upload は成功、deploy-pages が直後に成果物を0件と認識。コミット 03c87d8 は保存済み、標準 Pages 公開も成功。
3. 修正 924489a：成果物のメタデータ取得を最大60秒待つステップを追加。新規実行 [49793160861](https://github.com/yuko0405salut-code/tenran-techo/actions/runs/49793160861) 成功。最新データ 08664a3、[Pages 公開](https://github.com/yuko0405salut-code/tenran-techo/actions/runs/49793243204) 成功。公開ページで最終取得 2026-12-16 21:09:34 JST を確認。
4. 古い失敗 run の再実行は旧コミットを使うことがあるため、新しい main から Run workflow を選ぶ。古い公開内容に戻さない。
5. 修正は小さな差分に限定。可能なら作業ブランチで確認し、最新 main を取り込んでから反映。強制 push はしない。
6. ローカル確認はリポジトリのコピーで Python 構文確認（`python -m py_compile collect.py`）、JS 構文確認（Node があれば `node --check app-backup-v3.js`）、静的サーバー（`python -m http.server 8000`）で表示確認。collect.py は data.js を上書きするので必ずコピーで試す。
7. 公開後、Actions の最終ステータス、公開サイトの最終取得時刻、一覧、検索、フィルター、詳細表示を確認。保存・書き出し・読み込みはテストデータで検証し、実データを消さない。

## 7. 保守アカウントの書き込みテスト
招待を受諾し、保守アカウントに write 権限が付いたことを確認した後、main は直接変更せず、一時的な作業ブランチでドキュメントのみのコミットを作成・push して検証する。不要なブランチは確認後に整理する。GitHub App を使用している場合は、その接続先に当該リポジトリの Contents 書き込み権限も必要。ユーザーのアクセス権限だけで App の既存インストール範囲が自動的に広がるわけではない。
