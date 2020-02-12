## Användargränssnitt
Test
## Administration
Här nedan förklaras de plugin-specifika inställningar som ställs in i HAJK:s administrationsgränssnitt.
Sorteringsordning
Default 0. Hantering av överlappning av fönster. Ju högre siffra desto längre bak i "ritordningen".
Verktygsplacering

Fönsterplacering
Placering av verktygets fönster. Anges som antingen 'left' eller 'right'.
Fönsterbredd
Bredd i pixlar på verktygets fönster. Anges som ett numeriskt värde. Lämna tomt för att använda standardbredd.
Här kan man ge en beskrivning av vad dokumentet innehåller. Sammanfattningen visas i verktygets fönster.
Länk till tjänst t ex: https://karta.se/mapservice/informative/load
Länk till export t ex: https://karta.se/mapservice/export/document
Virtuell mapp till tjänst t ex: https://karta.se/mapservice/temp/
Den sista mappen "temp" ska skapas i mappservice-mappen och den användare som IIS körs av behöver skrivrättigheter till denna. Det är här utskriften, i form av en Pdf-fil, temporärt hamnar som användaren sedan kan ladda ner och skriva ut.