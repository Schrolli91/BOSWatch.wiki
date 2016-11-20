# Installation

Die Installation von BOSWatch wird mittels bash-Skript weitestgehend automatisiert durchgeführt.

Zunächst wird das aktuelle Installationsskript heruntergeladen:
 
`wget https://github.com/Schrolli91/BOSWatch/raw/master/install.sh`

Im Anschluss wird das Skript ausführbar gemacht

`sudo chmod +x install.sh`

und mit dem Kommando

`sudo bash install.sh`

ausgeführt.

Ohne Angabe weiterer Parameter wird das Programm nach `/opt/boswatch` installiert. Folgende Parameter stehen zur Installation zur Verfügung:

Parameter | zulässige Werte | Funktion
--- | --- | ---
-r / --reboot | y/yes oder n/no | Reboot nach Installation ja oder nein (default)
-b / --branch | dev | Installiert den Dev-Branch (Achtung: experimentell)