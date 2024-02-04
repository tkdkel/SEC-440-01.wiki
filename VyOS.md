## Eth2 Setup
Both vyos 1 and 2 needed to have another Network Adapter added to them. These were set to the OPT network. Once that was done, I launched the machines and set up the interfaces:
```
configure
set interfaces ethernet eth2 description "SEC-440-OPT"
set interfaces ethernet eth2 address 10.0.6.2/24
commit
save
```
>NOTE: 10.0.6.3/24 for vyos2
## NAT and DNS
Following the ethernet configuration, NAT source rules and DNS forwarding needed to be set up:
```
set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade

set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.1
commit
save
```

## VRRP
VRRP also needed to be configured:
```
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT address 10.0.6.1/24
set high-availability vrrp group OPT vrid 20
set high-availability vrrp group OPT priority 200
commit
save
```
>NOTE: priority 100 for vyos2

## Update NAT Rule (After KeepAliveD)
After ha1 and ha2 were set up with keepalived, I had to update the NAT HTTP rule:
```
delete nat destination rule 20 translation address
set nat destination rule 20 translation address 10.0.6.10
commit
save
```