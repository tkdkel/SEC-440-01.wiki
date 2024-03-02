## AWS Ubuntu Peer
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

## Wireguard VPN Installation and Configuration
Once I was SSH'd into Ubuntu, I had to download Wireguard on both that VM and xubuntu-lan:
```
sudo apt-get update
sudo apt-get install wireguard
```
Then I create Wireguard keypairs on both machines:
```
sudo -i
```