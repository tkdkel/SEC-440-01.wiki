# Pre-Lab Configuration
## AD01
The first thing I did was put AD01 on the LAN network. Once that was done, I powered on the VM and changed the password.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/315f732c-140e-47f3-9b33-05ffacf7930a)

Then I opened up PowerShell and used `sconfig` to turn on manual updates (option 5), set the timezone to EST (option 9), and set the hostname to `AD01-name' (option 2). Once the hostname was set, I restarted the computer. Once the computer restarted, I opened up the network settings and changed them to the following:
* IP: 10.0.5.5
* Subnet: 255.255.255.0
* Gateway: 10.0.5.1
* DNS: 10.0.5.1

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/95e3f4a8-b944-4441-836c-2997e6763947)

I quickly pinged Google to test and make sure the VM had internet.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/9f51fdd7-a148-4245-b96f-61593d6c22ff)

Then, I installed ADDS services and set my domain name:
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "kel.local"
```
Once ADDS was installed I had to restart the VM.
>NOTE: The restart took way longer than usual. I waited about 45 minutes before it loaded, so I went and set up fs01 in the meantime. 

Then I installed DNS and created Forward and Reverse Lookup Zones:
```
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.5.0/24 -ReplicationScope "Domain"
Add-DnsServerResourceRecordA -CreatePtr -Name "fs01-kel" -ZoneName "kel.local" -AllowUpdateAny -IPv4Address "10.0.5.7"
Add-DnsServerResourceRecordPtr -Name "5" -ZoneName "5.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "ad01-kel.kel.local"
```
Then I ran an `nslookup` on the servers:
```
nslookup ad01-kel
nslookup fs01-kel
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/b7357e45-3690-4e65-afe5-6b7dec95e317)

Then I set up a new named admin under Active Directory Users and Computers->name.local->New->User. I named the new user `kel-adm` and set the password to never expire. Once I created the user I added it to the Domain Admins and Enterprise Admins groups.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/ad540f54-7030-42e3-81c9-69bb1e1e997b)

I logged into the new named admin account and run PowerShell **as admin**. I used this to install DHCP:
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name "wac-scope" -StartRange 10.0.5.50 -EndRange 10.0.5.75 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.5.0 -DnsDomain kel.local -DnsServer 10.0.5.5 -Router 10.0.5.1
Add-DHCPServerInDC -DnsName "ad01-kel.kel.local" -IpAddress 10.0.5.5
Restart-Service dhcpserver
```

## FS01
Similar to ad01, I set the network adapter to my LAN before powering on the VM and changed the password once it was powered on. Then, I went into `sconfig` again and followed the same steps as I did for ad01 with the only difference being that the hostname was set to `fs01-kel`. After the restart I set the IPv4 settings to the following:
* IP: 10.0.5.7
* Subnet: 255.255.255.0
* Gateway: 10.0.5.1
* DNS: 10.0.5.5

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/b9ba42ac-be66-4d03-935a-21ef283e0506)

Then I opened up PowerShell again and joined my `kel.local` domain (option 1). Once I restarted, I logged in as my domain admin (kel-adm). I quickly ran some commands in PowerShell to make sure everything was working correctly:
```
whoami
nslookup
fs01-kel
ad01-kel
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/cd7ff832-479f-4017-8360-2a6535134efb)

## WKS01
