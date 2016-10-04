# Voraussetzungen

Der Betrieb von BOSWatch hat keine besonders hohen Ansprüche an Hard- und/oder Software; einige Dinge sollten jedoch für einen reibungslosen Betrieb beachtet werden.

## Hardware
Ein Raspberry Pi ist zum Dekodieren vollkommen ausreichend; die einfache Dekodierung und die Nutzung der Plugins erzeugt eine Last von etwa _x_ %.

Es sollte mindestens ein USB-Port zur Verfügung stehen, eine Internetverbindung ist für die Installation notwendig.

Einige Plugins haben besondere Anforderungen an die Hardware oder benötigen zusätzliche Komponenten, dies ist auf der [[Pluginübersicht|de:Plugins]] dargestellt.


Folgende DVB-Sticks wurden erfolgreich mit BOSWatch getestet:

Produktname | Chip | Funktion | Quelle
--- | --- | --- | ---
foo | RTL2832u | i.O. | Amazon

## Software

BOSWatch ist in Python geschrieben und wäre für sich gesehen auf diversen Plattformen lauffähig; die vorangehenden Tools zur Steuerung des SDR und die Auswertung der Meldungen erfordern jedoch den Einsatz von Linux als Betriebssystem.