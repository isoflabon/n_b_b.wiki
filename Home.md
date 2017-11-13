# NBB wiki
## トラブル集
### pullする時にbranchを指定するとエラー
remoteのbranchをlocalにpullする場合

例：developにいながらorigin/make_design_newをpullした

**git pull origin origin/branch** -> コンフリクト発生したので**git stash**で解決。

origin/branchの作業を確認したい時は**git pull**だけしよう。

その後，**git branch -a**をして対象branchがあることを確認してから**git pull origin origin/branch**するとうまくできる。

### testを実行するときに出たエラー
**bundle exec rspec**でマイグレーション関係でエラー -> **bin/rails db:migrate RAILS_ENV=test**で解決。