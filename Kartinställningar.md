Funktionen för Kartinställningar används för att skapa och hantera vald karta. Inställningarna kan göras med hjälp av funktionens fyra undermenyer: Lagermeny, Ritordning, Inställningar och Verktyg. 

![image](https://user-images.githubusercontent.com/54808837/153902687-b92b905b-ee50-49bf-8e91-9aa89ed40487.png)

## Lagermeny
<details>
  <summary>Lagermeny</summary>

Finns mer detaljerat beskrivet på wikisidan [[Lagerhantering|Lagerhantering]] och där i nedersta avsnittet "Konfiguration av karta".

</details>

## Ritordning
<details>
  <summary>Ritordning</summary>
Drag och släpp lager för att redigera ritordningen. Det lager som syns överst i listan är också det lager som överlappar alla andra lager i listan.

</details>

## Inställningar

<details>
  <summary>Inställningar</summary>

Här anges titeln för kartan, zoom-begränsningar, extent, kartinteraktioner, cookie-hantering och färginställningar för kartan m.m.
### Titel och grundinställningar för kartvisning
I exempelbilden nedan finns några värden som är satta för Uddevalla kommunkarta.

![image](https://user-images.githubusercontent.com/54808837/154020284-acb899dc-d3e6-46b8-a2bb-d5e0fd6a6366.png)

### Kartinteraktioner
Från och med version 3.8, så finns inställningar för hur användaren kan interagera med kartan som t ex zoomning med dubbel-klick, scroll-hjulet på musen etc. På grund av en bugg i Admin så är inga av dessa föraktiverade (ibockade), vilket gör att användaren då varken kan zooma eller förflytta sig i kartan. Bilden nedan visar vilka som normalt bör vara aktiverade.

På [OpenLayers-dokumentation](https://openlayers.org/en/latest/apidoc/module-ol_interaction.html#.defaults) finns detaljer kring vad varje inställning gör.

![image](https://user-images.githubusercontent.com/54808837/154228382-4db9177d-ed39-4719-8e72-bd64d52349ac.png)

Några kommentarer om inställningarna:
* _Interact only when the map has the focus_ bör normalt **inte** vara aktiverad eftersom det då kräver att användaren måste klicka på kartan för att kunna zooma eller förflytta sig i denna.
* _Pinch_ ("grepp") är när man använder tumme och pekfinger samtidigt för zoom eller rotation i kartan på en surfplatta eller mobil. Om man t ex har en karta som mest används för visningar på en storbildsskärm, bör pinch-interaktioner vara avaktiverade. Då slipper man att kartan "ofrivilligt" roteras eller visas skevt etc.

</details>

## Verktyg

<details>
  <summary>Verktyg</summary>

Här skrivs inställningar för respektive kartverktyg in. Genom att klicka på valt verktyg så öppnas en meny för detta verktygs inställningar upp. Börja med att bocka i "Aktiverad", annars kommer aldrig verktyget att läggas till i kartan. Ange sedan fönsterinställningar och övriga inställningar som ska göras. Glöm inte sen att spara dina inställningar efter hand.

</details>