# Database Redundancy
## Basic Configuration for u1, u2, and u3
For this project, we were given 3 new VMs running Ubuntu Linux. These are meant to be database servers, and we were recommended to use MariaDB to set them up. Before going into the database setup, I had to configure the machines. Before I powered them on, I switched all of their Network Adapters to LAN. Once they were powered on I logged into champuser and gave each machine a hostname and a named sudo user:
```
sudo hostnamectl set-hostname u1-kel
sudo adduser kel
sudo usermod -aG sudo kel
```
>NOTE: The only thing that changed between machines were the hostnames (u2-kel and u3-kel)

I rebooted the machines quickly after this using `reboot` to get the hostname to show and to log in to my new user. After the reboot, I configured the networking information with `sudo nano /etc/netplan/00-installer-config.yaml`. The following photo shows how the config was set up:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/c7b5d13c-3845-4966-a439-2c72e8dba956)

>NOTE: Address for u2 is 10.0.5.202/24 and u3 is 10.0.5.203/24

Once the yaml was configured, I applied the netplan with `sudo netplan apply`.

## Configure MariaDB
