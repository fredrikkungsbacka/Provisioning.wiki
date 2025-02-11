## Instruktion
1. Install SecureCRT 64-bit as an administrator  
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/scrt-x64-bsafe.9.6.1.3491.exe?csf=1&web=1&e=oadol8)  
Choose configuration directory "Mina Dokument\SecureCRT\config"
2. Add this to or edit in the file config/SSH2.ini:  
D:"Automatically Accept Host Keys"=00000001  
3. Install Python as an administrator  
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/[python.cmd](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/python.cmd?csf=1&web=1&e=stASfH)?csf=1&web=1&e=stASfH)  
Choose "Add python.exe to PATH"  
Then "Customize installation"  
Then next and choose "Install Python 3.11 for all users"  
4. Connect an approved USB adapter
5. Test the script by using menu item 1, you do not need to connect to a switch

## Passbolt
1. Logga in i https://passbolt.kba.local
2. Välj "Profil" i menyn under ditt namn uppe till höger
3. Välj "Nyckelinspektör"
4. Välj "Privat"
5. Spara filen under "Mina Dokument\SecureCRT\Provisioning"

Viktigt:
När lösenordet bytes, måste den privata nyckeln laddas ned på nytt


## Drivrutiner
Vid behov finns specifika drivrutiner för vissa USB-adaptrar:
### Cisco
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/Cisco/setup(x64).exe?csf=1&web=1&e=Pf9Rcj)  
### Aten
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/Aten/UC232A_Windows_Setup.exe?csf=1&web=1&e=mi6h6K)  
### Prolific
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/Prolific/PL23XX-M_LogoDriver_Setup_v301_20211221.exe?csf=1&web=1&e=12JrH2)  
### FTDI
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/FTDI/CDM212364_Setup.exe?csf=1&web=1&e=jhA68d)  
### SiLabs
Gå till:
"C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\SILabs\CP210x_Universal_Windows_Driver"  
Högerklicka på filen silabser.inf, välj Install.

## Optioner
För Syntax Highlight finns ett annat projekt på Github som nås via:  
[https://github.com/fredrikkungsbacka/keywords](https://github.com/fredrikkungsbacka/keywords)  
Spara filen Cisco.ini i "Mina Dokument\SecureCRT\config\Keywords"  
Välj sedan denna i inställningarna för default eller utvald session.
