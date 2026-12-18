# Labor und Werkzeuge einrichten

*Erstellt am 18.12.2026. Das Hyper-V-Labor wurde nicht aufgebaut; die Skripte liefen mit einem aus dem Quellcode gebauten Zabbix im Cloud-Container.*

## Rechner (Lehrplan)

| Name | Rolle |
|---|---|
| `zbx01` (Ubuntu Server) | Zabbix-Server, Frontend, PostgreSQL |
| `lin01` (Ubuntu Server) | überwachter Host mit Agent und `snmpd` |
| `win01` (Windows) | überwachter Host mit Agent (Modul 04, nicht ausgeführt) |

Alle drei hängen an einem privaten Switch (`10.17.0.0/24`).

## Pakete auf `zbx01` und `lin01`

```bash
sudo apt update
sudo apt install postgresql jq curl snmp snmpd php-cli php-pgsql php-bcmath php-mbstring php-gd php-xml php-curl
```

Zabbix selbst: Pakete von zabbix.com (Repository-Paket für Version 7.0 und dein Betriebssystem installieren, dann `zabbix-server-pgsql`, `zabbix-frontend-php`, `zabbix-nginx-conf`, `zabbix-sql-scripts`, `zabbix-agent`). Diese Paketinstallation wurde **nicht** geprüft; die Skripte bauten Zabbix 7.0.32 aus dem Quellcode (`aufbau-container.sh`).

## Anmeldung an der API

Die Hilfsfunktionen `URL`, `TOKEN` und `api` stehen am Anfang jedes Moduls unter „Schritt für Schritt“. Das Standardkennwort von `Admin` sofort ändern (Modul 02).

## Ports im Labor

11050 (Agent), 11051 (Server), 11161 (SNMP), 15432 (PostgreSQL), 18080 (Frontend); alle auf `127.0.0.1`. Bei Paketen gelten andere Standardwerte (nicht bestätigt).

## Aufräumen

Testhosts, Vorlagen, Gruppen und Dashboards über die API löschen; Testdatenbanken mit `dropdb`; Dateien in `/tmp` entfernen.
