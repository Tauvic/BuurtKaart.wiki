# Het systeem in het kort

* De data word periodiek verzameld en bijgewerkt (bijvoorbeeld één keer per jaar)
* De data word in een lokale database opgeslagen voor bewerking
* Vanuit de database worden overzichten gemaakt
* De overzichten kunnen worden getoond in QGIS
* Met QGIS kan je analyses doen en kaarten maken
* Vanuit QGIS maak je rapportages die je kan delen
* De overzichten van deze en andere gemeentes kunnen gedeeld worden via een web dashboard (ArcGIS Online)

# Definities

Wat is een speelterrein en wat is van belang
* Speelterrein is plek waar je kan spelen 
* De locatie is belangrijk en het oppervlak
* Hoe gaan we om met minimale speelterrein beschrijving
* Hoe complex kan een speelterrein zijn?

Beschrijving:
* De eenvoudigste vorm is een punt locatie zonder vorm en oppervlakte nul (we nemen dan een cirkel van 3 meter rond een verondersteld speeltoestel)
* De meest voorkomende vorm is een vlak (we hebben de omtrek in kaart gebracht en daarmee de locatie en oppervlakte)
* De meest uitgebreide vorm zijn meerdere speelvlakken die bij elkaar in de buurt liggen. Denk hierbij aan een speelterrein doorsneden door een weg, pad of water. Dit is dan toch één speelterrein omdat we dat zo willen zien en er daarom één naam aan geven.

# De techniek

## Parameters

| Parameter  | Waarde | Omschrijving |
| ------------- | ------------- | ------------- |
| p_gemeente  | Ermelo  | Gemeente |
| p_kind_gewenst  | 30  | Maak speelterrein als er minstens zoveel kinderen zijn |
| p_kind_minimum  | 15  | Behoud speelterrein tot het aantal kinderen onder deze waarde daalt |
| p_kind_leeftijd1  | 6  | doelgroep 1 (voor basis school leeftijd) |
| p_kind_leeftijd2  | 12  | doelgroep 2 (basis school leeftijd) |
| p_kind_bereik1 | 100 | 0-6 jaar 100 meter
| p_kind_bereik2 | 300 | 7-12 jaar 300 meter
| p_kind_bereik3 | 1000 | 12-17 jaar 1000 meter |
| p_terrein_punt | 3 | Zet puntlocaties om in een rond terrein met straal van 3 meter |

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

## Data model

* Dimensional modeling: https://www.guru99.com/dimensional-model-data-warehouse.html
* Ter inspiratie allerlei data van de stad Amsterdam: https://maps.amsterdam.nl/open_geodata/

Idee: Neem contact op met Amsterdam over een buurtkaart met speelterreinen

Vragen:
* Huidige situatie:
  * Hoeveel speelterreinen zijn er in mijn gemeente, wijk, buurt?
  * Hoeveel speelruimte is er voor de kinderen in deze wijk (vierkante meter)?
  * Welke voorzieningen zijn er op de speelterreinen (toestellen, ondergrond, beplanting, verlichting, omheining, veiligheid, toezicht)
  * Hoeveel kinderen kunnen op dit speelterrein spelen?
  * Heeft dit speelterrein last van hondenpoep?
  * Hoeveel kinderen van 0-6 jaar hebben goede toegang (afstand) tot een speelterrein in deze wijk?
  * Waar wonen kinderen van 0-6 jaar die geen goede toegang hebben tot een speelterrein in deze wijk?
  * Welke buurt heeft het meeste/minste te bieden aan kinderen? 
  * Is de hoeveelheid speelruimte evenredig en eerlijk verdeeld?
* Analyse en verbetering:
  * Voldoet de huidige situatie aan de normen en richtlijnen?
  * Zijn er nog meer geschikte locaties beschikbaar om te spelen?
  * Hoe kunnen we de beschikbare ruimte beter inrichten met het huidige budget
  * Hoe kunnen we meer doen met minder budget

Doel: wie, wat, waar, wanneer, waarom

