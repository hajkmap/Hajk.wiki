# Bakgrund

PostGIS (som egentligen är namnet på spatialtillägget till PostgreSQL) är en av möjliga databaser för HAJK.

# Administration
För att administrera PostGIS-databaser behöver man ha ett bra adminstrationsverktyg, som t ex _pgAdmin_ eller _DBeaver_. PgAdmin följer oftast med i samband med att man installerar PostgreSQL. DBeaver anses kanske vara ett lite mer allroundverktyg men är lite svårare att lära sig, men det är en smak sak.

# Tips

## Behörigheter
För att HAJK och t ex Geoserver ska fungera mot PostGIS tabeller är det viktigt att de har fått rätt och tillräckliga behörigheter. Detta gäller även t ex _sekvenser_ (sequence - funktion för att generera nya objekt-id) och _vyer_ (views). Om man exempelvis använder HAJKS editeringsverktyg för att skapa nya objekt, måste objektets tabell och sekvens ha redigeringsrättighet. Undvik dock att låta HAJK/geoserver använda _postgres_ (databas-administratörskontot) som användare mot PostGIS, eftersom denna kan göra "allt" med databasen. Använd hellre ett anpassat redigeringskonto som i princip endast tillåts skriva och läsa i avsedda scheman och tabeller.