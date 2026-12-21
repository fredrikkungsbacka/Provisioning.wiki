## Teams
1. Sync the Network team's folder from Teams

## SecureCRT
1. Install latest SecureCRT 64-bit as an administrator and for "All Profiles"  
From "Programvara\SecureCRT"  
Choose configuration directory "Mina Dokument\SecureCRT\config"
2. Add this to or edit in the file config/SSH2.ini:  
D:"Automatically Accept Host Keys"=00000001  
3. Enable Personal data folder:  
Options --> Global Options --> General --> Configuration Paths
4. Enable Configuration Passphrase under Tools
5. Install Python as an administrator  
From "Programvara\SecureCRT\python.cmd"  

## GnuPG
1. Install "Programvara\SecureCRT\gnupg-w32-2.5.25_20261209.exe"

## Passbolt
1. Log in to Passbolt
2. Choose "Profil" in the menu under your name on the right
3. Choose "Nyckelinspektör"
4. Choose "Privat"
5. Save the file to "Mina Dokument\SecureCRT\Provisioning"
6. Create the four password objects in "Min Arbetsyta --> Privat"

Important:
When a password is changed, the private key needs to be downloaded again.


## Drivrutiner
Vid behov finns specifika drivrutiner för vissa USB-adaptrar:
### Cisco
From "Programvara\SecureCRT\Cisco"  
### Aten
From "Programvara\SecureCRT\Aten"  
### Prolific
From "Programvara\SecureCRT\Prolific"  
### FTDI
From "Programvara\SecureCRT\FTDI"  
### SiLabs
Go to::
"Programvara\SecureCRT\SILabs\CP210x_Universal_Windows_Driver"  
Right click on the file silabser.inf, and select Install.

## Optioner
For syntax highlight there is a project on Github at:  
[https://github.com/fredrikkungsbacka/keywords](https://github.com/fredrikkungsbacka/keywords)  
Save the file Cisco.ini in "Mina Dokument\SecureCRT\config\Keywords"  
Then select "Cisco" in the settings for default or select sessions.
