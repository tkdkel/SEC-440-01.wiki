# Process
> NOTE: Before beginning, I set the Network Interface to LAN
## Base Setup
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

## SSH and HTTP
Before allowing SSH and HTTP through the firewall, I had to disable remote root login. In the file `/etc/ssh/sshd_config` I uncommented the line with `PermitRootLogin` and set it to `no`. Once that was done, I allowed SSH and HTTP through the firewall:
```
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=22/tcp --permanent
sudo firewall-cmd --reload
```

## SSH 2fa
Before setting up VRRP on web01, I needed to enable 2fa. I used [this](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7) article to help guide me through the process of getting 2fa set up. First I needed to install EPEL and PAM:
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install google-authenticator
```
After these were installed I ran the `google-authenticator` command and answered 'yes' to everything except for the 3rd output, which gives extra codes and time. Then I had to configure SSH. I copied both of the files I had to edit into .bak files:
```
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```
Then I used the `nano` command to edit both files. 
* **/etc/pam.d/sshd:** Added the following line to the bottom of the file: `auth required pam_google_authenticator.so`
* **/etc/ssh/sshd_config:** Changed `ChallengeResponseAuthentication` to 'yes'

All that was left was to restart the sshd service with `sudo systemctl restart sshd.service`

## VRRP
Once SSH 2fa was set up, I could add in VRRP. This was significantly easier than setting it up for vyos. Using `nmtui`, I added the following DNS addresses:
* 10.0.5.2
* 10.0.5.3