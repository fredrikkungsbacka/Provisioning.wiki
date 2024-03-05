### Syfte
Att med en interaktiv och standardiserad process installera nya och gamla switchar. Scriptet skall automatiskt hantera alla normala omständigheter och lösa egenheter som annars måste hanteras separat, samt minska personberoenden av specifika uppgifter.
Förenkla genom att samla gemensamma funktioner.
Ta bort osäkerhet genom att eliminera felmeddelanden som normalt uppstår med funktioner som inte stöds på alla modeller.

### Scriptet
Scriptet är gjort i Python för att användas med SecureCRT.

Scriptet utvecklas med målet…  
• …att scriptet fritt skall kunna distribueras utanför kommunen, via exempelvis Github (Kommer att gå med valda delar)  
• …att inga inställningar eller konfiguration specifika för Kungsbacka exponeras i scriptet (Uppfylles fullt ut)  
• …att det skall fungera med Windows, men gå att skala till andra OS på sikt (uppfylles fullt ut)  
• …att gällande "best-practise" när det gäller kodning i Python skall följas (hoppas det…)  
• …att dokumentationen skall vara tydlig och beskrivande för andra som kan tänkas läsa koden  
 
Scriptet använder API för att integrera med olika stödsystem.
Verifiering av filer och inmatning av data via dialogerna sker, samt att verifiering sker av de fysiska egenskaperna på respektive switchmodell.
Det sker en integration via SecureCRT så vissa funktioner i scriptet är unika för detta, scriptet kommer alltså inte att fungera utan denna applikation.
JSON-filer används för inställningar och information om nätverk och supporterade switchmodeller. Detta för att skapa en dynamik i att ändringar kan ske utan att källkoden måste förändras.
Information hämtas från fastighetsregistret i form av en export till Excel. Detta används för "Site" i meny 2.

Scriptet finns i Nätverks Team-filer under biblioteket Scripts. 
När scriptet exekveras via SecureCRT Scripts --> Run, kommer en meny att synas. Man kommer alltid tillbaka till denna meny när ett alternativ har körts klart.

Moduler som används av Python, uppdateras en gång i månaden. Anledningen till detta är att det tar en stund, och det vill jag undvika varje gång scriptet körs.
De moduler som saknas installeras av scriptet, samt laddar ned den lokalt lagrade nyckel-filen vid behov.

Alla kredentialer och nycklar hämtas från Passbolt genom dess API. Detta gör att inget känsligt lagras på någon disk.

### Exekvering
Scriptet körs från SecureCRT i dess Script meny, och sedan använder man menyn. I menyn anger man det val man är intresserad av, eller för att ansluta till en switch dess ip eller hostnamn.
Scriptet kan även köras från "Button Bar", där man anger det menyval man automatiskt vill starta under "Argument". 

### Dokumentation
I koden finns hänvisningar för regex till rexexr.com med exempel.
Övrig dokumentation finns i koden.
Koden verifieras med Pylint och ger 10 av 10 poäng!
Koden verifieras med Mypy utan anmärkning!  
Versionshistorik: https://github.com/fredrikkungsbacka/Provisioning/blob/main/CHANGELOG.md

