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

## Configuring MariaDB
In the assignment, we were recommended to use MariaDB as the database for the three VMs with Galera clustering for redundancy.  The first VM (u1) would be used as the initial cluster.
### u1 Setup
Before installing MariaDB I updated packages with `sudo apt update`. Then I was able to install MariaDB with `sudo apt install mariadb-server`. Once that was installed, I had to edit the `/etc/mysql/mariadb.conf.d/60-galera.cnf` file. This was the file after the changes:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/d34ddfc1-0e36-498a-86b4-de91cd2882df)

I also went into the `50-server.cnf` file and commented out the "bind-address" line.

After, I ran the cluster on u1:
```
sudo galera_new_cluster
```
I was able to check that it was running properly with the following command:
```
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/70fddd05-9c40-4a03-9fe1-a8c8099f02cc)

>NOTE: The cluster size value will show as 1 for now since u1 is the only cluster. This will change once the other clusters are set up

### u2 and u3 Setup
Then I moved over to u2 and u3. I repeated a very similar process to u1:
1. Update with `sudo apt update`
2. Installed MariaDB with `sudo apt install mariadb-server`
3. Configured the 60-galera.cnf files, keeping them the same as u1 except for changing u2's node address to 10.0.5.202 and u3's to 10.0.5.203
4. Commented out the bind-address line in the 50-server.cnf file
5. Restarted the service and checked to make sure it was running properly:
```
sudo systemctl restart mariadb.service
sudo systemctl status mariadb.service
```
After this, I checked the cluster size again on u1, which showed that the value had been changed to 3.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/3795cc46-a686-4a22-97fc-5382d842786b)

## Securing the Database
Once the clusters were set up, I secured my database:
```
sudo mariadb-secure-installation
```
This gave me some yes/no options, and I input the following:
* Unix_socket auth: n
* Root pass change: n
* Remove anon users: Y
* Disallow root login: n (we were informed we could allow it)
* Remove test database: Y
* Reload privilege tables: Y

I quickly created an overarching admin account that I could use between VMs. I entered MariaDB with `sudo mysql -u root -p` then created a new user:
```
CREATE USER 'kel-adm'@'%' IDENTIFIED BY '(password)'; GRANT ALL PRIVILEGES ON *.* TO 'kel-adm'@'%' WITH GRANT OPTION; FLUSH PRIVILEGES;
```
Then I checked the cluster sizes on my other VMs to make sure they were synched:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/18c5fe4f-8e15-44f6-be1f-0237b2019537)

## Load Balancing
On ha01, I edited the haproxy config with `nano /etc/haproxy/haproxy.cfg` and changed/added the following:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/ab8c13aa-a912-4f02-96b7-e6577a3f9f19)

Then I restarted haproxy:
```
sudo systemctl restart haproxy
sudo systemctl status haproxy
```

These steps were repeated on ha02 as well. 

# Tiered Web Application
## Setting up web01 and web02
I decided to use PHP with MySQL for this part of the project since that was one of the recommendations from the project document. 
