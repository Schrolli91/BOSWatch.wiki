# Voraussetzungen

Der Betrieb von BOSWatch hat keine besonders hohen Ansprüche an Hard- und/oder Software; einige Dinge sollten jedoch für einen reibungslosen Betrieb beachtet werden.

## Hardware
Ein Raspberry Pi ist zum Dekodieren vollkommen ausreichend; die einfache Dekodierung und die Nutzung der Plugins erzeugt eine Prozessor Last von etwa 5-15 %.

Es sollte mindestens ein USB-Port zur Verfügung stehen, eine Internetverbindung ist für die Installation zwingend notwendig.

Einige Plugins haben besondere Anforderungen an die Hardware oder benötigen zusätzliche Komponenten, dies ist auf der [[Pluginübersicht|de:Plugins]] dargestellt.

### Empfänger

Jeder Stick, welcher einen RTL2838 Chip enthält **_sollte_** nutzbar sein. Allerdings gibt es hier einige Dinge die man beachten sollte. Der günstige Stick, meist über eBay aus China zu beziehen, kann einen sehr hohen Frequenzdrift haben. Dieser muss ermittelt und per Parameter an BOSWatch übergeben. Dies geschieht mit der Funktion "-e <PPM>".
Solltet Ihr eine hohe und zusätzlich negative Abweichung haben, kann die Dekodierung evtl. nicht funktionieren.

>**Wichtig! Jeder Stick sollte mit dem Programm rtl_kaliber getestet werden. Es ist nicht Bestandteil der rtl-Programmbibliothek und muss extra kompiliert werden. Eine Anleitung ist hier im Wiki verlinkt.**

Folgende DVB-Sticks wurden mit BOSWatch getestet:

Produktname | Chipset | VID:PID | Funktion | Quelle
--- | --- | --- | ---| ---
Terratec NOXON DAB/DAB+ Stick rev.1 | RTL2832u (Fitipower FC0013) | 0x0ccd:0x00b3 | i.O. | -
Terratec NOXON DAB/DAB+ Stick rev.2 | RTL2832u (Elonics E4000) | 0x0ccd:0x00e0 | i.O. | -
Salcar TV Stick DVB-T | RTL2832u | | i.O. | [Amazon](https://www.amazon.de/gp/product/B00FVGOMIO/ref=oh_aui_detailpage_o08_s00?ie=UTF8&psc=1)
TV28T v2 USB DVB-T & RTL-SDR Receiver | RTL2832u | |  schlecht | [Amazon](https://www.amazon.de/gp/product/B00NOP0P6W/ref=oh_aui_detailpage_o02_s02?ie=UTF8&psc=1)
TOOGOO(R) DVB-T Stick RTL-SDR + DAB + FM R820T | R820T + RTL2832U Chip | | i.O. | [Amazon](https://www.amazon.de/TOOGOO-USB2-0-Digital-TV-Tuner-Recorder-Empfaenger-Stick-RTL-SDR/dp/B01535B2LW/)
Generic | RTL2832U/R820T2 | 0x0dba:0x2838 | i.O. | eBay
R820T2 RTL-SDR | R820T2 (?) | 0x0bda:0x2838 | i.O. | [rtl-sdr.com](http://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/)
NooElec NESDR mini | | | i.O |	
NooElec NESDR Smart | RTL2832U & R820T2 | | i.O | [AMAZON](https://goo.gl/kEqfxz)
## Software

BOSWatch ist in Python geschrieben und wäre für sich gesehen auf diversen Plattformen lauffähig; die vorangehenden Tools zur Steuerung des SDR und die Auswertung der Meldungen erfordern jedoch den Einsatz von Linux als Betriebssystem.