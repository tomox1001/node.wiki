![Start Dash!!](http://c.okmusic.jp/news_images/images/37606/original.jpg?1364991957)

## 事前準備
- [x] お菓子と飲み物の準備
- [x] tomox EC2インスタンス落とす
- [x] デフォルトのnodejsのバージョンを`v0.12.7`にしておく
- [x] jenkins疎通確認  

## データインポート
- [x] tsv -> json
```
$ cd ~/Project/minus-tsunderation/infla/scripts
$ sh convert.sh FILENAME
```
- [ ] mongo import
```
$ sh import.sh
```

## プロビジョニング
- [x] `infla/ansible/hosts`のIPを本番用に書き換える
```bash
# ping
ansible -i hosts X.X.X.X -m ping 
```

- [x] `nginx.conf`の`root`と`proxy_pass`を本番用に書き換える
- [x] `nginx.conf`のportをレギュレーションに合わせて修正する

- [x] ansible - provisioning
```bash
ansible-playbook -i hosts playbooks/web/install.yml
ansible-playbook -i hosts playbooks/db/install.yml
```

## デプロイ
- [x] `node/lib/config/product.js`のIPを本番用に書き換える

- [x] `newrelic.js`の`app_name`を`TOTEC2015`に変更

- [x] `node/lib/conf/collection.js`にコレクションを追加

- [x] ansible - deploy
```bash
ansible-playbook -i hosts playbooks/web/deploy.yml
```

- [x] client疎通確認  
http://0.0.0.0:8080

- [x] server疎通確認  
http://0.0.0.0:8080/getOrder/test


## END:DASH!!!
- [ ] `newrelic` off  
node/app.js -> `// require('newrelic');`
- [ ] `kataribe` off  
nginx.conf -> `access_log off;`
- [ ] `mongo profile` off  
`db.setProfilingLevel(0)`