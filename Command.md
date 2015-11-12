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
```bash
# local -> EC2
scp  -i "/tmp/minus-tsunderation.pem" -c aes128-cbc ./filename ec2-user@52.192.52.13:./

# EC2 -> local
scp  -i "/tmp/minus-tsunderation.pem" -c aes128-cbc ec2-user@52.192.52.13:./filename .
```