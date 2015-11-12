![Start Dash!!](http://c.okmusic.jp/news_images/images/37606/original.jpg?1364991957)

## 事前準備
- [ ] お菓子と飲み物の準備
- [ ] tomox EC2インスタンス落とす
- [ ] デフォルトのnodejsのバージョンを`v0.12.7`にしておく
- [ ] jenkins疎通確認  
http://0.0.0.0:18080

## データインポート
- [ ] tsv -> json
```
$ cd ~/Project/minus-tsunderation/infla/scripts
$ cat data/small.tsv | sh ./tsv2json.sh > data/small.json
```
- [ ] mongo import
```
$ sh import.sh
```

## プロビジョニング
- [ ] `~.pem`ファイルを`chmod 400`して`/tmp`に配置する
```bash
ssh -i "/tmp/minus-tsunderation.pem" ec2-user@X.X.X.X
```

- [ ] `infla/ansible/hosts`のIPを本番用に書き換える
```bash
# ping
ansible -i hosts --private-key=/tmp/minus-tsunderation.pem X.X.X.X -m ping 
```

- [ ] `nginx.conf`の`root`と`proxy_pass`を本番用に書き換える
- [ ] `nginx.conf`のportをレギュレーションに合わせて修正する

- [ ] ansible - provisioning
```bash
ansible-playbook -i hosts --private-key=/tmp/minus-tsunderation.pem playbooks/web/install.yml
ansible-playbook -i hosts --private-key=/tmp/minus-tsunderation.pem playbooks/db/install.yml
```

## デプロイ
- [ ] `node/lib/config/product.js`のIPを本番用に書き換える

- [ ] `newrelic.js`の`app_name`を`TOTEC2015`に変更

- [ ] `node/lib/conf/collection.js`にコレクションを追加

- [ ] ansible - deploy
```bash
ansible-playbook -i hosts --private-key=/tmp/minus-tsunderation.pem playbooks/web/deploy.yml
```

- [ ] client疎通確認  
http://0.0.0.0:8080

- [ ] server疎通確認  
http://0.0.0.0:8080/getOrder/test


## END:DASH!!!
- [ ] `newrelic` off  
node/app.js -> `// require('newrelic');`
- [ ] `kataribe` off  
nginx.conf -> `access_log off;`
- [ ] `mongo profile` off  
`db.setProfilingLevel(0)`