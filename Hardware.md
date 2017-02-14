# **Hardware**

Jeder Stick, welcher einen RTL2838 Chip enthält **_sollte_** nutzbar sein. Allerdings gibt es hier einige Dinge die man beachten sollte. Der günstige Stick, meist über eBay aus China zu beziehen, kann einen sehr hohen Frequenzdrift haben. Dieser muss ermittelt und per Parameter an BOSWatch übergeben. Dies geschieht mit der Funktion "-e <PPM>".
Solltet Ihr eine hohe und zusätzlich negative Abweichung haben, kann die Dekodierung evtl. nicht funktionieren.

>**Wichtig! Jeder Stick sollte mit dem Programm rtl_kaliber getestet werden. Es ist nicht Bestandteil der rtl-Programmbibliothek und muss extra kompiliert werden. Eine Anleitung ist hier im Wiki verlinkt.**

Viele haben mit dem HAMA Nano DVB-T Stick gute Erfahrungen gemacht. Andere schwören auf einen NooElec Stick, welcher einen sehr kleinen Drift aufweist und entsprechend sofort läuft. Welche Hardware hier genutzt werden kann, muss einfach getestet werden.

Bisher von Usern genutzte Sticks, welche funktionieren sind:
- NooElec NESDR mini
- NooElec NESDR Smart
- Hama Nano
- RTL-SDR Blog R820T2 RTL2832U (rtl-sdr.com)
- ...

Alle Angaben sind ohne Gewähr und hängen mit Produktionsschwankungen zusammen!





