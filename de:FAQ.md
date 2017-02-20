# FAQ / Häufige Fragen

Auch in einem gut gewarteten und getesteten Softwarepaket kann es Fehler geben; die häufigsten Fehler (entnommen aus den Issues) werden hier behandelt.

**Wichtig** Fragen bitte in den [Issues](https://github.com/Schrolli91/BOSWatch/issues) stellen!

### cannot load plugin: MySQL
**Wird nach erscheinen des MySQL Install-Scripts überflüssig**

Hierfür muss das Python MySQL-Plugin installiert werden. Dazu wird folgender Befehl auf der Konsole ausgeführt:
```
sudo apt-get install python-mysql.connector
```
Im Anschluss sollte der Fehler nicht mehr auftreten

# Troubleshooting

Zur Eingrenzung eines Fehlers ist es sinnvoll, zum Einen den Loglevel in der config.ini auf den Wert 10 zu setzen und zum Anderen das Programm mit der Option -v zu starten. Dadurch erfolgt eine detailliertes Logging, welches die Fehlersuche eingrenzen kann.