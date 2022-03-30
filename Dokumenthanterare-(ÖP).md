_**OBS! Denna version av dokumenthanteraren kommer inte att stödjas framöver. Vänligen använd den nya versionen [Dokumenthanterare 2.0](https://github.com/hajkmap/Hajk/wiki/Dokumenthanterare-2.0) istället.**_

Dokumenthanteraren _(Informative)_ är ursprungligen utvecklad för Uddevalla kommuns behov, men sedan vidareutvecklad av andra "HAJK-kommuner". Den är främst avsedd att fungera för översiktsplaner eller liknande tillämpningar. Det är det möjligt att lägga till utförliga texter och koppla dessa till ett kartbokmärke. Det går att skapa flera dokument, men en karta kan endast ha ett dokument. Det finns en nyare dokumenthanterare (2.0) som innehåller fler och bättre funktioner jämfört med den här äldre varianten. 

Bilden nedan visar hur dokumenthanteraren möjliggör "samspel" mellan text och karta. Om du t ex klickar på knappen "Karta" i textfönstret till vänster, så visas motsvarande kartlager i kartan. Om du istället t ex klickar på kapitellänken "Natur och friluftsliv" i kartlagerfönstret till höger, så visas motsvarande textavsnitt i textfönstret. Att klicka på kapitellänkarna ovanför tar dig till motsvarande huvudkapitel etc.

![Bild på Uddevalla ÖP med textdokument och lagerhanterare](https://user-images.githubusercontent.com/54808837/120635966-59ae3300-c46d-11eb-9dda-4f9a2d31f7fd.png)

## Konfigurera verktyget
<details>
<summary>Konfigurera verktyget</summary>

Klicka på knappen _**Skapa nytt dokument**_.

![Bild på knappen Skapa nytt dokument](https://user-images.githubusercontent.com/54808837/65250121-59350380-daf5-11e9-8e37-a265cab5c1e1.png)

Fyll i namn på dokumentet. Namnet får inte innehålla åäö, specialtecken eller mellanslag. Det går inte heller att mata in dessa tecken i formuläret.

![Bild på indatafält för namn på dokumentet.](https://user-images.githubusercontent.com/54808837/65250133-63570200-daf5-11e9-8873-f4f09dcc6bfa.png)

Välj därefter vilken karta som dokumentet skall kopplas till. Det går att koppla flera dokument till samma karta, men ett kan vara aktiverat åt gången. Gå till fliken _**Kartinställningar > Verktyg > Dokumenthanterare**_ för att välja aktivt dokument.

![Bild på verktygsmenyer för Dokumenthanterare och val av dokument.](https://user-images.githubusercontent.com/54808837/65250169-71a51e00-daf5-11e9-9819-0ce8b7885401.png)

Ange värden för följande inställningar som visas i bilden nedan (med exempel från en NodeJs backend-miljö):
 
_**Beskrivning**_ text som visas inne i widget-knappen (om en sådan används).

_**Rubrik**_ t ex vad som ska stå överst i text-fönstret.

_**Titel**_ t ex Översiktsplan. 

_**Sammanfattning**_ t ex en beskrivning av vad dokumentet innehåller. Sammanfattningen visas i verktygets fönster.

Resterande inställningar beror på om man har NodeJS eller .NET som backend. **OBS! Exemplen för .NodeJs-backendmiljö är för närvarande inte verifierade och fungerar kanske därför inte.**

**Länk till tjänst** t ex: _karta.se/api/v1/informative/load_ (för .NodeJs) eller _karta.se/mapservice/informative/load_ (för .NET)

_**Länk till export**_ t ex: _karta.se/api/v1/export/document_ (för .NodeJs) eller _karta.se/mapservice/informative/load_ (för .NET)

_**Virtuell mapp till tjänst**_ t ex: _karta.se/api/v1/temp/_  (för .NodeJs) eller _karta.se/mapservice/temp/_ (för .NET)

Den sista mappen "temp" ska skapas i mappen under api/v1 (NodeJs) respektive mapservice (.NET) och den användare som IIS körs av (IISUSRS) behöver skrivrättigheter till denna. Det är här utskriften, i form av en Pdf-fil, temporärt hamnar som användaren sedan kan ladda ner och skriva ut.

_**Välj dokument**_. I samband med att man skapar dokument ska man ange till vilken karta dokumentet kan kopplas. De dokument som är kopplade till den aktuella kartan visas, och man väljer dokument i listan.

![Bild på övriga inställningar](https://user-images.githubusercontent.com/54808837/120639927-3043d600-c472-11eb-8095-17866fb789f2.png)

När dessa inställningar är klara är du redo för att lägga till kapitel, text och bilder m.m. (se nedan).
</details>

## Skapa dokument
<details>
<summary>Skapa dokument</summary>

När du har konfigurerat grunden för ett dokument, så gör du följande för att lägga till kapitel, text och bilder m.m:

Klicka på knappen _**Lägg till kapitel**_ för att lägga till en ny rubrik. 
Ange därefter ett namn på kapitlet, tryck sedan på **OK** för att verkställa.

![Bild på Ange kapitelnamn](https://user-images.githubusercontent.com/54808837/65253225-98198800-dafa-11e9-8cce-5c72d48cdfac.png)

Kapitlet läggs då till i listan över kapitel. I startläget är kapitlet i infällt läge.

![Bild på startläge för kapitel i infäll läge.](https://user-images.githubusercontent.com/54808837/65253755-7967c100-dafb-11e9-852c-8980b7ec24fb.png)

För att expandera kapitlet för att läsa/redigera text så tryck på kapitelnamnet eller pilen bredvid.

När ett kapitel är expanderat går det att redigera och läsa text. Tryck på knappen _**Redigera text**_ för att aktivera redigeringsläget.

![Bild på kapitel i expanderat läge.](https://user-images.githubusercontent.com/54808837/65253885-acaa5000-dafb-11e9-8f4c-d1783154cf4f.png)

Skriv text och använd formateringsknapparna för att styra formatering och layout.

Bilder läggs till genom att trycka på knappen men en bild-ikon.![Bild på Bild-ikon](https://user-images.githubusercontent.com/54808837/65305651-09514d80-db84-11e9-9d11-2d63b3c995d3.png)
 
Ange därefter en URL till bilden. Ställ markören på den plats i dokumentet som bilden skall klistras in och tryck på _**Lägg till**_. För att avbryta, tryck på bild-ikonen igen.

![Bild på Lägg till-meny](https://user-images.githubusercontent.com/54808837/65305764-3aca1900-db84-11e9-8fc0-8c8bd6059e86.png)

Det går även att klistra in text från Word. Grundläggande formatering bibehålls så som rubrik, fet, kursiv osv. 
Bilder kräver ett extra handgrepp för att komma med. Word lagrar bilder internt, så även om bilden refererar till en länk som håller word en lokal kopia. För att komma runt detta problem så högerklicka på bilder och välj _**Formatera bild**_.  Välj därefter den tredje fliken i dialogrutan och ange webbadressen till bilden i fältet _**Description**_. Då kommer bilden att läsas från den adressen när den klistras in. Bilder kommer att läsas från källan i originalstorlek och anpassas efter användarens skärmstorlek, därför kommer inte layoutformatering för text och bild inte ha någon effekt när det överförs från Word.

![Bild på Formatera Bild](https://user-images.githubusercontent.com/54808837/65306161-099e1880-db85-11e9-9762-b75fdb0b4f3a.png)

Ordningen för kapitel ändras med pil-ikonerna.

Tryck på knappen _**Flytta**_ för att flytta ett kapitel till ett annat kapitel, även kapitlets eventuella underkapitel kommer att flyttas med.

![Bild på Flytta-knapparna](https://user-images.githubusercontent.com/54808837/65306230-38b48a00-db85-11e9-966b-da59fbdbceef.png)

Klicka på det kapitel dit du vill att aktuellt kapitel skall flyttas.

![Bild på kapitlet man vill flytta till](https://user-images.githubusercontent.com/54808837/65306408-947f1300-db85-11e9-97fe-e92cc4b3ea33.png)

Underkapitel läggs till ett kapitel och syns efter kapitlets text-del.

![Bild på synliga nya underkapitlet](https://user-images.githubusercontent.com/54808837/65306499-c7c1a200-db85-11e9-88d5-ddc8bbf04ead.png)

Kapitel kan kopplas till en karta genom att trycka på knappen _**Kartinställningar**_ och sedan välja de lager som ska vara synliga i kartan.

Markera de lager som skall vara synliga i kartan och ställ in zoomnivå och placering. 

![Bild på karta för inställningar av synliga lager m m](https://user-images.githubusercontent.com/54808837/65306608-140ce200-db86-11e9-8f5c-1e05afc12247.png)

Dessa inställningar kommer göra så att vald kartbild blir ett bokmärke till det kapitlet. På samma sätt kommer kapitlet att vara en länkas till de lager där det förekommer. Ett kartskikt kan alltså förekomma i flera kapitel. Har kapitlet ingen karta så visas heller ingen bokmärkeslänk. Nedan visas en bild där kapitlet Riksintresse har en bokmärkeslänk.

![Bild på kapitel med bokmärkeslänk](https://user-images.githubusercontent.com/54808837/65306723-64843f80-db86-11e9-94c1-c3784294dd0a.png)

Byt namn på ett kapitel genom att trycka på knappen _**Byt namn**_, ange därefter nytt namn för kapitlet och tryck på _**OK**_.

![Bild på meny för Byt namn](https://user-images.githubusercontent.com/54808837/65306844-b331d980-db86-11e9-9272-ce952c7ab4ed.png)

Tryck på knappen _**Ta bort**_ för att radera kapitlet.

**OBS! När ett kapitel raderas försvinner också dess underkapitel.**
</details>

