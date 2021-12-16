# Het systeem in het kort

* De data word periodiek verzameld en bijgewerkt (bijvoorbeeld één keer per jaar)
* De data word in een lokale database opgeslagen voor bewerking
* Vanuit de database worden overzichten gemaakt
* De overzichten kunnen worden getoond in QGIS
* Met QGIS kan je analyses doen en kaarten maken
* Vanuit QGIS maak je rapportages die je kan delen
* De overzichten van deze en andere gemeentes kunnen gedeeld worden via een web dashboard (ArcGIS Online)

# Begrippen en definities

## Speelterrein

Wat is een speelterrein en wat is van belang
* Speelterrein is plek waar je kan spelen 
* De locatie is belangrijk en het oppervlak
* Hoe gaan we om met minimale speelterrein beschrijving
* Hoe complex kan een speelterrein zijn?

Beschrijving:
* De eenvoudigste vorm is een punt locatie zonder vorm en oppervlakte nul (we nemen dan een cirkel van 3 meter rond een verondersteld speeltoestel)
* De meest voorkomende vorm is een vlak (we hebben de omtrek in kaart gebracht en daarmee de locatie en oppervlakte)
* De meest uitgebreide vorm zijn meerdere speelvlakken die bij elkaar in de buurt liggen. Denk hierbij aan een speelterrein doorsneden door een weg, pad of water. Dit is dan toch één speelterrein omdat we dat zo willen zien en er daarom één naam aan geven.

## Leefgebieden

## Kaart lagen

De kaart bestaat uit een aantal kaartlagen. De volgorde is van belang voor een goede visualisatie.
De onderste laag is de achtergrond gebaseerd op OpenStreetMap.

* Terreinen
  * Terrein (speelterrein)
  * Terrein_object (speeltoestellen, bank, picknicktafel)
  * Terrein_1 (bereik kinderen)
  * Terrein_2
  * Terrein_3
* Wegen
  * Barrier (handmatig bepaalde barrière)
  * Klasse1 (druk)
  * Klasse2 (heel druk)
  * Overig (30km, voet en fietspaden)
  * Spoor
* CBS Statistiek
  * CBS Statistiek
  * CBS Buurten
  * CBS Gemeenten
* BGT Functie
  * Functioneelgebied (speelterrein, uitlaatgebied)
  * BegroeidTerreindeel (gras, bos)
  * OnbegroeidTerreindeel ??? (zand, tegels, braakliggend)
* Gebied_1
* OpenStreetMap