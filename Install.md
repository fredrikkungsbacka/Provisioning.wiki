## Instruktion
1. Install latest SecureCRT 64-bit as an administrator  
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT"  
Choose configuration directory "Mina Dokument\SecureCRT\config"
2. Add this to or edit in the file config/SSH2.ini:  
D:"Automatically Accept Host Keys"=00000001  
3. Install Python 3.11 as an administrator  
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT"  
Choose "Add python.exe to PATH"  
Then "Customize installation"  
Then next and choose "Install Python 3.11 for all users"  
4. Connect an approved USB adapter
5. Test the script by using menu item 1, you do not need to connect to a switch

## Passbolt
1. Logga in i Passbolt
2. Välj "Profil" i menyn under ditt namn uppe till höger
3. Välj "Nyckelinspektör"
4. Välj "Privat"
5. Spara filen under "Mina Dokument\SecureCRT\Provisioning"

Viktigt:
När lösenordet bytes, måste den privata nyckeln laddas ned på nytt


## Drivrutiner
Vid behov finns specifika drivrutiner för vissa USB-adaptrar:
### Cisco
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\Cisco"  
### Aten
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\Aten"  
### Prolific
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\Prolific"  
### FTDI
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\FTDI"  
### SiLabs
From "C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\SiLabs"  
Go to::
"C:\Users\user\Kungsbacka kommun\SE Digitalt center - Nätverk\Programvara\SecureCRT\SILabs\CP210x_Universal_Windows_Driver"  
Right click on the file silabser.inf, and select Install.

## Optioner
For syntax highlight there is a project on Github at:  
[https://github.com/fredrikkungsbacka/keywords](https://github.com/fredrikkungsbacka/keywords)  
Save the file Cisco.ini in "Mina Dokument\SecureCRT\config\Keywords"  
Then select "Cisco" in the settings for default or select sessions.
