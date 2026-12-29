[![English](https://img.shields.io/badge/Language-English-892CA0?style=flat-square)](README.en.md)
[![Español](https://img.shields.io/badge/Idioma-Español-892CA0?style=flat-square)](README.md)

# WhatsApp Automation Platform — Self-Hosted WhatsApp, CRM & DRP Architecture

Plataforma de automatización conversacional sobre WhatsApp Cloud API con *handoff* humano en tiempo real, desplegada sobre infraestructura propia (*bare-metal*) con enfoque en seguridad Zero Trust, aislamiento de contenedores, observabilidad y recuperación ante desastres (DRP) verificada.

## Arquitectura General

```mermaid
%%{init: {"themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
    Meta[Meta WhatsApp API] <-->|HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel <--> CW[Chatwoot CRM]
    CW -->|Agent Bot HTTPS| Tunnel
    Tunnel -->|Webhook| n8n[n8n Automation]
    n8n -->|Red interna| CW
    n8n <--> PG[(PostgreSQL 18)]
    CW <--> PG
    PG -->|pg_basebackup + rclone crypt| R2[(Cloudflare R2 Offsite)]
    Host[Host Monitor Cron] -->|Alertas read-only| TG[Telegram Bot]
```

## Stack Tecnológico

- **Infraestructura & Contenedores:** Debian 13 (sin usuario `root` operativo), Podman *rootless*, `systemd` Quadlets (`Restart=always` + `Linger`).

- **Networking & Borde:** Cloudflare Tunnels (cero puertos entrantes expuestos en el router), Cloudflare Pages (sitio web).

- **Orquestación & CRM:** n8n, Chatwoot (`cw-rails`, `cw-sidekiq`, `cw-redis`), Meta WhatsApp Cloud API.

- **Base de Datos:** PostgreSQL 18 (`pgvector:pg18-trixie`) con archivado WAL (`wal_level = replica`, `summarize_wal = on`) para respaldos físicos incrementales.

- **Respaldos & Offsite:** `pg_basebackup` + `pg_verifybackup` locales (rotación de ~8 semanas) y replicación cifrada diaria hacia Cloudflare R2 vía `rclone crypt`.

- **Observabilidad:** Script de monitoreo independiente en el Host OS con notificaciones anti-spam vía Telegram Bot.

## Decisiones Clave de Ingeniería

1. **Seguridad Zero Trust y Red Interna Híbrida:** Ningún servicio expone puertos hacia Internet. El tráfico entrante pasa exclusivamente por `cloudflared`. Las respuestas de `n8n` hacia `Chatwoot` viajan por la red privada interna de Podman (`http://cw-rails:3000`), mientras que los eventos salientes de `Chatwoot` (*Agent Bots*) usan la URL pública HTTPS debido a la protección SSRF integrada en Chatwoot contra IPs privadas.

2. **Resiliencia y Auto-recuperación:** Los 6 servicios productivos corren bajo *systemd Quadlets* con usuario dedicado y `linger` habilitado, garantizando arranque automático tras cortes eléctricos y reinicio inmediato ante fallos.

3. **DRP Validado (No solo "respaldos por fe"):** La estrategia combina respaldos físicos completos e incrementales cada 8 horas, validados automáticamente con `pg_verifybackup` y verificados mediante reconstrucción (`pg_combinebackup`) y arranque real en un contenedor aislado.

4. **Arquitectura Multi-Tenant (diseño planeado):** Aislamiento por cliente mediante instancias dedicadas de Chatwoot + base de datos y rol PostgreSQL sin privilegios (`PUBLIC` revocado), manteniendo un motor PostgreSQL unificado para centralizar los respaldos incrementales.

## Índice de Documentación Técnica

- [01. Arquitectura y Flujo Conversacional](./docs/01-arquitectura-y-flujo.md)

- [02. Infraestructura, Podman y Base de Datos](./docs/02-infraestructura-y-bd.md)

- [03. Estrategia de Respaldos y DRP](./docs/03-respaldos-y-drp.md)

- [04. Monitoreo, Alertas y Runbook Operativo](./docs/04-monitoreo-y-runbook.md)

- [05. Modelo de Datos, Flujos y Sitio Web](./docs/05-modelo-datos-flujos-y-web.md)
