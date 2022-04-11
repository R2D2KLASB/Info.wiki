# Inleiding

Dit is de inleiding voor de module van speech to text. In onderstaande delen zal u kunnen lezen welke design keuzes we gemaakt hebben, wat we hebben geprobeerd en waar we momenteel staan. Dit zal enkele sprint weer worden aangepast tot het einde van het project. Naast deze documentatie zal er ook in de code zelf gebruik worden gemaakt van doxygen zodat daarte zien is wat iedere functie doet.

# Documentatie
We hebben meerdere branches op de Github. 1 hiervan is bedoeld voor het opnemen van de stem en deze dmv de microsoft API om te zetten naar een tekst. Momenteel staat dit nog in een Json format. 

Tevens hebben we een branch voor het omzetten naar Gcode. Hier moet de input deze eerder genoemde json string zijn. Wij zijn momenteel we nog aan het wachten totdat we weten hoe groot de letters gaan zijn. 

Deze Json string zal worden omgezet naar de Gcode wat vervolgens in een node wordt gezet. Deze Gode zal worden gestuurd in een string naar de teken robot. 
# Design keuzes

In eerste instantie hebben we geprobeerd de API van Google te gebruiken voor het daadwerkelijk omzetten van de text. Echter kwamen we erachter dat de API van Microsoft makkelijker werkt. Beide waren aan te roepen met de CURL library. 

Voor het opnemen van de stem ehbben wij gekozen voor Portaudio. Deze werkt namelijk op windows en linux. Tevens kan je hierbij meerdere geluids channels gebruiken. Echter zullen wij dit waarschijnlijk niet nodig hebben.

Op het moment van schrijven is het plan om deze bovengenomende libraries en API werkend te krijgen op een Raspberry Pi. Wij hebben hiervoor gekozen omdat wij liever niet een van onze laptops in de bibliotheek hebben staan. Tevens heeft het programma niet zoveel rekenkracht nodig om te functioneren.    

# Stand van zaken
Momenteel hebben we een stuk code om de spraak naar een json regel waar in de gesproken tekst staat. 
Daarnaast hebben we een stuk code waarmee deze tekst omgezet kan worden tot Gcode. Hier zijn we enkel nog aan het wachten totdat we weten hoe groot de letters ongeveer zijn voordat we alle letters zelf kunnen invoeren. 

# Voorgaand Werk

