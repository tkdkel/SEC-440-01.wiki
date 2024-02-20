### Problem 1
<ins>Problem:</ins>  
Due to how easily I tend to forget things and the amount of time I'm already spending on homework, I tried to make things easier for myself by keeping the same password across all of my VMs. It's also not the most secure password considering it's a character name followed by a year. Using this password for all of my VMs creates a significant security risk. If one VM's security is compromised, it can expose all of the other VMs to unauthorized access. 

<ins>Solution:</ins>  
The easiest way to fix this is to hold myself more accountable for creating stronger passwords. It should be more than 8 characters long with at least 1 capital letter, 1 number, and 1 special symbol. It wouldn't be too hard to utilize a password manager to securely store and manage the passwords.

### Problem 2
<ins>Problem:</ins>  
As of right now, web01 is the only VM with 2FA enabled. Having only one VM with 2FA creates inconsistent security across the network. This inconsistency can lead to vulnerabilities in the VMs without 2FA, as they rely solely on passwords for authentication, which is especially bad when considering my current password situation.

<ins>Solution:</ins>
The easiest solution would be to expand the use of 2FA across all of the VMs. This would most likely utilize Google Auth, similar to how web01 does, in order to prevent unauthorized access.

### Problem 3
<ins>Problem:</ins>  
VRRP authentication isn't set up, which can password-protect packets across IPv4. The absence of this authentication can leave the network vulnerable to attacks. Without authentication, attackers could disrupt traffic by taking over the virtual IP address, leading to a denial-of-service attack. 

<ins>Solution:</ins>  
VRRP authentication can be implemented by configuring simple text passwords. This would ensure that only authorized devices can use the virtual IP address. The simple text passwords would provide an easy fix while not being overly time-consuming.