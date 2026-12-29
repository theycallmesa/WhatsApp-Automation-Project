[![English](https://img.shields.io/badge/Language-English-892CA0?style=flat-square)](README.en.md)
[![Español](https://img.shields.io/badge/Idioma-Español-892CA0?style=flat-square)](README.md)

# WhatsApp Automation Platform — Self-Hosted WhatsApp, CRM & DRP Architecture

Conversational automation platform built on the Meta WhatsApp Cloud API with real-time human *handoff*, deployed on self-hosted (*bare-metal*) infrastructure with a focus on Zero Trust security, container isolation, observability, and verified disaster recovery (DRP).

## Overall Architecture

```mermaid
flowchart LR
    Meta[Meta WhatsApp API] -->|Webhook HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel --> n8n[n8n Automation]
    n8n <-->|Internal Network| CW[Chatwoot CRM]
    CW -->|Agent Bot HTTPS| Tunnel
    n8n <--> PG[(PostgreSQL 18)]
    CW <--> PG
    PG -->|pg_basebackup + rclone crypt| R2[(Cloudflare R2 Offsite)]
    Host[Host Monitor Cron] -->|Read-only Alerts| TG[Telegram Bot]
```

## Tech Stack

- **Infrastructure & Containers:** Debian 13.6 (no operational `root` user), *rootless* Podman, `systemd` Quadlets (`Restart=always` + `Linger`).
- **Networking & Edge:** Cloudflare Tunnels (zero exposed inbound router ports), Cloudflare Pages (website).
- **Orchestration & CRM:** n8n, Chatwoot (`cw-rails`, `cw-sidekiq`, `cw-redis`), Meta WhatsApp Cloud API.
- **Database:** PostgreSQL 18 (`pgvector:pg18-trixie`) with WAL archiving (`wal_level = replica`, `summarize_wal = on`) for incremental physical backups.
- **Backups & Offsite:** Local `pg_basebackup` + `pg_verifybackup` (~8-week retention) and daily encrypted replication to Cloudflare R2 via `rclone crypt`.
- **Observability:** Independent monitoring script on the Host OS with anti-spam notifications via Telegram Bot.

## Key Engineering Decisions

1. **Zero Trust Security & Hybrid Internal Network:** No service exposes ports directly to the Internet. Inbound traffic flows exclusively through `cloudflared`. Replies from `n8n` to `Chatwoot` travel over Podman's private internal network (`http://cw-rails:3000`), while outbound `Chatwoot` (*Agent Bots*) events use the public HTTPS URL due to Chatwoot's built-in SSRF protection against private IPs.
2. **Resilience & Self-Healing:** All 6 production services run under *systemd Quadlets* with a dedicated user and `linger` enabled, ensuring automatic startup after power outages and immediate restarts on failure.
3. **Validated DRP (Not "Faith-Based Backups"):** The strategy combines full and incremental physical backups every 8 hours, automatically validated with `pg_verifybackup` and verified through actual reconstruction (`pg_combinebackup`) and boot inside an isolated container.
4. **Scalable Multi-Tenant Architecture:** Per-client isolation via dedicated Chatwoot instances plus unprivileged PostgreSQL databases and roles (`PUBLIC` revoked), keeping a unified PostgreSQL engine to centralize incremental backups.

## Technical Documentation Index *(in Spanish)*

- [01. Arquitectura y Flujo Conversacional](./docs/01-arquitectura-y-flujo.md)
- [02. Infraestructura, Podman y Base de Datos](./docs/02-infraestructura-y-bd.md)
- [03. Estrategia de Respaldos y DRP](./docs/03-respaldos-y-drp.md) *(Coming soon)*
- [04. Monitoreo, Alertas y Runbook Operativo](./docs/04-monitoreo-y-runbook.md) *(Coming soon)*
