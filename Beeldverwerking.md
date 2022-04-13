# Beeldverwerking

## Inleiding
Bij deze modulen houden wij ons bezig met alles dat met beeldverwerking te maken heeft.
In deze modulen zijn wij bezig met een script te schrijven die ervoor zorgt dat als er op een knop wordt gedrukt dat er een foto wordt gemaakt en die foto automatische omgezet naar Gcode. Echter zit er nog een tussen stap in dit is dat we de image die gemaakt wordt eerst omzetten naar svg voor dat naar Gcode wordt omgezet.
Uit eindelijk willen we deze Gcode door sturen via ros2 zodat hardware hier mee aan de slag kan.
## Design keuze
In het begin van het project hadden we er voor gekozen om een raspberry pi te gebruiken. Want hier op zouden we makkelijk een camera kunnen monteren en ros2 draaien. Vervolgens zijn we van start gegaan met een foto omzetten naar bitmap(Dit werd verwacht van Hardware) dit hebben we meteen kunnen toepassen met images van het internet. Eind week 1 werden deze design keuzes verandert, Hardware wou geen bitmap meer maar Gcode. Hierdoor werden onze design keuzes ook anders we kregen het namelijk niet voor mekaar om een jpg direct om te zetten naar Gcode dus hier zijn we van afgestapt. Wel lukt het om een SVG om te zetten naar Gcode, Dus we hebben er voor gekozen om de img/ jpg om te zetten naar SVG en die weer om te zetten naar Gcode.
Ook hebben wij de keuzen gemaakt om de gemaakte afbeeldingen niet op te slaan behalve de last genomen foto en deze word overwritte bij nemen van een nieuwe foto.
De foto's worden gemaakt door een telefoon zodat we de foto kunnen uploaden via onze website die vervolgens automatische alles omzet en verstuurd.