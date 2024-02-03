## Initial Setup
Before powering on the VM, I changed the network adapter to LAN. After that, I launched it and set up a named admin user:
```
adduser kel
passwd kel
usermod -aG wheel kel
```
I switched over to the new user and set the hostname and IPs with `sudo nmtui`. This was the setup:
* Hostname: web02-kel
* Address: 10.0.5.101/24
* Gateway: 10.0.5.1
* DNS: 10.0.5.1

## Configuring Apache
In order for web02 to communicate through port 80, I had to install httpd and set up the firewall to allow communication:
```
sudo yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

Then, I set up the index page like I did with web01 by editing the `/var/www/html/index.html` file.