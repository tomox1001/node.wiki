![Start Dash!!](http://c.okmusic.jp/news_images/images/37606/original.jpg?1364991957)

## 事前準備
- [ ] お菓子と飲み物の準備
- [ ] テスト用EC2インスタンス落とす

## データインポート
- [ ] tsv -> json
```
$ cd ~/Project/minus-tsunderation/infla/scripts
$ sh convert.sh FILENAME
```
- [ ] mongo import
```
$ sh import.sh
```

## プロビジョニング
- [ ] `infla/ansible/hosts`のIPを本番用に書き換える
```bash
# ping
ansible -i hosts X.X.X.X -m ping 
```

- [ ] `nginx.conf`の`root`と`proxy_pass`を本番用に書き換える
- [ ] `nginx.conf`のportをレギュレーションに合わせて修正する

- [ ] ansible - provisioning
```bash
ansible-playbook -i hosts playbooks/web/install.yml
ansible-playbook -i hosts playbooks/db/install.yml
```

## デプロイ
- [ ] `node/lib/conf/collection.js`にコレクションを追加

- [ ] ansible - deploy
```bash
ansible-playbook -i hosts playbooks/web/deploy.yml
```

- [ ] client疎通確認  
http://0.0.0.0:8080

- [ ] server疎通確認  
http://0.0.0.0:8080/getOrder/test