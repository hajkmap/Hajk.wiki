## Användargränssnitt
Utskrift (på klienten) används för att få ut kartan i PDF- eller PNG-format. Klicka på det för 
att få upp utskriftsinställningar och välj område att skriva ut genom att flytta markeringsrutan runt i 
kartfönstret så att den överlappar önskat område. Under fliken med ”Generella inställningar” **(1)**
väljer du format, marginaler, orientering, skala och filformat. Under fliken ”Avancerade inställningar” 
**(2)** anger du titel och textfärg, kommentarer, väljer upplösning och om du vill lägga till norrpil, 
skalstock och logotyp i kartbilden.

![image](https://user-images.githubusercontent.com/54808837/120470078-6cf4cc00-c3a3-11eb-85a5-dd53340eef8e.png)

## Administration
Tänk på att öka minnesanvändningen i GeoServer för WMS om du använder detta verktyg. Utskrifter med hög DPI och SingeTile kräver mycket minne. Standard för GeoServer är 128MB och det är inte säkert det räcker för att alla requests ska returneras korrekt. För att ändra minnesanvändningen i Geoserver:

Logga in i GeoServer > Tjänster > WMS > Gränser för resursförbrukning > Max renderingsminne (KB).

Exempel på inställningar i Hajk Admin:

![image](https://user-images.githubusercontent.com/54808837/120469539-c3153f80-c3a2-11eb-9d7d-dafe939eb0e5.png)
