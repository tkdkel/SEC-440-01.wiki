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
I set wks01 to my LAN and powered it on. I joined the domain and renamed the VM with the following:
```
Add-Computer -DomainName kel.local -NewName wks01-kel -Credential kel-adm -Restart
```
>NOTE: This command originally threw me an error with renaming the PC, but it could join the domain. So I ran a separate command to rename the PC, which was: `Rename-Computer -Name wks01-name -DomainCredential kel.local\kel-adm -Restart`

Then I renewed the IP config with `ipconfig /renew`.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8580cf4f-f4ea-4c77-bcd1-a0241ecc9306)

# Actual Lab
## Installing WAC
On fs01, I opened up the Server Manager and clicked on the link that the initial popup gave me, which allowed me to install Windows Admin Center. I ran the setup and used the default settings that it gave me. At the end of the setup, it gave me a link to go to (https://fs01-kel.kel.local). When I went to the URL, it gave me a popup that prompted me to login.

>NOTE: After the initial login, Explorer said it was outdated and I couldn't access the site, so I downloaded Chrome and accessed my link from there instead

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/642069d7-9fdc-4912-9eaf-24131ebed6d0)

Once logged in, I was greeted with this:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8412f4c5-d558-4f7a-ae5e-4c804c86d374)

To add ad01 to the list, I clicked on Add->Server->Search Active Directory, and searched for ad01-kel. 

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/e09848cc-8a7f-4eff-a2b5-6320256ccf63)

Once ad01 was added, I added wks01 in a similar manner by clicking Add->Windows PCs->Search Active Directory, and searched for wks01-kel. 

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/f0d8ba34-916d-423e-846b-fd140d45b942)

Then I clicked on ad01 and logged in using another account (my domain admin account):

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/55956af3-5e2c-48af-ab53-2af49e329181)

## Adding Extensions
To add extensions, I opened up the settings using the top-right gear icon and went to the Extensions tab. Under that, I searched for Active Directory and installed it. I did the same with DNS. I backed out of ad01 into Windows Admin Center by clicking the 'Windows Admin Center' title on the top left. Then I reconnected to ad01 and was able to see the extensions. 

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8ea226c8-4aac-4322-80d6-f2d4c32951f6) 
![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8420a2fb-863f-4e81-961e-0daa68d45257)

## Remote PowerShell
On wks01, I opened up a Chrome tab and went to WAC (https://fs01-kel.kel.local). From there, I logged into ad01 and went to the PowerShell tool listed on the left. 

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/1c3d7376-43bb-4b5e-aee4-f3e4fcc483b0)

## GPOs with WAC
To start, I went back to ad01 and opened up the Server Manager. In Active Directory Users and Computers, I created a new Organizational Unit (OU) called "Workstation" and added wks01 to it.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/06b799d8-3a06-413d-927e-74ed36592a3a)

Then I opened up Group Policy Management via the search bar and created a GPO by  going under the Workstation OU and right-clicking it. From there, I selected the first option (Create a GPO in this domain, and link it here) and named the new GPO "WAC Remoting".

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/72b24fb0-185b-4490-b8b5-f43287219e00)

After it was created, I right-clicked it and selected 'Edit'. I navigated to Computer Configuration->Policies->Administrative Templates->Windows Components->Windows Remote Management (WinRM)->WinRM Service. Under WinRM service, I selected the setting to allow remote server management through WinRM. 
>NOTE: Double-click to open the setting

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/a86dd0f0-47b2-41e5-ab39-cea14eafc557)

I enabled the setting and put the IPv4 and IPv6 filters to `*`. I hit the Apply button then went to the next GPO under Computer Configuration->Policies->Windows Settings->Security Settings->System Services. Under that, I opened up Windows Remote Management, clicked on the checkbox, and set the service startup mode to automatic. 

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/038cda17-305e-4f78-af42-600244fa7d5c)

The last GPO I added was under Computer Configuration->Policies->Windows Settings->Security Settings->Windows Defender Firewall->Windows Defender Firewall. I clicked on Inbound Rules and created a new rule:
* Type: Predefined: Windows Remote Management
* Predefined rules: Unselect the first rule (public profile)
* Action: Allow the connection

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/c6a30e8b-36d3-48a5-baed-aec9fde1266e)

Back on wks01, I opened up PowerShell and used the `gpupdate` command to update the User and Computer policies. I restarted it before moving over to fs01 and going into WAC. I clicked on wks01 and instead of the original login error, I got a credential popup like I did with ad01 earlier. I logged in with KEL\kel-adm and opened up the Settings tool on the left panel. From there, I allowed Remote Desktop. 

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/4fe55124-7088-496f-a955-570a9d153ad3)

