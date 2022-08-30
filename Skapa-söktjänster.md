_Detta dokument är främst giltigt för Hajk 3.5 och framåt._

Du kan skapa egna söktjänster genom att använda WFS-tjänster från geoserver. För att ställa in användningen i verktyget Sök, se mer på wikisidan [[Sök|Sök]].

Söktjänster är de sk WFS-tjänster som användaren kan använda genom att ange en söktext i sökfältet eller genom att använda någon av de spatiala sökverktyg i kartan. Se mer i [Guide för sökverktyget](https://github.com/hajkmap/Hajk/files/6276475/Guide_sok_HenrikH.pdf) som också finns tillgänglig på Hajks välkomstsida.

![Bild på sökfunktioner i kartan](https://user-images.githubusercontent.com/54808837/120659259-7b67e400-c486-11eb-95c2-9d0606285525.png)

## Konfigurera verktyget
<details>
<summary>Konfigurera verktyget</summary>


Öppna fliken "Söktjänster" i Hajk Admin.

![Bild på Hajk Admin-fliken Söktjänster](https://user-images.githubusercontent.com/54808837/120655402-f0391f00-c482-11eb-83a5-ad57ea34d906.png)

För att välja vilken WFS-tjänst klicka först på **Ladda lager** för att få fram listan på tillgängliga sådana. 

Välj den WFS-tjänst du vill använda (det går inte att använda flera). 

Ange sedan ett visningsnamn. 

I inforutan anger du vilka attribut som ska visas och hur. Använd helst MarkDown-kod (undvik HTML). Attributfälten som ska användas anges inom klamrar, t ex _{trakt}_. 

Längre ner kan man ange det attributfält som ska användas vid sökningen, det attributfält som ska visas och namnet på geometrifältet (oftast _geom_)

![Bild på Lägg till WFS-tjänst](https://user-images.githubusercontent.com/54808837/120658715-f5e43400-c485-11eb-82ea-714999f3348c.png)


Klicka på **Spara** när du är nöjd.

## Mer om visningsfält och kort visningsfält
När en söktjänst sätts upp är det viktigt att förstå hur de olika inställningarna påverkar Hajks grässnitt. Därför går vi nedan igenom ett exempel.

Utgångsläget är att vi ställer in att **ett lager ska ha tre visningsfält samt ett kort visningsfält**:
![Skärmavbild 2022-08-30 kl  10 32 25](https://user-images.githubusercontent.com/110222/187389934-0c55b31e-545c-4771-97a6-82423679ae7a.png)

Kort visningsfält kommer att **visas i kartan intill sökresultatet i ett tidigt läge**, vilket förutsätter att inställningen __Rita ut alla sökträffar i kartan automatiskt__ är aktivt för den valda kartan (detta ställs in i inställningarna för Sökverktyget under respektive karta).

När resultatlistan visas i listvyn (dvs med samtliga träffar synliga - ej detaljvy för en träff) kommer användaren kunna **se de korta visningsfälten i kartan** samtidigt som **de vanliga visningsfälten kommer utgöra etiketterna i resultatlistan**:

![Skärmavbild 2022-08-30 kl  10 28 47](https://user-images.githubusercontent.com/110222/187391017-4637893d-05ce-4f38-84a3-5c2652cd2563.png)

Om användaren väljer att klicka sig in på ett resultat så kommer etiketten i kartan för det valda sökresultatet att omvandlas från kort visningsfält till att istället visa de "vanliga", långa, visningsfälten:
![Skärmavbild 2022-08-30 kl  10 30 54](https://user-images.githubusercontent.com/110222/187391299-2c541024-a45d-458f-88a9-b2c51f42031b.png)

Med hjälp av dessa två inställningar kan man bygga mycket anpassade kartor med hög flexibilitet av vad som visas eller döljs för användaren, utifrån behoven för respektive karta och lager.
</details>