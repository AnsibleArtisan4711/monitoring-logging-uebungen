# Werkzeuge einrichten (P66)

*Erstellt am 18.12.2026. Die Skripte wurden im Container als Modelle ausgeführt, nicht auf Windows.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM oder WSL) mit `bash` und `python3` | alle Skripte |
| Python-Paket `lxml` (`pip install lxml`) | Modul 2 |
| optional: **Windows-Testlabor** (Sammler und Quelle als eigene Test-VMs, Evaluierungs-Software des Herstellers) | Schritte „Auf einem echten System“, im Kurs nicht ausgeführt |

## Regeln

Ereignisweiterleitung nur zwischen eigenen Testservern einrichten. Produktive Ereignisprotokolle enthalten Personenbezug; die Beispieldaten des Kurses sind erfunden.

## Aufräumen

Die Skripte legen Dateien nur in einem temporären Verzeichnis an und löschen es am Ende.
