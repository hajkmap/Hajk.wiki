**__DETTA VERKTYG BÖR EJ ANVÄNDAS LÄNGRE. ANVÄND ISTÄLLET "Utskrift (på klienten)".__**

Utskriftsverktyget gör det möjligt att exportera kartutsnitt som pdf- eller tiff-filer, som sedan i sin tur kan skrivas ut på vald skrivare om så önskas. Användaren har ett flertal möjligheter att styra var i kartan och hur stor utbredning utskriften ska vara på, liksom skala och upplösning.

## Användargränssnitt

**Sorteringsordning**

Anges som ett numeriskt värde, default är 0. Hantering av överlappning av fönster. Ju högre siffra desto längre bak i "ritordningen".

**Verktygsplacering**

Var och hur verktyget ska placeras, default är 'toolbar'.

**Fönsterplacering**

Placering av verktygets fönster. Anges som antingen 'left' eller 'right'.

**Fönsterbredd**

Bredd i pixlar på verktygets fönster. Anges som ett numeriskt värde. Lämna tomt för att använda standardbredd.

**Fönsterhöjd**

Höjd i pixlar på verktygets fönster. Anges som ett numeriskt värde. Lämna tomt för att använda standardbredd.

**Skalor**

Föreslagna skalor för utskrift. Anges som en serie av tal t. ex _**250, 500, 1000, 2500, 5000, 10000, 25000, 50000, 100000, 250000**_.

**URL till PDF-tjänst**

REST-API länk, t ex "mapservice/export/pdf".

**URL till TIFF-tjänst**

REST-API länk, t ex "mapservice/export/tiff".

**PDF aktiverad / TIFF aktiverad**

Måste vara i bockade för att motsvarande länkar ovan ska kunna användas.


## Administration
Här nedan förklaras de plugin-specifika inställningar som ställs in i HAJK:s administrationsgränssnitt.

När användaren skrivit ut och sen laddar ner sin utskrift så läggs denna med det virtuella namnet t ex https://karta.uddevalla.se/Temp/kartexport-2020-02-12-11-19-00_542.pdf. Fysiskt så läggs denna då exempelvis i mappen C:\inetpub\wwwwroot\Temp på servern. Den användare som IIS körs, t ex IIS_IUSRS behöver skrivrättigheter till denna temp-mapp. Se till att ha schemalagda skript som rensar denna mapp med jämna mellanrum.

Texten som skrivs ut längst ner i kartutskriften, t ex "Kartredovisningen har inte rättsverkan..." definieras i filen Web.config i mappen mapservice. Nyckelordet (key) som används där heter "exportInfoText".