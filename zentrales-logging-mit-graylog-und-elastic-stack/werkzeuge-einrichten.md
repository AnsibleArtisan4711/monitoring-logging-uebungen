# Werkzeuge einrichten (P19)

*Erstellt am 18.12.2026. Die Skripte wurden im Container ausgeführt; Graylog und der Elastic Stack liefen nicht.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM oder WSL) mit `bash` und `python3` | alle Skripte |
| `rsyslog`, `logrotate`, `jq` | Module 1, 2, 5, 6, 8 |

Installation: `sudo apt install rsyslog logrotate jq`. Die Skripte starten eigene `rsyslog`-Instanzen mit eigener Konfiguration und Ports im Testbereich; auf einem Rechner mit produktivem `rsyslog` nur in einer VM ausführen.

## Graylog und Elastic Stack (nicht ausgeführt)

Eine echte Installation von Graylog (mit MongoDB und OpenSearch) oder des Elastic Stacks ist **nicht** Teil dieses Kurses und wurde nicht aufgebaut. Versions- und Lizenzstände vor der Installation bei den Herstellern nachlesen.

## Aufräumen

Prüfe nach den Läufen, dass keine `rsyslogd`-Prozesse der Übung weiterlaufen (`pgrep -a rsyslogd`).
