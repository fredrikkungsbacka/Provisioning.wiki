## Instruktion
1. Installera SecureCRT 9.5 64-bit  
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/scrt-x64-bsafe.9.5.0.3241.exe?csf=1&web=1&e=oadol8)  
Välj konfigurations bibliotek "C:\Users\user\OneDrive - Kungsbacka kommun\Dokument\SecureCRT\config"
2. Installera Python 3.11 64-bit  
[Link](https://kungsbackakommun.sharepoint.com/:u:/r/sites/sedigitaltcenter/Delade%20dokument/General/07%20-%20Grupper/N%C3%A4tverk/Programvara/SecureCRT/python-3.11.9-amd64.exe?csf=1&web=1&e=cHeMli)  
Vid installationen kryssa i "Add Python 3.11 to PATH"
3. Anslut en godkänd USB-adapter
4. Testa scriptet med menyalternativ 1, en switch behöver inte vara ansluten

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
Spara filen Cisco.ini i "C:\Users\user\OneDrive - Kungsbacka kommun\Dokument\SecureCRT\config\Keywords"  
Välj sedan denna i inställningarna för default eller utvald session.
