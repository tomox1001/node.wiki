# TOTEC2015 - memo
## 共有事項
- nodeは`v0.12.7`を利用する
- node processの管理は`pm2`で行っている。
    - マシンのCPUコア数に応じて自動でcluster数決めて起動する。
- `lib/~`を`NODE_PATH`に通しているので絶対パス指定が可能
    - `var logger = require('config');`
- CA社内のライブラリは`ca_modules`内で管理
    - ex) `momongoz`
- `NODE_ENV`指定で開発環境と本番環境を切り分けている
    - 開発環境(ローカル): `development`
    - 本番環境(EC2): `product`
- `~/.netrc`準備しておくと、pushのたびにID/PASSきかれなくなるので便利。
```
machine github.com
login {{USER}}
password {{PASSWORD}}
```
 
## 対策
- bottle neck
    - new reric
- tuning
    - mongo
    - redis
    - OS
        - max connection 
    - 通信のgzip対応

## memo
- コード修正時はPR方式にするか、スピード重視で直pushにするか
***⇒スピード重視の直pushで***
- datastoreへのアクセスがローカルから出来ないのでローカルにmongo立てたほうが良さそう
***⇒vagrantで準備済み***
- 使いそうなコマンド
    - top - 全体の負荷
    - iftop - ネットワーク
    - iotop - disk io
    - dstat

## ToDo
- [x] doc準備
- [x] github用意
- [x] AWS環境構築
- [x] webアプリケーション
- [x] deploy
    - [x] git pull -> rsync
    - [x] npm start
- [x] hipchatグループ準備
- [x] node
    - [x] api
    - [x] pm2
    - [x] mongo driver
    - [x] redis driver
    - [x] logger
    - [x] 環境対応
- [ ] ansible 
    - [ ] web
        - [x] node
        - [ ] nginx
        - [ ] new reric
        - [ ] kataribe
    - [ ] infla
        - [x] mongo
        - [x] redis
- [ ] data
    - [ ] json整形スクリプト
    - [ ] import mongo
    - [ ] import redis

## link
### ISUCON
ISUCONで学ぶ Webアプリケーションのパフォーマンス向上のコツ 実践編 完全版
http://www.slideshare.net/kazeburo/isucon-summerclass2014action2final

ISUCON5の予選を徹底的に復習する
http://ksss9.hatenablog.com/entry/2015/10/13/225854

お前らにISUCONの負け方を教えてやる
http://qiita.com/suthio/items/c3b8c4456ec1b441f826

### Performance
New Relicでアプリケーションのパフォーマンス測定
http://dev.classmethod.jp/tool/newrelic/

### Tuning
AWS EC2 Amazon Linuxインスタンス起動後、最初にやることまとめ
http://qiita.com/yangci/items/ef2ab9b6f0d28bad0881

nginx
http://dev.classmethod.jp/etc/amazon_linux_nginx_basic_auth/
https://gist.github.com/masatomo/278649

mysql
http://easyramble.com/my-cnf-mysql-options.html
http://time-complexity.blogspot.jp/2013/10/mysqlmycnf.html
http://promamo.com/?p=2933
http://webmake.info/mysql-tuner%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%80%81mysql%E3%82%92%E6%9C%80%E9%81%A9%E5%8C%96%E3%81%99%E3%82%8B/