**Dela**/ **Länk till kartan** skapar en länk med kartans synliga lager, aktuell zoomnivå och utbredning.

## Användargränssnitt

Börja med att zooma in till området du vill dela och tänd de lager du vill ska visas.

Välj verktyget **Dela**. I dialogrutan visas en länk till aktuell karta. Klicka på symbolen till höger för att kopiera länken till urklipp. 

![Dela](https://user-images.githubusercontent.com/51197693/69255909-e7426e80-0bb8-11ea-9e71-f2ae77e48060.png)

Länken kan nu klistras in t ex i ett mail eller i ett dokument, och när man sedan klickar på länken öppnas den aktuella kartan.

## Inbäddning av Hajk i andra webbsidor
Om man väljer **Valfritt: skapa länk till ren karta**, skapas en länk till en karta utan vertyg. Detta kan vara användbart om man vill lägga in en enkel kartbild i en annan webbsida.

Därefter kan Hajk bäddas in med hjälp av en `<iframe>`. 

### Om huvudsidan automatiskt scrollar ner till den inbäddade kartan
Beroende på webbläsare och sida som man bäddar in Hajk i så kan det inträffa att _huvudsidan scrollar ner så att Hajk hamnar i fokus direkt_. Det är ofta något man vill undvika. En lösning (lånad [härifrån](https://stackoverflow.com/questions/6596668/iframe-on-the-page-bottom-avoid-automatic-scroll-of-the-page)) är att se till att `<iframe>`-innehållet är dolt tills det har laddat, därefter gör vi det synligt. Exempel på inbäddningskod:
```html
<iframe
    src="http://hajk.example.com/?m=map_1&x=110045.47067712664&y=6287011.024308603&z=0&l=58,205,100&clean=true"
    title="Karta som visar allt"
    style="display: none"
    onload="this.style.display='block';"
  />
```

## Administration

Verktyget Dela har inga specifika inställningar.
