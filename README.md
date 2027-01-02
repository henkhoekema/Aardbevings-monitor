# 🌍 KNMI Aardbevingenmonitor

Een projectje voor het automatisch volgen en bewaken van aardbevingen in Nederland, Duitsland en België.

De KNMI Aardbevingenmonitor haalt periodiek aardbevingsgegevens op via de KNMI-databron en verwerkt uitsluitend gebeurtenissen die als echte aardbeving zijn geregistreerd. Andere gebeurtenissen, zoals explosies en steengroeveactiviteiten, worden buiten beschouwing gelaten.

Als referentielocatie wordt Enschede gebruikt. Van iedere geregistreerde aardbeving worden onder andere de magnitude, diepte, locatie en afstand tot Enschede bepaald.

### Referentielocatie aanpassen

De afstand tot een aardbeving wordt berekend aan de hand van de geografische coördinaten van de referentielocatie.

Wil je een andere woonplaats gebruiken? Pas dan in het KNMI-script de volgende twee regels aan:

```yaml
{% set lat1 = 52.22 * pi / 180 %}
{% set lon1 = 6.89 * pi / 180 %}
```

Vervang de getallen door de breedtegraad (latitude) en lengtegraad (longitude) van de gewenste plaats. De overige afstandsberekening hoeft niet gewijzigd te worden.
Pas daarnaast de plaatsnaam in het dashboard en de meldingen aan, zodat deze overeenkomt met de nieuwe referentielocatie.

### Monitoring en analyse

Het dashboard geeft inzicht in:

- Tijdstip en locatie van de laatst geregistreerde aardbeving.
- Magnitude en diepte.
- Afstand tot de referentielocatie.
- Aantal aardbevingen binnen de ingestelde meetafstand.
- Sterkste geregistreerde magnitude.
- Historische ontwikkeling van magnitude en afstand.

### Instelbare bewaking

De gebruiker kan zelf de meetafstand, minimale magnitude en registratieperiode instellen. Daarnaast kunnen meldingen voor nieuwe aardbevingen worden in- en uitgeschakeld.
Bij een nieuwe aardbeving die aan de ingestelde voorwaarden voldoet, kan automatisch een melding verstuurd worden.

### Automatische gegevensverwerking

De KNMI-gegevens worden verwerkt met een script. Een aanvullende automatisering voert dit script na een herstart opnieuw uit. Hierdoor worden de actuele waarden in de helpers hersteld.

## Licentie

Dit project is beschikbaar onder de Creative Commons
Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

Je mag dit project gratis gebruiken, kopiëren, aanpassen en delen,
mits je Henk Hoekema als oorspronkelijke maker vermeldt.

Commercieel gebruik is niet toegestaan zonder voorafgaande
schriftelijke toestemming.

Licentievoorwaarden:
https://creativecommons.org/licenses/by-nc/4.0/




