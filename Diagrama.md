```mermaid
flowchart TD

    A[Raspberry Pi 5<br>Infraestructura Física] --> B[Sistema Operativo<br>Raspberry Pi OS]
    B --> C[Contenedores<br>Docker + Compose]

    C --> D[Sitio Web<br>Astro + Nginx]
    C --> E[Servicios Operativos<br>Pi-hole, WireGuard, Samba]
    C --> F[Monitoreo<br>Métricas y Logs]
    C --> G[Automatizaciones<br>Rutinas y Scripts]

    D --> H[Cloudflare Tunnel<br>Exposición Segura]
```
