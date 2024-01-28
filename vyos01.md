# Process
To see only the configuration, go to the page below:
* [[vyos1 Config]]
### Before Touching Anything
The hostname had to be changed before I touched anything else. I went into config mode using `configure` and did the following:
```
set system host-name vyos01-kel
commit
save
```

### Initial Setup
The first thing I had to do for the interfaces was give them IPs. Eth0 was set to WAN and Eth1 was set to LAN. The interfaces were given IPs based on the WAN and LAN:
```
set interfaces ethernet eth0 address 10.0.17.16/24
set interfaces ethernet eth1 address 10.0.5.2/24
```
I added descriptions to the interfaces as well:
```
set interfaces ethernet eth0 description SEC-440-WAN
set interfaces ethernet eth1 description SEC-440-LAN
commit
save
```

Once the interfaces were given IPs and descriptions, I needed to set the gateway and DNS:
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

### NAT and DNS Forwarding
The final steps for the initial setup of vyos01 were to set up NAT and DNS forwarding. First, a NAT source rule was configured:
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
```
Then I had to put in NAT destination rules in order to have port forwarding with HTTP and SSH to web01:
```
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
Finally, I set up DNS forwarding:
```
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
commit
save
```

### VRRP
After all of the machines were connected to one another and the internet, VRRP could be set up. It's important to note that the vyos machines were configured first, then web01 was configured. I set up VRRP on the eth0 interface first:
```
set high-availability vrrp group WAN address 10.0.17.106/24
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN vrid 156
set high-availability vrrp group WAN priority 200
commit
save
```
Once the WAN group was up, I set up LAN as well:
```
set high-availability vrrp group LAN address 10.0.5.1/24
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority 200
set high-availability vrrp group LAN vrid 10
commit
save
```

