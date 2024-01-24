# Process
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
The final steps for the initial setup of vyos01 were to set up NAT and DNS forwarding. First, NAT was configured:
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
```
Finally, I set up DNS forwarding:
```
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
commit
save
```
