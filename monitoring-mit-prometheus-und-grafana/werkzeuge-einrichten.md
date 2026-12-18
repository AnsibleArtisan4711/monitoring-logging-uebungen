# Ausstattung für das Monitoring-Labor

*Erstellt am 18.12.2026. Die Skripte wurden im Container geprüft, nicht in Hyper-V; Grafana und `windows_exporter` liefen nie.*

## Was du brauchst

| Was | Wofür |
|---|---|
| ein Linux-Rechner (Ubuntu 24.04 im Test), `root` oder `sudo` | alle Module |
| Pakete `prometheus`, `prometheus-alertmanager`, `prometheus-node-exporter` (liefert `promtool`, `amtool`), `jq`, `curl`, `python3`, `python3-bcrypt` | Module 1 bis 8 |
| freie Ports 19090 bis 19101 auf `127.0.0.1` | Skripte |
| optional: Grafana, `windows_exporter` auf `win01` | Module 4 und 6, im Kurs nicht ausgeführt |

## Vorbereiten

1. Installiere: `sudo apt install prometheus prometheus-alertmanager prometheus-node-exporter jq curl python3-bcrypt`. Starte die Dienste der Pakete nicht (die Skripte starten eigene Prozesse); stoppe sie, falls sie laufen, damit die Ports frei sind.
2. Alle Skripte nacheinander: `bash run_all.sh` im Kursordner. Dateien liegen unter `/tmp/p18`; `lab_down` beendet die Prozesse und räumt auf.
3. Die Messwerte der Module 3, 5, 6 und 7 sind erfunden und werden mit `promtool` als Blöcke eingespielt.
4. Für ein echtes Labor (Grafana, Windows-Ziel) gelten die Dokumentationen der Hersteller; die Schritte dafür liefert der Kurs nicht.

## Testdaten

Namen wie `srv01`, `srv02`, `win01` und das Passwort `uebung-passwort` sind erfunden und gelten nur im Labor.

## Aufräumen

Prüfe nach den Läufen: `pgrep -a prometheus` (keine Prozesse mit `/tmp/p18`), `ls /tmp/p18` (muss fehlen).
