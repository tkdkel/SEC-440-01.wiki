## Process
> NOTE: Before beginning, I set the Network Interface to LAN
### Base Setup
Once the machine booted up, I logged in to the root user and created a new, named admin user:
```
useradd kel
passwd kel
usermod -aG wheel kel
```
Once this was done, I logged into the new user and changed the hostname of the machine to `web01-kel` using `nmtui`. This is also where I changed all of the network settings to the following:
> NOTE: IPv4 should be manual, not automatic
* IPv4 Address: 10.0.5.100/24
* Gateway: 10.0.5.1
* DNS: 10.0.5.1

### SSH and HTTP
Before allowing SSH and HTTP through the firewall, I had to disable remote root login. In the file `/etc/ssh/sshd_config` I uncommented the line with `PermitRootLogin` and set it to `no`. Once that was done, I allowed SSH and HTTP through the firewall:
```
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=22/tcp --permanent
sudo firewall-cmd --reload
```
