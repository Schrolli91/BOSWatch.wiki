# Plugin: MySQL

Realisiert die Anbindung an eine mySQL-Datenbank.

## Voraussetzungen

* Installierte mysql-Datenbank auf dem Rechner
* Angelegte Datenbank (z.B. BOSWatch), die mit dem Dump (boswatch.sql) befüllt wurde

## Funktionsweise

## Config
Im Part `[MySQL]` der config.ini befindet sich die Konfiguration für das MySQL-Plugin.
```php
# Verbindung zur Datenbank und auswahl der Datenbank
dbserver = localhost //Datenbankserver - IP oder 'localhost'
dbuser = root //Datenbankuser
dbpassword = root //Passwort für Datenbankuser
database = boswatch //BOSWatch Datenbank

# Datenbanktabellen für FMS/ZVEI/POCSAG
tableFMS = bos_fms
tableZVEI = bos_zvei
tablePOC = bos_pocsag
```

Wenn man die Config eingestellt hat, muss man nur noch das `boswatch.sql` File auf der MySQL ausführen. Dies legt die Datenbank und die Tabellen `bos_fms`, `bos_zvei` und `bos_pocsag` an. 