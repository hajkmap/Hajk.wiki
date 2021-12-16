GeoSuite Export är ett plugin som används för att hämta information om projekt information ifrån Trimble GeoSuite. Men verktyget kan användaren söka för befintlig GeoSuite projekt inom ett visst område, ser en informationslista över resultatet och beställa hem projektet i GeoSuite format via e-post. 

![borehole-result](https://user-images.githubusercontent.com/72211806/146396218-a17c4738-abca-4840-a27c-b566ae5cb286.PNG)

Plugin har också möjlighet att koppla till en WFS lager över Geotekniska utredningen. Länk till utredningen visas i resultat.  

![link-result](https://user-images.githubusercontent.com/72211806/146396336-513197f3-5ca1-4d17-87aa-4c1a7d99ea25.PNG) 

## Förutsättningar
Eftersom verktyget använder sig av Trimble GeoSuite API:et, behövs en kopplingsuppgifter till Trimble GeoSuite för att använder pluginet fullt ut. 

## Konfigurera verktyget 
Verktyget konfigureras verktyget antigen via administrationsverktyget under fliken Kartor > Verktyg > GeoSuite export.
Verktyget kan också konfigureras direkt i kartans konfigurations .json fil (t.ex. map_1.json).

Verktyget behöver följande att vara konfigurerat: 
- Koppling till Trimble GeoSuite API.
- En WFS söklager som innehåller GeoSuite projekt positioner (som innehålla projekt id ifrån Trimble GeoSuite API).
- En WFS söklager till Geotekniska utredningar.

<details>
  <summary>Koppling till Trimble GeoSuite API</summary>
  
Under sektionen "Tjänsteinställningar - Trimble GeoSuite Archive API" ställs in url till din uppsättning av Trimble GeoSuite API. 
lagerId som används har ska vara en vektorlager från lagermenyn

![installningar-Trimble](https://user-images.githubusercontent.com/72211806/146396480-def11ee7-abd3-4231-a646-da6e1d981764.PNG)

</details>

<details>
  <summary>Koppling till WFS söklager GeoSuite</summary>
Under sektionen Tjänsteinställningar - Söklager GeoSuite-format ställs in informationen om ett WFS söklager som används för att söka ut GeoSuite projekt.
  
Man ställa in vilka attribut från WFS lagret ska visas som projektets title, och id i resultat, samt vilket attribut (e.g. projektId) ska sedan användas vid anrop till Trimble GeoSuite. 

Inställningarna beskrivs i administrationssidan. 

![installningar-geosuite-search](https://user-images.githubusercontent.com/72211806/146396555-6870e5df-a72d-43b6-8643-2c318c64c9ab.PNG)
</details>

<details>
  <summary>Koppling till WFS söklager Geotekniska utredningar</summary>

Under sektionen Tjänsteinställningar - Söklager Geotekniska utredningar ställs in informationen om ett WFS söklager som används för att söka ut Geotekniska utredningar. 

LagerId ska motsvara en befintlig vektor lager från lager konfigurationen.

![installningar-geotekniska-utredningar](https://user-images.githubusercontent.com/72211806/146402627-d4dbca0a-9751-4b92-b933-0ae89144cd8d.PNG) 
</details>

Övriga konfiguration gäller utseende och texter i pluginet, t.ex. felmeddelande och instruktioner. Dessa är beskrivna i administrationssverktyget.

<details>
  <summary>Utseende/innehåll inställningar</summary>
  Administratören har möjlighet att ställa in vissa innehåll i vertyget, t.ex. texten som ska visas när beställningen via e-post är gjord, eller meddelandet som visas om fel uppstår.
</details>


## Vidare information
Utvecklaren av verktyget är Stadsbyggnadskontoret Göteborgs Stad som kan kontaktas vid frågor.

