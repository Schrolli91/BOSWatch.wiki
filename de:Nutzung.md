# Nutzung

**Es wird darauf hingewiesen, dass für die Teilnahme am BOS-Funk nur nach den Technischen Richtlinien der BOS zugelassene Funkanlagen verwendet werden dürfen.**
**Der BOS-Funk ist ein nichtöffentlicher mobiler Landfunk. Privatpersonen gehören nicht zum Kreis der berechtigten Funkteilnehmer.** _(Quelle: TR-BOS)_
***

Die Nutzung von BOSWatch unterscheidet sich zum Einen in die Grundfunktionalität, das Auswerten von Meldungen, als auch die zusätzlichen Funktionen, die durch diverse [[Plugins|de:Plugins]] realisiert sind. 

## Programmparameter
Die Einstellung von Frequenz, Decoder etc. wird mittels Parametern beim Programmstart realisiert. Die nachfolgende Liste zeigt die zur Verfügung stehenden Parametern, einige (**fett gedruckte**) sind zwingend notwendig.

Beispiel `sudo python boswatch.py -f 85.235M -a FMS ZVEI`

Parameter | Funktion | Wertebereich | Standardwert | Hinweise | erforderlich
--- | --- | --- | --- | --- | ---
**`-f / --freq`** | Zu dekodierende Frequenz in Hz | _ohne_| _ohne_ | für zB 80MHz lautet die Eingabe `-f 80M` | **ja**
`-d / --device` | Nummer des DVB-Sticks | int | 0 | Ermitteln mit `rtl_test` | nein
`-e / --error`  | Frequenzdrift des Stick | int | 0 | Ermitteln durch Kalibrieren ([s. hier](https://github.com/Schrolli91/BOSWatch/wiki/de%3AInstallation)) | nein
**`-a / --demod`** | Demodulator | FMS, ZVEI, POC512, POC1200, POC2400 | _ohne_ | bis zu **x** Demodulationen gleichzeitig sind möglich | **ja**
`-s / --squelch` | Rauschsperre | int | 0 | _keine_ | nein
`-g / --gain` | Verstärkung des DVB-Signals | int | 100 | _keine_ | nein
`-u / --usevarlog` | Ort der Log-Datei ändern | set / not set | not set | Wenn gesetzt, werden Logdateien in `var/log/boswatch` abgelegt (erfordert `su`-Rechte) | nein 
`-v / --verbose` | Debugausgaben anzeigen (s. Config) | set / not set | not set | Wenn gesetzt, werden Ausgaben in Abhängigkeit vom Debuglevel in der `config.ini` angezeigt | nein
`-q / --quiet` | Alle Ausgaben ausbleben | set / not set | not set | Wenn gesetzt, werden Informationen nur in Logfiles geschrieben | nein
`-t / --test` | Testmodus | set / not set | not set | Wenn gesetzt, wird als Eingabe die Datei `citest/testdata.txt` verwendet; erforderliche Parameter müssen trotzdem gesetzt werden!