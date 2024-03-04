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
Once the keys were created, I moved to xubuntu-lan. I was able to create a wg0.conf file with the following commands:
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key /etc/wireguard/aws-priv-key
wg set wg0 listen-port 51900
ip link set wg0 up
wg set wg0 peer (insert AWS public key here) allowed-ips 10.0.101.1/32 endpoint ec2-3-80-70-78.compute-1.amazonaws.com:51900
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
Then I used `nano /etc/wireguard/wg0.conf` to add the IP address to the Interface section and a PersistentKeepAlive to the Peer section. The config wound up looking like this:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/b8c2c429-4a0b-4360-bd31-208eb92d7f6c)

Then I used similar commands on AWS, but changed the IPs and endpoint address:
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key /etc/wireguard/aws-priv-key
wg set wg0 listen-port 51900
ip link set wg0 up
wg set wg0 peer (insert xubuntu-lan public key here) allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
Like the xubuntu config, I added an IP address under the Interface section. AWS does not need a KeepAlive like xubuntu does.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/a2ed9e2e-67e5-4039-aa01-f053cca78af8)

Before moving on, I restarted wg0 on both VMs and made sure the config worked:
```
wg-quick down wg0
wg-quick up wg0
wg show
```

## Inbound Rules
Before SSH'ing from the AWS machine, I had to add inbound rules to allow UDP to the 51900 port and ICMP. On the EC2 dashboard, I went to Security Groups, selected the security group I made for the lab, and clicked on "Edit inbound rules". Then I added the following:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8bca6fd2-266f-4fcb-82bf-d54a94d5b905)

I saved the rules and went back to the AWS Ubuntu terminal, then SSH'ed into xubuntu-lan from there:
```
ssh kel@10.0.101.2
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/06a83664-fac1-4ed0-a473-30b67525c1a5)

>NOTE: This didn't work for me at first and I had to troubleshoot for a few minutes. I had forgotten to restart wg0 after adding the addresses and KeepAliveTime to the configs. Once I restarted it worked fine.

# Configure Apache on AWS-Ubuntu
Similar to other labs, I had to install and configure Apache on AWS-Ubuntu. This was also done as the root user.
>NOTE: Please do this as the root user. Please..

```
sudo -i
apt-get install apache2
```
>NOTE: Before doing the following, I'd recommend deleting the default index file with `rm /var/www/html/index.html`, then create a blank one with `touch /var/www/html/index.html`. Otherwise you have to delete a lot of text...

Once that was good, I edited the `index.html` file with `nano /var/www/html/index.html` and put in my name, the lab, and the class.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/158d829d-ccc2-418c-9994-88c43e3696d1)

As per the lab instructions, I made the file readable to everyone with `chmod 644 /var/www/html/index.html`. I also had to edit the `ports.conf` file to change port 80 to port 8080.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/7bcf72fb-4cb2-4ff3-87b9-5e53cf5c073c)

Then I restarted Apache and tested the connectivity:
```
systemctl restart apache2
curl http://10.0.101.1:8080
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/0c8030a1-b471-4e74-aaad-ea390d0114ba)

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/f3eaca30-d411-4775-8a9c-38766886f90f)

# AWS to Web via LAN Forwarding
On AWS, I edited `wg0.conf` to include another allowed IP network and create PostUp and PostDown iptable rules. Under Interface I added the following rules:
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE 
```
Then I added another address into AllowedIPs under Peer:
```
AllowedIPs = 10.0.101.2/32,10.0.6.0/24
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/aa61192d-6aae-4322-a65a-f8d2c240d08a)

>NOTE: I wanted to make sure the port I listed (eth0) was correct, so I ran `ip link show` to double-check it. By default it was set to eth0, so I was good.

Then I set up xubuntu-lan with the same PostUp and PostDown rules:
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE 
```
This config didn't need to include another address, so I just added the iptable rules.
>NOTE: Xubuntu-lan uses ens160 and not eth0. I didn't realize this until I couldn't curl. 


![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/84be2c3a-8c8f-44bd-94ab-c3132d7459ef)

On both machines, I restarted wg0 and turned on forwarding:
```
wg-quick down wg0
wg-quick up wg0
sysctl -w net.ipv4.ip_forward=1
sysctl -p
```
To test and make sure it worked, I curled one of my web servers from AWS-Ubuntu:
```
curl http://10.0.6.10
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/ed32038c-876c-404b-899e-37e963a44901)

# Reflection
Overall, I enjoyed this lab and it didn't give me too many issues. All of the troubleshooting I had to do was due to my own, small errors like mistyping something or forgetting to restart wg0. I liked using AWS with the environment we already have, especially since I've been using AWS in SYS-360. It's also been a while since I've used Wireguard, so it was good to have a refresher on how it works. 

# Sources
* [List Network Interfaces in Ubuntu](https://learnubuntu.com/list-network-interfaces/)
* [Linux Chmod Command](https://www.warp.dev/terminus/linux-chmod-command#:~:text=But%20you%20can%20also%20just,change%20permissions%20on%20a%20directory.&text=When%20using%20symbolic%20representation%2C%20u,%2C%20group%2C%20and%20other)
* [WireGuard Quick Start](https://www.wireguard.com/quickstart/)