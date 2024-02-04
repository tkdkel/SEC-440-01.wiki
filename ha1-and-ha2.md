## Initial Setup
Similar to other machines, I had to switch the network adapter before powering on ha1 and ha2. Both were set to OPT. Then I was able to set up a named admin:
```
sudo adduser kel
sudo usermod -aG sudo kel
```
Then I set the hostname to 'ha1-kel' (or ha2-kel) with `sudo hostnamectl set-hostname ha1-kel`. 

## Netplan
After the initial setup, I switched to my new user and set up Netplan:
```
cd /etc/netplan
sudo nano 00-installer-config.yaml
```
This is what the file looked like after:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/2aa4f6ca-2ee9-4edd-8deb-97bb0bf5b8e6)

>NOTE: On ha2, make sure the ens160 address is set to 10.0.6.12/24 instead of 10.0.6.11/24
I applied the settings using `sudo netplan apply` and pinged google.com to test.

##HAProxy
I used [this site](https://www.haproxy.com/blog/how-to-install-haproxy-on-ubuntu) as a source on how to set up HAProxy. I had to install it and change around some of the configs it came with:
```
sudo apt-get install haproxy
cd /etc/haproxy
sudo nano haproxy.cfg
```
The following was added to the bottom of the config file:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/4ecd1046-ca65-48ae-a7c9-13543e22d1d0)

Once that was done, I started up HAProxy:
```
sudo systemctl start haproxy
sudo systemctl enable haproxy
```

## KeepAliveD
To get KeepAlive working, I had to install it first, which I did with `sudo apt-get install keepalived`. Following that, I used `cd /etc/keepalived` and created a file in that directory called 'keepalived.conf'. Using `nano` I added the following to the config file:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/adfc125b-b5fd-41d8-a953-cfb57639543c)

>NOTE: This is for ha1. For ha2, the state should be set to BACKUP and the priority should be set to 100

Once the config was all good, I started KeepAliveD:
```
sudo systemctl start keepalived
sudo systemctl enable keepalived
sudo systemctl status keepalived
```
Once keepalived was up and running, I had to [change a NAT rule](https://github.com/tkdkel/SEC-440-01/wiki/VyOS#update-nat-rule-after-keepalived) on both vyos machines.