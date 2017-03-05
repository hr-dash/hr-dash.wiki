# 環境変数の設定

- config/database.ymlでproductionの箇所を埋めます（developmentと同じ値で良い）
- config/secrets.ymlでproductionの箇所を埋めます。（rake secretで出力可） ※Rails5以降は rails secretで出力
毎回やるのが面倒なら`あのファイル`に環境変数を追加しておけば良いです。

# DBを作成
以下のコマンドでDBを整えます。
```.sh
RAILS_ENV=production bundle exec rake db:create
RAILS_ENV=production bundle exec rake db:migrate
RAILS_ENV=production bundle exec rake db:seed
```

# nginxの設定
nginxをインストールします。

`brew isntall nginx` など

nginx.confの`httpコンテキスト`に以下の設定をします。
httpコンテキストとは以下の部分のことです

```
http {
　　#　いろんな設定・・・
}
```

nginx.confの場所は環境によって違うので各自探してください。 Macは`/usr/local/etc/nginx/nginx.conf`以下にありました。

httpコンテキストにすでにserverの設定があったらその部分はコメントアウトします。

`/Users/tanakatomoyuki/workspace/hr-dash` の部分は自分の環境に合わせて変更してください。

```
 upstream unicorn {↲
   server unix:/Users/tanakatomoyuki/workspace/hr-dash/tmp/sockets/unicorn.sock;↲
 }↲

 server {↲
   set $hr_dash_root /Users/tanakatomoyuki/workspace/hr-dash;↲
   listen 8080;↲
   server_name hr-dash;↲
   root $hr_dash_root/public;↲
   access_log $hr_dash_root/log/nginx_access.log;↲
   error_log $hr_dash_root/log/nginx_error.log;↲
   try_files $uri/index.html $uri @unicorn;↲
   location ~ ^/assets/ {↲
     root   $hr_dash_root/public;↲
   }↲
   location @unicorn {↲
     proxy_set_header X-Real-IP $remote_addr;↲
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;↲
     proxy_set_header Host $http_host;↲
     proxy_pass http://unicorn;↲
   }↲
 }↲
```

`nginx`　Webサーバーを起動する。　
もしも設定のミスなどで起動後にnginx.confを修正した場合は`nginx -s reload`で再起動する。

# assets precompile
アセットをプリコンパイルします。

`RAILS_ENV=production bundle exec rake assets:precompile`

# config/unicorn/production.rb の設定
一時的に以下のように変更します。(当たり前ですがコミットしてはいけません）
```.diff
- current_path = "/var/www/hr-dash/current"
+ current_path = File.expand_path('../../../', __FILE__)
- shared_path = "/var/www/hr-dash/shared/"
+ shared_path = File.expand_path('../../../', __FILE__)
```

#　アプリケーションサーバーを起動する。
`bundle exec unicorn_rails -c config/unicorn.rb -E production`

`http://localhost:8080/`にアクセスしてTOPが表示できれば成功。