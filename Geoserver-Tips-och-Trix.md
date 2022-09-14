# Bakgrund
Geoserver är en av möjliga plattformar för HAJK.

# Administration

# Stilar med SLD
## Överföring av Geoserver-stilar från utvecklings till produktionsmiljö
 (Lämpligt t ex då många stilar ska överföras, för att slippa göra detta "manuellt" (copy-paste) för varje stil genom geoserver användargränssnittet).

_**Notera:**_ Innan detta görs, bör man förstås ha tillgång till en backup av stilfilerna i produktionsmiljön, ifall något skulle gå snett.

	1. Öppna Windows uforskare eller CMD-fönstret i utvecklingsmiljön. Kopiera önskade Geoserver stilfiler (sld- _**och**_ xml- samt ev pngfiler) från katalogen geoserver_data\styles till motsvarande katalog i produktionsmiljön.
	2. Starta om Geoserver i produktionsmiljön, t ex genom Apache-servicen (om denna används)
	3. Nu ska dessa styles synas i användargränssnittet och fungera i Geoserver i produktionsmiljön
	4. Koppla stilarna till resp lager (publicering) om detta inte gjorts tidigare. Detta måste fortfarande göras manuellt genom geoservers användargränssnitt


## Fler tips ##
Det finns många olika tips på hur man kan få fram olika stilar i SLD-filer.
Nedan några länkar:
* [SLD Styling - ingångssida](https://docs.geoserver.org/stable/en/user/styling/sld/index.html)
* [Patterns and Hatches - mönster och skraffering från GeoSolutions](https://docs.geoserver.geo-solutions.it/edu/en/pretty_maps/patterns_dash_arrays.html)
* [Point Stacker - klustrade punktsymboler med antal-siffror](https://docs.geoserver.org/latest/en/user/styling/ysld/reference/transforms.html#point-stacker)