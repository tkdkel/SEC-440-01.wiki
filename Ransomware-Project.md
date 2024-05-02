# Scripts
>**DISCLAIMER: This is a proof of concept for ransomware and is meant for educational purposes only. Do not use outside of test environments.**
<br>

I used Visual Studio Code to create the Python scripts since I find it easier to navigate and manage. I needed to install a dependency before running the scripts:
```
pip install cryptography
```
Then I created two scripts: one to encrypt files and one to decrypt them.

## Encryption
The encryption file is meant to be used on a directory to encrypt all of the files within it. The script, [ransomware. py](https://github.com/tkdkel/SEC-440-01/blob/main/ransomware.py), can be found and downloaded by clicking the link or in the Code section of this repository. 

**<ins>Usage:</ins>**
* Download the script (along with the decryption script)
* Change line 20 to the directory path you are targeting
* Change the message on line 45 (Optional)
* Run with `python3 ransomware.py`
* If successful, a message box will pop up and the target files will be unreadable and have '.encryption' extensions instead of '.txt'

  ![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/2a77c00e-5487-42ad-a31c-6a246ed98839)

## Decryption
Similar to the encryption file, the decryption file is meant to be used to _decrypt_ all of the files encrypted by the "attacker". The script, [decrypt. py](https://github.com/tkdkel/SEC-440-01/blob/main/decrypt.py) can also be found and downloaded by clicking the link or in the Code section of this repository.

**<ins>Usage:</ins>**
* Download the script (along with the encryption script)
* Change line 15 to the directory path with the encrypted files
* Change the message on line 39 (Optional)
* Run with `python3 decrypt.py`
* If successful, a message box will pop up and the target files will be readable and changed back to '.txt' extensions 
  
  ![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/d806dfc7-4720-458f-9194-559a680af839)

# Mitigation
While ransomware mitigation is a bit tough, some steps can be taken to mitigate attacks. The two I looked into were system/file backups and blank.

## System/File Backups
A simple way to mitigate ransomware is to have a backup of any important files or data on your computer. This could be done manually or by using a third-party solution, like [veeam](https://www.veeam.com/virtual-machine-backup-solution-free.html). If using a third-party solution, it's important to do thorough research on what solutions have the best security and practices. 

**<ins>Mitigation recommendations:</ins>**
* If backing up manually, make sure backups are secure and inaccessible (preferably stored on a separate system entirely)
* Back up important data (e.g., medical records, vendor info, personal info) at least every 24 hours
  * Back up any other data at least once a week
* If using a third-party solution, do your research
* Preferably don't use Microsoft's built-in backup solution
* Encrypt backups

## Security Tools and Vulnerability Scanning
Another simple way to mitigate ransomware is to scan for any vulnerabilities your system may have and use tools that can help protect your system. This may not necessarily protect your files like a backup would, but it can help with stopping a ransomware attack from happening to begin with. While some vulnerability scanners and security tools cost money, some decent free ones can be set up, like [Wazuh](https://wazuh.com/) and BitLocker. Other free tools/resources can be found on the [CISA](https://www.cisa.gov/resources-tools/resources/free-cybersecurity-services-and-tools) website. 

**<ins>Mitigation recommendations:</ins>**
* Have a vulnerability scanner, like [Greenbone](https://www.cisa.gov/resources-tools/services/greenbone), installed to scan your system for any weak points
  * Fix any vulnerabilities that the scanner catches
* Use BitLocker to encrypt any Microsoft Windows systems
* Again, do research into what you're installing
* Always check for security patches or updates to your system or anything you have installed on it
  * Do not immediately install an update if it's not fixing a security issue, as brand-new updates can have vulnerabilities that haven't been caught yet
* Use general best practices (e.g., don't click random links, use an ad-blocker, don't download anything without double-checking it, use a firewall, do not open emails/messages from sources you don't recognize)

# Reflection
I really enjoyed this assignment even though I struggled with it quite a bit. I'm not one for coding so it was a bit tough for me to get a point to start from, but once I had a basic idea of what I was doing I was good to go. I originally tried making the scripts in PowerShell since I'm more comfortable with that than I am with other programming languages, but PowerShell wound up being way more complicated than I expected. Since PowerShell doesn't use .pem keys, I was stuck using .xml keys unless I downloaded other modules. The .xml keys were really difficult to work with and I didn't understand how to use them properly. As much as I would've liked to use .pem keys with PowerShell, having the extra module added even more complexity to the scripts and it got too confusing for me. I switched over to Python, which I struggled with at first, but I eventually got the hang of it and got everything working. It took a lot of time for me to get everything working, but if I were to repeat this it could probably be done within 15-30 minutes. Despite my troubleshooting issues, I had a lot of fun with the project and seeing how encryption and decryption work with ransomware. 