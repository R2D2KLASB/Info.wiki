# Inleiding
Deze module wordt gebruikt om een XY plotter of/ en een deltarobot aan te sturen.

# Documentatie
## Connectie met de raspberry pi 
1. Verbind de raspberry pi met ethernet en zet deze aan.
2. Verbind uw laptop met hetzelfde netwerk. (als u uw netwerk wilt delen met de raspberry ga dan naar het configuration screen)
3. Open een ssh client op de laptop
4. Connect naar deltarobot.loseyourip.com
5. Voer de gebruikersnaam en wachtwoord in
6. Uw bent nu verbonden met de raspberry pi

credentials:
- ddnsname: `deltarobot.loseyourip.com`
- username: `deltarobot`
- password: `deltarobot`

# Design keuzes 
## Hardware
### DeltaRobot -> XYPlotter 
Na een aantal weken met de deltabot te getest te hebben is eruit gekomen dat deze op dit moment niet te besturen is. Om deze reden is de deltarobot op de plank gezet en is de focus op de XY plotter gelegd. De deltarobot is niet afgeschreven hier gaan we in de komende tijd nog wel mee aan de slag maar het geen primaire focus meer.

### XYPlotter keuzes
Er zijn 2 microswitches (eindstops) toegevoegd zodat we weten waar de printer zich bevindt. Wanneer de printer opstart gaat deze zoeken naar de eindstops zodra deze worden ingedrukt weten we dat de printer op X0, Y0 staat.

De penhouder hebben we iets aangepast zodat de pen recht op het papier staat zodat deze stabieler is wanneer de printer aan het einde van zijn bereik is.
Dit was vrij simpel om te doen, er was al een voorbereiding voor op de plotter zelf.

We zijn overgestapt van een arduino uno naar een arduino due. De reden hiervoor is omdat de due meer geheugen heeft. Dit hadden we nodig om een grote buffer te implementeren zodat we in een soepele beweging konden tekenen. Wanneer we geen buffer hadden was de plotter telkens aan het laden omdat het de seriele poort moest uitlezen. Hierdoor werden de tekeningen heel erg schokkerig.
We hebben nu een buffer voor 5000 G-code regels.


## communicatie RPI - Arduino
Voor de communicatie is gekozen voor serialLib, deze is ook aanwezig in de github, met de library wordt de G-code vanaf een ros node naar de arduino gestuurd om vervolgens een printer aan te sturen.


# Voorgaand werk
Zie github onder folder "DeltaRobot"
