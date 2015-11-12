## ssh
```bash
# client
ssh -i "/tmp/minus-tsunderation.pem" ec2-user@52.192.52.13
# server
ssh -i "/tmp/minus-tsunderation.pem" ec2-user@52.192.138.91
# db
ssh -i "/tmp/minus-tsunderation.pem" ec2-user@52.192.138.45
```

## scp
### local -> EC2
```bash
# file
scp  -i "/tmp/minus-tsunderation.pem" -c aes128-cbc ./filename ec2-user@52.192.52.13:./

# dir
scp  -r -i "/tmp/minus-tsunderation.pem" -c aes128-cbc ./dirname ec2-user@52.192.52.13:./
```

### EC2 -> local
```bash
# file
scp  -i "/tmp/minus-tsunderation.pem" -c aes128-cbc ./filename ec2-user@52.192.52.13:./

# dir
scp  -r -i "/tmp/minus-tsunderation.pem" -c aes128-cbc ec2-user@52.192.52.13:./dirname .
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