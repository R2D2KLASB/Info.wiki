# Inleiding

Dit is de inleiding voor de module van speech to text. In onderstaande delen zal u kunnen lezen welke design keuzes we gemaakt hebben, wat we hebben geprobeerd en waar we momenteel staan. Dit zal enkele sprint weer worden aangepast tot het einde van het project. Naast deze documentatie zal er ook in de code zelf gebruik worden gemaakt van doxygen zodat daar te zien is wat iedere functie doet. 

# Documentatie
We hebben meerdere branches op de Github. 1 hiervan is bedoeld voor het opnemen van de stem en deze dmv de microsoft API om te zetten naar een tekst. Dit wordt van een json format geswitch naar een string. Dit wordt vervolgens omgezet tot Gcode. 
Deze Gcode wordt vervolgens gestuurd naar de teken robot. 

Deze Json string zal worden omgezet naar de Gcode wat vervolgens in een node wordt gezet. Deze Gode zal worden gestuurd in een string naar de teken robot. 
# Design keuzes
## API
In eerste instantie hebben we geprobeerd de API van Google te gebruiken voor het daadwerkelijk omzetten van de text. Echter kwamen we erachter dat de API van Microsoft makkelijker werkt. Beide waren aan te roepen met de CURL library. 
## input keuze
Voor het opnemen van de stem hebben wij gekozen voor Portaudio. Deze werkt namelijk op windows en linux. Tevens kan je hierbij meerdere geluids channels gebruiken. Echter zullen wij dit waarschijnlijk niet nodig hebben.

## Joystick keuzes:
We hebben gekozen om de joystick aan te sluiten via een arduino. Hiervoor is gekozen omdat we het anders via de matrix header moesten doen.
Hier zouden we slechts 6 pins beschikbaar hebben waar geen van 5V uitgeeft. Wij zouden dan 1 pin standaard hoog moeten zetten en de met de overige 5 pins 6 buttons (4 voor de joystick 2 voor de knoppen) moeten uitlezen. Doordat 2 buttons dan dezelfde funtionaliteit zouden moeten hebben hebben we ervoor gekozen om het te doen op een arduino. Dit leverd helaas meer werk op omdat we de arduino willen gebruiken die ook gebruikt wordt voor het schermpje van hardware. 1 Arduino moet dus 2 verschillende seriele bussen aansturen. 

## Matrix keuze: 
De matrix is gekozen voor de grote. Origineel was dit niet de juiste, we wilde namelijk een met een hogere pixel density. 
Door een fout aan onze kant is eentje besteld van 32*16 pixels besteld. Hierdoor zullen de animaties minder detaills hebben. 

## Spraak (zeeslag):
We hebben ervoor gekozen dat de speler het volgende moet zeggen “letter %a cijfer %b”. Anders kan pakt hij te vaak verkeerde waarde door al het achtergond geluid. Tevens probeerd hij bij de ‘d’ in enige combi met een cijfer er vaak ’de’ van te maken. Hierdoor is het niet te achterhalen welke positie de speler wil schieten. 
Op deze manier is dat dus wel mogelijk dit zullen we dan ook aan spelers uit moeten leggen. Dit zal gedaan worden door middel van een spel instructie.

# Stand van zaken
We zijn bezig om alle animaties op de martix te krijgen. 
Daarnaast wordt er gewerkt, in samenwerking met mensen van hardware, om de joystick verplaatsingen op het schermpje te zien krijgen.
