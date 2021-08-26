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

</details>