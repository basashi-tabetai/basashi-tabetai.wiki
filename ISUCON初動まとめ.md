# 開始直後
ここでは、インフラ的に必要な初動について述べる。
誰がこれを行うかや、ソースコードやレギュレーションを読み込む人は別途必要なので決めておくこと。

Ansible化するかどうかはまた検討

## 必要なタスク
### EC2等仮想サーバーの場合
#### 基本的な設定
- 初回スコア測定
- ssh接続
- ソースコードをgit管理に入れる
  - git config で commit する人の情報を設定
  - GitHub の認証情報を指定（ghコマンドorToken）
  - git init & first commit & git push
- /etc以下にある設定ファイルをgit管理に入れる
  - 対象は MySQL、Nginx、（必要あればRedis等）
  - リポジトリのrootに`/conf`を生やし、ここにコピー or シンボリックリンクを張っておく
- MakeFile製のデプロイスクリプトをcommit & サーバ上でpull
  - このMakeFileには、alpやkataribe、pt-query-digestなどのダウンロードスクリプトも入れておく
- Nginxログフォーマット設定
  - ltsv or json
- slowquery設定
  - 0秒以上掛かっているクエリを表示するように設定
- **！！！！！ベンチマーク！！！！！**

#### 監視設定
ここからはブランチを分けて行うこと
- duckdb + Evidence
  - コンテナ or unitファイル
  - 保存先はS3？そこからEvidenceで取得？
- NewRelic
- pprof or Google Cloud Profiler

---
### クラウドネイティブな場合
- （リポジトリが与えられている場合は不要）
- bastionサーバ or local上にcloudwatch logsをtail
  - ここでkataribe or alpを実施
  - もしくは、CloudWatch Logs Insights