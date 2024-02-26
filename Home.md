# Welcome to the Provisioning wiki!

### Menyalternativ 1:
- Detta alternativ skapar en session mot serieporten automatiskt med en supporterad USB serieadapter. Endast enheter som stöds accepteras här. Frågar om du vill göra en factory default på switchen. Tar bort konfiguration samt vlan-databas. Kommer inte automatiskt att starta om switchen. 
### Menyalternativ 2:
- Detta alternativ skapar en session mot serieporten automatiskt med en supporterad USB seriell-adapter.
  Används för att provisionera nya eller gamla switchar som helt saknar tidigare konfiguration (se Menyalternativ 1)
	Scriptet rensar flash om det ledigt utrymme är otillräckligt. Scriptet kommer även att uppgradera switchen om det behövs med en interaktiv dialog.
	Scriptet löser problemet med att bufferten i en seriekonsol blir full och tappar tecken. Detta genom att anpassa hastigheten efter serialiseringen på serieporten.
	Du måste bestämma vlan innan du startar scriptet! Scriptet kommer att allokera och reservera en ledig ipadress åt dig.
	Kan användas på samtliga av de modeller av switchar som vi använder i vår miljö.
	Efteråt har du en switch som är uppgraderad, konfigurerad och är redo att användas. Den har vlan 53 och managementvlan (40-46). De andra måste du lägga till och namna rätt samt lägga till i eventuell KBN-trunk.
	Den blir upplagd som en "network device" i ISE samt ipadress är allokerad i IPAM. Innan det sker har switchens namn och ipadress verifierats så att det inte redan används.
	För att kunna fungera måste scriptet göra vissa antaganden. Ett är att alla klassiska accessportar är just accessportar. Det gör att exempelvis på en 24-portars switch är samtliga RJ45-portar accessportar och de andra SFP-portarna är trunkar. 
	Namnet på enheten läggs in i DNS för enkel åtkomst.
	Allt i CLI loggas till filen "Mina Dokument"\SecureCRT\Logs\Provisioning_YYMMDD.log
### Menyalternativ 3:
- Lägger till en switch i Solarwinds och DNA-Center. Man behöver bara lägga in den på en karta.
  Tar en del tid utan dialog om allt fungerar.
### Menyalternativ 4:
- Ta bort en switch ur Solarwinds, ISE och DNA-Center
### Menyalternativ 5
  Döper om en enhet. Sker via ssh mot enheten men även ISE och DNA-Center. Solarwinds gör en rediscovery var 30:e minut, så den behöver inte synkas manuellt.
### Menyalternativ 8:
- Lägger till en bredbandsenhet i ISE som network device
### Menyalternativ 9:
- Manuell uppgradering och schemalagd omstart av switch via SSH
### Menyalternativ 10:
- Rensa en valfri port och göra till en lokal trunk
### Menyalternativ 11:
- Rensa en valfri port och göra till en ISE accessport
### Menyalternativ 12:
- Rensa en valfri port och göra till en trunk mot KBN
### Menyalternativ 13:
- Rensa en valfri port och göra till en extern accessport
### Menyalternativ 14:
- Göra ett ISE undantag för vlan på en ISE accessport
### Menyalternativ 15:
- Default av en port och markera som ledig
### Menyalternativ 20:
- "MABa" en enhet eller kommaseparerad lista av enheter
### Menyalternativ 21:
- Skapa en ny enhet utan att denna varit ansluten innan
### Menyalternativ 30:
- Visa detaljer för endpoint från macadress
### Menyalternativ 31:
- Visa "auth sess" för alla accessportar
### Menyalternativ 32:
- Visa "last input" för alla accessportar
### Menyalternativ 40:
- Ansluter alla serieportar med 9600 baud
### Menyalternativ 41
- Ansluter alla serieportar med 115200 baud
### Menyalternativ 42:
- Anslut en SSH session
### Menyalternativ 43:
- Spara aktiv session till rooten av Session Manager
### Menyalternativ 50:
- En funktion vi kallar quickfix, läser en fil med adresser och en med kommandon som körs på varje enhet angiven i listan med adresser.
Första dialogen frågar om en fil med ipadresser, en per rad. Andra dialogen tar en lista med kommandon, en per rad. Listan med kommandon är precis de du själv skulle skriva inklusive "config terminal" och "write memory"
Viss verifiering sker, som stoppar fortsatt exekvering om ett kommando inte skulle fungera.
### Menyalternativ 60
- Skapa ny CSR med privat nyckel
Syns enbart för utvecklare
### Menyalternativ 61
- Skapa PFX från befintligt certifikat
Syns enbart för utvecklare
### Menyalternativ 95
- Backup av Passbolts delade resurser
### Menyalternativ 96
- Tar fram id som används av 20 ovan.
  Syns enbart för utvecklare
### Menyalternativ 97
- Används för test
  Syns enbart för utvecklare
### Menyalternativ 98:
- Öppnar ett browserfönster till dokumentationen av scriptet
