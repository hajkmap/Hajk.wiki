**Positionera**/ **Visa min position** zoomar in kartan och visar en symbol på den plats där man är.

## Användargränssnitt

Välj verktyget **Positionera**. I dialogrutan som visas kan man slå av och på **Visa min position**. I dialogrutan visas precisionen på positionen, höjd över havet samt riktning och hastighet när man rör sig. Positioneringen sker kontinuerligt tills dess att man slår av den med **Visa min position** igen.

![Positionera](https://user-images.githubusercontent.com/51197693/69255038-6afb5b80-0bb7-11ea-8832-654ed8ee868c.PNG)

För att funktionen ska fungera måste man godkänna att Hajk får tillåtelse att använda enhetens position. 

På mobiltelefon eller surfplatta med GPS krävs att GPS-funktionen är aktiverad. Utan GPS används WIFI, mobilmaster eller IP-adress, beroende på vilken typ av teknik som stöds av enheten. Precisionen skiljer sig stort beroende på styrkan på GPS-signalerna och mellan de olika teknikerna.

## Administration

Verktyget har inga specifika inställningar.

Positioneringen sker med hjälp av HTML 5 Geolocation API. Vissa webbläsare, bland andra senare versioner av Chrome, kräver att kartservern använder HTTPS-protokoll för att Geolocation ska fungera.
