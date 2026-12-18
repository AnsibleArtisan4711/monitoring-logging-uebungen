# Werkzeuge einrichten (P20)

*Erstellt am 18.12.2026.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 mit `bash`, `python3`, `snmp`, `snmpd` und `snmp-mibs-downloader` (MIB-Dateien für Namen statt Nummern) | alle Skripte (`snmpd` nur auf `127.0.0.1`) |
| optional: Windows Server mit PRTG (Test- oder Freeware-Lizenz) | Schritte „Auf einem echten System“, im Kurs nicht ausgeführt |

## Regeln

SNMP nur auf dem Loopback oder in einem abgeschotteten Testnetz betreiben; Communities und Tokens der Beispiele sind erfunden.

## Aufräumen

Die Skripte beenden `snmpd` und den HTTP-Server am Ende selbst.
