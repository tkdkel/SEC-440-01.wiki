# Process
The config for vyos2 can be found below:
* [[vyos2 Config]]

### Before Touching the Interfaces
Similar to vyos01, I needed to set the hostname to the machine before touching anything else:
```
configure
set system host-name vyos02-kel
commit
save
```
Following that, I exited back out to the login, which updated the system's hostname.

### Initial Setup
The WAN and LAN interfaces were given IPs again:
```
set interfaces ethernet eth0 address 10.0.17.76/24
set interfaces ethernet eth1 address 10.0.5.3/24
```
Descriptions were given to the interfaces:
```
set interfaces ethernet eth0 description SEC-440-WAN
set interfaces ethernet eth1 description SEC-440-LAN
```
Lastly, the DNS and gateway were set:
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

### NAT and DNS Forwarding
Again, like vyos01, NAT and DNS forwarding had to be setup. NAT was set up by doing the following:
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
set nat destination rule 10 description "HTTP to Web01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80
set nat destination rule 20 description "SSH to Web01"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
set nat destination rule 20 translation port 22
```
Then the DNS forwarding was set up:
```
set service dns forwarding listen-address 10.0.5.2
set service dns forwarding allow-from 10.0.5.0/24
```

### VRRP
Like with vyos01, VRRP had to be set up on both interfaces. I started with the WAN interface:
```
set high-availability vrrp group WAN address 10.0.17.116/24
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN vrid 156
set high-availability vrrp group WAN priority 100
commit
save
```
Then I set up the LAN interface:
```
set high-availability vrrp group LAN address 10.0.5.1/24
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN vrid 10
set high-availability vrrp group LAN 100
```