Nya dokumenthanteraren är vidareutvecklad av Göteborgs Stad. Precis som den äldre dokumenthanteraren är den främst avsedd att fungera för översiktsplaner eller liknande tillämpningar. Det är möjligt att lägga till utförliga texter och koppla dessa till ett kartbokmärke. Det går att skapa flera dokument, men en karta kan endast ha ett dokument. Den här nya dokumenthanteraren innehåller fler och bättre funktioner jämfört med den äldre varianten.  

_Denna dokumentation är huvudsakligen giltig för Hajk 3.5 och framåt._

**OBS! Arbete med denna dokumentation pågår f.n**
 
## Användargränssnitt

![Bild på Göteborgs ÖP innehållsförteckning och text](https://user-images.githubusercontent.com/54808837/120623531-17cac000-c460-11eb-9db0-9bed2995fa11.png)

## Bygga upp och redigera dokument

För att skapa ett nytt dokument och anpassa inställningar, se nedan under avsnittet _Administration_.

När du har skapat grunden för ett dokument, så gör du sedan följande för att lägga till kapitel, text och bilder m.m:
 
Klicka på knappen _**KAPITEL**_ för att lägga till en ny rubrik. 
Ange därefter ett namn på kapitlet, tryck sedan på **OK** för att verkställa.

![Bild på Ange kapitelnamn](https://user-images.githubusercontent.com/54808837/120473558-708a5200-c3a7-11eb-94cf-20ec4fb5e70d.png)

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

## Administration

Klicka på knappen _**Skapa nytt dokument**_.

![Bild på knappen Skapa nytt dokument](https://user-images.githubusercontent.com/54808837/120620103-ebfa0b00-c45c-11eb-9ada-1186686aa3ab.png)

Fyll i namn på dokumentet. Namnet får inte innehålla åäö, specialtecken eller mellanslag. Det går inte heller att mata in dessa tecken i formuläret.

![Bild på indatafält för namn på dokumentet.](https://user-images.githubusercontent.com/54808837/120472798-9fec8f00-c3a6-11eb-84d2-a3792165f5df.png)

Välj därefter vilken karta som dokumentet skall kopplas till. Det går att koppla flera dokument till samma karta, men ett kan vara aktiverat åt gången. Gå till fliken _**Kartinställningar > Verktyg > Dokumenthanterare 2.0**_ för att aktivera och sedan ange påföljande inställningar:

![Bild på verktygsaktivering](https://user-images.githubusercontent.com/54808837/120626468-f8816200-c462-11eb-9023-ce964e5c9697.png)

Startdokument: Dokument som ska vara öppet när kartan öppnas. Lämnas tomt om inget dokument ska visas.

Paneltitel: Titel på dokumentverktygets panel. Detta visas högst upp i panelen.

Knapptitel: Text på knapp som öppnar verktyget.

Övriga styr om sökning, utskrift ska vara aktiverade samt vad som ska hända vid klick på kartlänk.

![Bild på Generella inställningar](https://user-images.githubusercontent.com/54808837/120625851-5eb9b500-c462-11eb-8dbf-d002bb1cb65b.png)

Om du vill att innehållsförteckning ska vara aktiverad bockar du i detta samt anger en eventuell titel för denna. Man kan också ange hur många nivåer av innehållsförteckningen som ska visas (default 1).

Nederst i faktarutan kan man styra färgerna för denna. Notera att detta kan åsidosätta dark/light-mode.

![image](https://user-images.githubusercontent.com/54808837/120634876-10a9af00-c46c-11eb-8e93-ce17468873d2.png)

När dessa inställningar är klara är du redo för att lägga till kapitel, text och bilder m.m. SE ovan under avsnittet _Bygga upp och redigera dokument_.