# Hier ein paar Beispiel für Regex


only ZVEI to all Plugins with 25### at 85.5MHz

`testfilter = ZVEI;zvei;*;85500000;25[0-9]{3}`


only POCSAG to MySQL with the text "ALARM:" in the Message

`pocTest = POC;msg;MySQL;*;ALARM:`


only POCSAG to Telegram with description starting with FF

`pocTelegram = POC;description;Telegram;*;(FF )`


only POCSAG to Telegram with description starting with BF or FF or IUK

`pocTelegram = POC;description;Telegram;*;(BF )|(FF )|(IUK )`