Dimensie
* gebied: gemeente - wijk - buurt - leefgebied
* doelgroep leeftijd: 0-6 ,6-12 , 12-17 jaar
* doelgroep ***: vast nog wel meer 
* voorziening: speeltuin, bank, picknicktafel, afvalbak, hondenuitlaatgebied

Objecten: mensen, gebied, dingen op straat, budget

Feiten:
* aantal (speelterreinen, mensen)
* oppervlakte (terrein)
* kwaliteit (schaal: [onvoldoende, voldoende, goed])
* financieel (kosten aanleg, onderhoud)

Bron: Spacialite database

Metadata: SELECT * FROM pragma_table_info('terrein') 

## Tabel gebied1

| Veld  | Omschrijving |
| ------------- | ------------- | 
| kind 0-15 | Totaal aantal kinderen 0-15 jaar |
| kind_speel | Aantal kinderen dat toegang heeft tot een speelterrein |
| kind_perc | Percentage kinderen dat toegang heeft tot een speelterrein |
| kind_oppervlakte | Speelruimte per kind |
| terrein_aantal | Aantal speelterreinen |
| terrein_percentage | Percentage oppervlakte terreinen tov bewoond |
| oppervlakte_terrein | totaal oppervlakte speel terrein |
| oppervlakte_bewoond | totaal oppervlakte bewoond |
| oppervlakte_totaal | totaal oppervlakte |
| terrein_beschikbaar| totaal aantal beschikbare speellocaties (potentieel + in gebruik ) |

# Tabel terrein

**Terrein**
| cid | name | type | notnull | dflt_value | pk | 
| --- | --- | --- | --- | --- | --- |  
| 0 | id | INTEGER | 0 | None | 1 | 
| 1 | geom | MULTIPOLYGON | 0 | None | 0 | 
| 2 | osm_way_id | BIGINT | 0 | None | 0 | 
| 3 | name | TEXT | 0 | None | 0 | 
| 4 | operator | TEXT | 0 | None | 0 | 
| 5 | ref_gem | TEXT | 0 | None | 0 | 
| 6 | access | TEXT | 0 | None | 0 | 
| 7 | surface | TEXT | 0 | None | 0 | 
| 8 | leisure | TEXT | 0 | None | 0 | 
| 9 | landuse | TEXT | 0 | None | 0 | 
| 10 | lit | TEXT | 0 | None | 0 | 
| 11 | barrier | TEXT | 0 | None | 0 | 
| 12 | sport | TEXT | 0 | None | 0 | 
| 13 | min_age | BIGINT | 0 | None | 0 | 
| 14 | max_age | BIGINT | 0 | None | 0 | 
| 15 | image | TEXT | 0 | None | 0 | 
| 16 | description | TEXT | 0 | None | 0 | 
| 17 | other_tags | TEXT | 0 | None | 0 | 

# Data verwerking

## Bereken leefgebied (koekjesvorm methode)

* Maak een samenvatting van alle wegen klasse1 en 2, spoorwegen en barrieres
* Leg deze over het grondgebied van de gemeente en stamp de gebieden uit

# GIS
We maken gebruik van Coordinate Reference System EPSG:28992 Amersfoort / RD New. Dit is een bij gemeenten veel gebruikt CRS en hiermee rekenen we in meters in plaats van graden.

Databronnen
* OpenStreetMap (straten, wegen, speelterreinen)
* CBS voor gebied en statistiek
  * CBS Gemeenten (https://geodata.nationaalgeoregister.nl/cbsgebiedsindelingen/wfs?request=GetCapabilities&service=WFS)
  * CBS Wijken en Buurten 2020 (https://geodata.nationaalgeoregister.nl/wijkenbuurten2020/wfs)
  * [CBS 100 bij 100m statistieken (bestand per jaar)](https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/kaart-van-100-meter-bij-100-meter-met-statistieken)

Idee: Gaan we de historische ontwikkeling en toekomst in kaart brengen? Met name de bevolkingsontwikkeling.

https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/gemeente/gemeenten-en-regionale-indelingen/hulpbestanden-tijdreeksen
