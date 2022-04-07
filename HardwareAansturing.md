# Inleiding
Deze module wordt gebruikt om een XY plotter of/ en een deltarobot aan te sturen.

# Documentatie
## How to connect to the raspberry pi
1. Connect the raspberry pi to ethernet and turn it on
2. Connect your laptop to the same network as the raspberry pi (If using ethernet cable share your internet connection in configuration screen)
3. Open a ssh client on your laptop (putty)
4. Connect with ssh to deltarobot.loseyourip.com
5. Enter the credentials
6. You are now connected to the raspberry pi

credentials:
- ddnsname: `deltarobot.loseyourip.com`
- username: `deltarobot`
- password: `deltarobot`

## Design keuzes 
# hardware
Na een aantal weken met de deltabot te getest te hebben is eruit gekomen dat deze op dit moment niet te besturen is. Om deze reden is de deltarobot op de plank gezet en is de focus op de XY plotter gelegd. De deltarobot is niet afgeschreven hier gaan we in de komende tijd nog wel mee aan de slag maar het geen primaire focus meer.

# communicatie RPI - Arduino
Voor de communicatie is gekozen voor serialLib, deze is ook aanwezig in de github, met de library wordt de G-code vanaf een ros node naar de arduino gestuurd om vervolgens een printer aan te sturen.


## Voorgaand werk
Zie github onder folder "DeltaRobot"
