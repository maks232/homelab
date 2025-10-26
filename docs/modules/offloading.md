# ⚙️ Task Offloading

## Ziel
Energieeffizientes System, bei dem der Beelink ME Mini als Hauptserver läuft und der Desktop-PC bei Bedarf temporär Rechenleistung bereitstellt.

## Verhalten bei Offloading
| Anwendung | Wenn Desktop aus | Nach Start |
|------------|-----------------|-------------|
| Paperless-ngx | OCR-Jobs pausieren | Worker verarbeitet nach Start |
| Immich | KI-Tags pausieren | Tasks werden nachgeholt |
| Nextcloud | Normalbetrieb | keine Änderung |
| Vaultwarden | Normalbetrieb | keine Änderung |
