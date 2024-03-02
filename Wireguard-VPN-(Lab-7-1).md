# AWS Ubuntu Peer
To set up the Ubuntu instance, I launched the AWS Learner Lab and went to the EC2 Instances page. I created a new instance with the following settings:
* Name: sec440-aws-ubuntu
* OS image: Ubuntu 22.04
* Instance type: T2 micro
* Key pair: sec440
* Security group: lab7-1 (allows for SSH)

Everything else was left as the default settings. I uploaded my key to Google Drive, went into xubuntu-lan, and downloaded the key onto that VM. Then I was able to set the key permissions and SSH into the AWS Ubuntu machine:
```
sudo chmod 400 sec440.pem
ssh -i sec440.pem ubuntu@ec2-3-80-70-78.compute-1.amazonaws.com
```
![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/173f9a9b-319c-454b-bdca-998b68b44386)

# Wireguard VPN Installation and Configuration
Once I was SSH'd into Ubuntu, I had to download Wireguard on both that VM and xubuntu-lan:
```
sudo apt-get update
sudo apt-get install wireguard
```
Then I created Wireguard keypairs on both machines:
```
sudo -i
cd /etc/wireguard
wg genkey | tee /etc/wireguard/aws-priv-key | wg pubkey > /etc/wireguard/aws-pub-key
```
>NOTE: This has to be done as the root user to work

## Creating wg0 Interface
Once the keys were created, I moved to xubuntu-lan. Then I made a file in `/etc/wireguard` called `wg0.conf`, and put the following into the file:
```
[Interface]
Address = 10.0.101.2/24
SaveConfig = true
ListenPort = 51900
PrivateKey = key

[Peer]
PublicKey = key
AllowedIPs = 10.0.101.1/32
Endpoint = 54.221.23.64:51900
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/406c2715-5078-493d-93e2-c3464a28467a)

Then I made a similar config on the AWS Ubuntu machine:
```
[Interface]
Address = 10.0.101.1/24
ListenPort = 51900
PrivateKey = key

[Peer]
PublicKey = key
AllowedIPs = 10.0.101.2/32
Endpoint = 10.0.5.6:51900
PersistentKeepalive = 25
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/ef275a0c-63ab-4c7a-ab1d-9c7920079cfe)

>NOTE: The public key in the Peer sections of the configs should be the public key of the opposing VM, not the public key of the VM the conf is on

## Inbound Rules
Before SSH'ing from the AWS machine, I had to add inbound rules to allow UDP to the 51900 port and ICMP. On the EC2 dashboard, I went to Security Groups, selected the security group I made for the lab, and clicked on "Edit inbound rules". Then I added the following:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8bca6fd2-266f-4fcb-82bf-d54a94d5b905)

I saved the rules and went back to the AWS Ubuntu terminal, then SSH'ed into xubuntu-lan from there:
```
ssh kel@10.0.101.2
```
>NOTE: Before doing this, run `wg-quick up wg0` on both machines, otherwise it won't work.