# Speelterreinen

Speelterreinen zijn van belang voor kinderen om te kunnen spelen, maar ze kunnen ook dienen als ontmoetingsplaats voor volwassenen.
We willen een overzicht waar de speelterreinen zijn, de kwaliteit en de beschikbaarheid om er te kunnen spelen.

<img src="https://tauvicr.files.wordpress.com/2021/11/qgis_buurtkaart.png" align="right" width="500" alt="Overzichtkaart">

Vragen en informatie behoefte:
* waar zijn speelterreinen en voor welke doelgroep (0-6, 6-12, 12-17 jaar)
* zijn de speelterreinen goed en eerlijk verdeeld over de gemeente
* hoe is de bereikbaarheid voor kinderen (hoeveel hebben wel/geen toegang)
* hoe kunnen we de situatie goed en efficiënt verbeteren als dat nodig blijkt te zijn

Wat we nodig denken te hebben:
* Overzichtskaart met de locaties van speelterreinen en hun kenmerken
* Overzicht van de kwaliteit, de bereikbaarheid voor diverse doelgroepen

Ik ga uit van de richtlijnen in Handboek spelen met ruimte: (Normen opgesteld VNG, Jantje beton) en de Handleiding bij Rotterdamse norm.

De speelterreinen in de gemeente Ermelo staan nu op OpenStreetMap je kan ze nu ook makkelijk terug vinden in Mapcomplete en met de gratis OSMAnd App. Een eerste versie van een drie dimensionale kaart toont de buurt vanuit het gezichtpunt van een kind. Zo kan je al goed een indruk krijgen van de bereikbaarheid en de verdeling. Het gebied is opgedeeld in barriére gebieden volgens de richtlijnen.

Ik werk nu aan het nog duidelijker maken van de bereikbaarheid door visualisatie.

![kaart](https://tauvicr.files.wordpress.com/2021/11/qgis_buurtkaart.png | width=300) 



Als voorbeeld beschrijf ik hoe je de speelvoorzieningen in de wijk kan inventariseren en vergelijken met de norm om hiermee verbetervoorstellen op te stellen. 
De kennis die ik heb opgedaan is hiermee beschikbaar voor alle buurtbewoners en wijkverenigingen. Lees: [Breng je buurt in kaart en doe er wat mee](https://tauvicr.wordpress.com/2021/11/20/breng-je-buurt-in-kaart-en-doe-er-wat-mee/)


Bronnen: OpenStreetMap, Basisregistratie Grootschalige Topografie (BGT)

## Welke informatie staat er tot onze beschikking

Faciliteiten en voorzieningen:
* Speelterreinen
* Groenvoorziening en hondenuitlaatplaatsen
* Wegen en paden
* Water: vijvers sloten en kanalen

Inrichting en bevolkingsopbouw:
* CBS Gemeentes
* CBS wijken en buurten
* CBS statistiek 100m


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
