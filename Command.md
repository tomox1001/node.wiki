## ssh
```bash
# client
ssh player@52.192.135.21
# server
ssh player@52.192.127.62
# db
ssh player@52.192.126.124
```

## scp
### local -> EC2
```bash
# file
scp -r -c aes128-cbc ./filename player@52.192.126.124:./

# dir
scp -r -c aes128-cbc ./dirname player@52.192.126.124:./
```

### EC2 -> local
```bash
# file
scp -r -c aes128-cbc ./filename player@52.192.126.124:./

# dir
scp -r -c aes128-cbc player@52.192.126.124:./dirname .
```

## pm2
```bash
$ pm2 start app.js -i max  # app.jsのサーバーのCPU数に応じてプロセスを起動させる
$ pm2 list               # 全ての起動中のプロセス状態を確認
$ pm2 monit              # 全ての起動中のプロセスを監視
$ pm2 logs               # 全ての起動中のプロセスログを表示
$ pm2 flush              # ログファイルをクリア
$ pm2 stop all           # 全てのプロセスを停止
$ pm2 restart all        # 全てのプロセスを再起動
$ pm2 reload all         # 全てのプロセスを0sリロード
$ pm2 stop 0             # 指定したプロセスを停止
$ pm2 restart 0          # 指定したプロセスを再起動
$ pm2 delete 0           # 指定したプロセスを削除
$ pm2 delete all         # 全プロセスを削除
$ pm2 ping               # pm2デーモン実行確認
```

## ansible
```bash
# provisioning
ansible-playbook -i hosts --private-key=/tmp/minus-tsunderation.pem playbooks/web/install.yml
ansible-playbook -i hosts --private-key=/tmp/minus-tsunderation.pem playbooks/db/install.yml

# deploy
ansible-playbook -i hosts --private-key=/tmp/minus-tsunderation.pem playbooks/web/deploy.yml
```
## jenkins
```bash
vi ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist
launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist
```
