GeoSuite Export är ett verktyg till HAJK, i form av plug-in, som kan användas för självservice och datauttag för geoteknisk information. Men verktyget kan användaren söka efter befintliga geotekniska sonderingar eller handlingar för utredningar inom ett visst område, se en informationslista över resultatet och beställa hem data som projekt i GeoSuite format via e-post eller direktnedladdning för handlingar.

Datauttaget sker genom att användaren ritar ett urvalsområde i kartan och via en guide väljer vilken typ av data som önskas.

Illustration av uttag av geoteknikdata, sonderingar:

![borehole-result](https://user-images.githubusercontent.com/72211806/146396218-a17c4738-abca-4840-a27c-b566ae5cb286.PNG)

Illustration av uttag av geotekniska utredningsdokument:

![link-result](https://user-images.githubusercontent.com/72211806/146396336-513197f3-5ca1-4d17-87aa-4c1a7d99ea25.PNG) 

## Förutsättningar
För att använda verktyget fullt ut krävs att HAJK kan integrera med Trimble GeoSuite API och följande geodatatjänster:

* WMS för geotekniska sonderingar
* WFS för motsvarande geotekniska sonderingar som WMS, med attribut för id på motsvarande utredning/borrhålsprojekt
* WFS för geotekniska utredningsområden, med attribut för länk till handlingar

## Konfigurera verktyget 
Verktyget konfigureras antingen via administrationsverktyget i HAJK under fliken Kartor > Verktyg > GeoSuite export, eller direkt i kartans konfigurationsfil/JSON (t.ex. `map_1.json`).

<details>
  <summary>Koppling till Trimble GeoSuite API</summary>
  
Under sektionen "Tjänsteinställningar - Trimble GeoSuite Archive API" ställs URL in till din uppsättning av Trimble GeoSuite API. 
lagerId som används har ska vara ett vektorlager från lagermenyn

![installningar-Trimble](https://user-images.githubusercontent.com/72211806/146396480-def11ee7-abd3-4231-a646-da6e1d981764.PNG)

</details>

<details>
  <summary>Koppling till WFS söklager GeoSuite</summary>
Under sektionen Tjänsteinställningar - Söklager GeoSuite-format ställs informationen in om det WFS söklager som används för att söka GeoSuite-data.
  
Administratören ställer in vilka attribut från WFS-lagret som visas som projektets title och id i resultatlistan, samt vilket attribut (t.ex. projektId) som användas vid anrop till Trimble GeoSuite API. 

Inställningarna beskrivs på administrationssidan. 

![installningar-geosuite-search](https://user-images.githubusercontent.com/72211806/146396555-6870e5df-a72d-43b6-8643-2c318c64c9ab.PNG)
</details>

<details>
  <summary>Koppling till WFS söklager Geotekniska utredningar</summary>

Under sektionen Tjänsteinställningar - Söklager Geotekniska utredningar ställs informationen in om WFS söklager som används för att söka handlingar i form av Geotekniska utredningar.

LagerId ska motsvara ett befintligt vektorlager från HAJK lagerkonfiguration.

![installningar-geotekniska-utredningar](https://user-images.githubusercontent.com/72211806/146402627-d4dbca0a-9751-4b92-b933-0ae89144cd8d.PNG) 
</details>

Övrig konfiguration gäller utseende och texter i verktyget, t.ex. instruktioner och felmeddelanden som är möjliga att byta ut eller justera. Dessa är beskrivna i administrationssverktyget.

<details>
  <summary>Utseende/innehåll inställningar</summary>
  Administratören har möjlighet att ställa in visst innehåll i vertyget, t.ex. texten som ska visas när beställningen via e-post är gjord, eller meddelandet som visas om fel uppstår.
</details>

## Vidare information
Verktyget har utvecklats av Stadsbyggnadskontoret, Göteborgs Stad - som kan kontaktas vid frågor.
