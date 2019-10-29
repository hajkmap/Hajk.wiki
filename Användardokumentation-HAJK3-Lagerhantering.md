I lagerhanteraren hanterar användaren de lager som finns uppsatta i kartan. Administratören styr vilka lager som ska vara synliga i de olika kartorna. I lagerhanteraren kan användaren även få information om de olika lagerna och om man i kartan använder sig av dokumenthanteraren kan man se i vilka kapitel som ett specifikt lager omnämns i.

## Användargränssnitt
Lagerhanteraren består av två flikar, `Kartlager` och `Bakgrund` (1). Bakgrundslagerna ligger alltid längst bak i kartan och det går bara att ha tänt ett åt gången. Det går heller inte att infoklicka på dessa lager i kartan.
De vanliga kartlagerna kan ligga enskilt i lagerhanteraren eller vara indelade i grupper och undergrupper (2). Administratören kan ställa in om hela gruppen ska kunna tändas på en gång eller om endast de enskilda lagerna i en grupp kan tändas/släckas.

På ett lager kan det, beroende på om administratören lagt till det, finnas en ikon för mer information (3). Detta kan vara lite enklare metadata samt länk till hemsida/dokument med mer information (4). Om dokumenthanteraren är aktiverad i kartan visas även länk till de kapitel som är kopplade till lagret (5).

Det finns även möjlighet att se teckenförklaring samt ställa in transparens på ett lager genom att trycka på inställningsknappen på lagret (6). Om administratören skapat lagret som ett vektorlager och aktiverat filterfunktionaliteten så finns det möjlighet för användaren att skapa filter för att påverka vilka objekt som visas i kartan (7).

![1_2](https://user-images.githubusercontent.com/3994163/67282931-032bf500-f4d3-11e9-9423-bf6b0703b201.png)
![2](https://user-images.githubusercontent.com/3994163/67182987-ab14c600-f3e0-11e9-82ed-8089e6258615.png)

## Administration
Konfiguration av lagerhantering sker i två steg i olika flikar i administrationsgränssnittet, `Lager` och `Kartor`. I första fliken definieras lagren upp och i andra fliken läggs lagren till i de kartor där användaren ska kunna se lagret. Där definieras även lagerstrukturen med grupper och undergrupper upp.

### Konfiguration av lager
I fliken `Lager` konfigureras inställningar på de enskilda lagren upp. För att sätta upp ett nytt lager börjar man med att välja lagertyp i rullisten `Välj lagertyp` (1). Beroende på vilken typ man valt får man olika inställningsmöjligheter.

![3](https://user-images.githubusercontent.com/3994163/67185137-748d7a00-f3e5-11e9-8e52-95144660e044.png)

**WMS-LAGER**

**Url**

Länk till den server och wms-service som ska användas. Exempel med Geoserver: `https://domannamn.se/geoserver/wms`. HAJK lägger sedan automatiskt till `?service=WMS&request=GetCapabilities` för att hämta alla tillgängliga tjänster. För att få upp listan med tillgängliga lager och fortsätta konfigurationen så trycker man på knappen Ladda lager.

**Version**

Version av WMS som ska efterfrågas mot servern. Välj mellan `1.1.1` och `1.3.0`. `Single tile` går endast att välja vid `1.1.1`. Vid `Single tile` hämtas hela kartfönstrets utbredning som en tile i en fråga mot servern, istället för att skicka multipla förfrågningar för mindre tiles.

**Välj lager**

Bocka i ett eller flera wms-lager som ska ingå i ditt nyskapade lager. Väljer du flera lager kommer det automatiskt att skapas en lagergrupp i lagerhanteraren som användaren ser. 

**Inställningar för lager**

![4](https://user-images.githubusercontent.com/3994163/67783842-1eff4000-fa6b-11e9-878e-e5d961ff4180.png)
