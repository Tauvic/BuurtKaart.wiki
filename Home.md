# Parameters

| Parameter  | Waarde | Omschrijving |
| ------------- | ------------- | ------------- |
| p_gemeente  | Ermelo  | Gemeente |
| p_kind_minimum  | 15  | Behoud speelterrein tot aantal onder deze waarde daalt |
| p_kind_leeftijd1  | 6  | voor basis school leeftijd |
| p_kind_leeftijd2  | 12  | basis school leeftijd |
| p_kind_bereik1 | 100 | 0-6 jaar 100 meter
| p_kind_bereik2 |300 | 7-12 jaar 300 meter
| p_kind_bereik3 |1000 | 12-17 jaar 1000 meter |

# Kaart lagen

De kaart bestaat uit een aantal kaartlagen. De volgorde is van belang voor een goede visualisatie.
De onderste laag is de achtergrond gebaseerd op OpenStreetMap.

* Barrier
* Terreinen
  * Terrein
  * Terrein_object
  * Terrein_1
  * Terrein_2
  * Terrein_3
* Wegen
  * Klasse1
  * Klasse2
  * Overig
  * Spoor
* CBS Statistiek
  * CBS Statistiek
  * CBS Buurten
  * CBS Gemeenten
* BGT Functie
  * BegroeidTerreindeel
  * Functioneelgebied
* Gebied_1
* OpenStreetMap

# GIS
We maken gebruik van Coordinate Reference System EPSG:28992 Amersfoort / RD New. Dit is een bij gemeenten veel gebruikt CRS en hiermee rekenen we in meters in plaats van graden.

Databronnen
* OpenStreetMap (straten, wegen, speelterreinen)
* CBS voor gebied en statistiek
  * CBS Provincie is dit nodig ??
  * CBS Gemeenten (https://geodata.nationaalgeoregister.nl/cbsgebiedsindelingen/wfs?request=GetCapabilities&service=WFS)
  * CBS Wijken en Buurten 2020 (https://geodata.nationaalgeoregister.nl/wijkenbuurten2020/wfs)
  * [CBS 100 bij 100m statistieken (bestand per jaar)](https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/kaart-van-100-meter-bij-100-meter-met-statistieken)

Idee: Gaan we de historische ontwikkeling en toekomst in kaart brengen? Met name de bevolkingsontwikkeling.

https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/gemeente/gemeenten-en-regionale-indelingen/hulpbestanden-tijdreeksen
