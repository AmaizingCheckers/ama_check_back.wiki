## 事前にやっておくこと
対象フォルダの/share/config内にgitignoreしている.ymlファイルを、実行するユーザーの権限で配置する。  
また、Carrierwaveで.envを利用しているため、/share内に実行ユーザーの権限で.envファイルを配置する。  

## デプロイコマンド
```
$ docker-compose run --rm rails bundle exec cap production deploy SERVER_IP=#{server_ip}
```