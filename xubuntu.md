# Process
>NOTE: These setups are the exact same for xubuntu-lan and xubuntu-wan aside from the IP assignments.
### Initial Setup
Like with the other systems, a new admin user had to be added. After switching to the root account using `sudo -i`, I created a new user:
```
useradd kel
usermod -aG sudo kel
```
Then the hostname had to be set with `hostnamectl set-hostname xubuntu-lan-kel`. After this, I restarted the machine and logged into the named administrator. 
>xubuntu-wan-kel for the xubuntu-wan

### Routing Configuration
To configure the routing, I opened up the Ethernet Connections and clicked on Edit Connections. Under Wired Connection 1, I configured the following:
* Method: Manual
* IP Address: 10.0.5.6 (10.0.17.46 for wan)
* Netmask: 24
* Gateway: 10.0.5.1 (10.0.17.2 for wan)
* DNS: 10.0.5.1 (10.0.17.2 for wan)

### ARP (After Everything is Connected)
The final step in the boxes was to set up ARP:
```
sudo apt install net-tools
arp -a
```