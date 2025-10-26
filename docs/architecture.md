# 🧩 Architekturübersicht

Das **Sovereign Homelab** besteht aus einem stromsparenden Beelink Mini-PC als Core-Host und einem optionalen Desktop-Worker, der für rechenintensive Aufgaben zugeschaltet werden kann.

## Architekturdiagramm
```
[Internet]
    │
[Caddy Reverse Proxy]
    │
 ┌──┴───────────────┐
 │ Beelink Host     │
 │  - Nextcloud      │
 │  - Immich         │
 │  - Paperless-ngx  │
 │  - Keycloak       │
 │  - Vaultwarden    │
 │  - Monitoring     │
 └──┬───────────────┘
    │
 [Desktop Node (Worker)]
   - ML Tasks (Immich)
   - OCR Tasks (Paperless)
```
