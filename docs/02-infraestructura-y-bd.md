# 02. Infraestructura, Podman y Base de Datos

## 1. Inventario de Hardware y Red

La plataforma opera sobre infraestructura propia bajo un esquema de mínimo privilegio (sin usuario `root` habilitado; únicamente dos cuentas administrativas con `sudo`).

| ID Nodo | Rol | Especificaciones Clave | Sistema Operativo | Estado |
| - | - | - | - | - |
| **Servidor Principal** | Torre AMD Ryzen 5 3400G, 32 GB RAM (2x16 GB), 1 TB SSD (SO/Apps) + 2 TB HDD (Backups `/mnt/respaldos`) | Debian 13 (`cinnamon-wayland`) | **Producción** |


## 2. Orquestación de Contenedores (Podman Rootless + Quadlets)

Todos los servicios de producción se ejecutan en **Podman sin privilegios de root** bajo un usuario de servicio dedicado (`n8n`), gestionados declarativamente mediante **systemd Quadlets**.

### Contenedores Activos en Producción

1. `cloudflared` — Túnel Zero Trust hacia Cloudflare (exposición HTTPS sin abrir puertos en el router).

2. `n8n-postgres` — Motor central de base de datos PostgreSQL 18.

3. `n8n` — Motor de flujos y recepción de webhooks.

4. `cw-rails` — Servidor web y API de Chatwoot (puerto interno `3000`).

5. `cw-sidekiq` — Procesador de colas y trabajos en segundo plano de Chatwoot.

6. `cw-redis` — Caché y broker de mensajes para Chatwoot.

### Políticas de Disponibilidad y Auto-recuperación

- **Reinicio ante fallos:** Los 6 servicios Quadlet están configurados con `Restart=always`, garantizando recuperación inmediata si algún proceso cae.

- **Persistencia sin sesión activa:** El usuario de servicio tiene habilitado `Linger=yes` en `systemd`. Ante un corte de energía o reinicio completo de `SRV01`, el túnel, base de datos, `n8n` y `Chatwoot` arrancan automáticamente sin intervención humana.


## 3. Arquitectura de Base de Datos (PostgreSQL 18)

- **Imagen:** `docker.io/pgvector/pgvector:pg18-trixie`

- **Almacenamiento persistente:** Volumen local de Podman mapeado al SSD principal.

- **Configuración WAL (para respaldos incrementales):**

  - `wal_level = replica`

  - `summarize_wal = on`

  - `wal_summary_keep_time = 10d` (cubre con holgura el ciclo semanal de 7 días).

### Bases de Datos y Aislamiento de Permisos

1. **`n8n`:** Contiene la configuración operativa de flujos (202 tablas en `public`) y tablas operativas de estado (como `contactos`). Utiliza el rol administrador `n8n` (que además ejecuta `pg_basebackup`).

2. **`chatwoot`:** Base de datos de la instancia principal. Opera bajo el rol restringido `chatwoot` (**no es superusuario**, no puede crear bases ni roles, ni evadir políticas RLS).

### Estrategia Multi-Cliente (planeada) y Capacidad Estimada

Para escalar el servicio a múltiples empresas sin mezclar sesiones, archivos adjuntos ni caché:

- **Aislamiento de aplicación:** Cada nuevo cliente (`c01`, `c02`, etc.) despliega su propio trío de contenedores (`cw-c01-rails`, `cw-c01-sidekiq`, `cw-c01-redis`).

- **Aislamiento lógico de datos:** Se crea una base (`chatwoot_c01`) y un rol dedicado sin privilegios (`chatwoot_c01`) dentro de `n8n-postgres`, revocando el permiso de conexión `PUBLIC` para impedir accesos cruzados entre clientes. Esto mantiene centralizada y automática la rutina de respaldos incrementales.

#### Estimación de Capacidad en SRV01 (31.49 GB RAM utilizables)

- **Consumo base en reposo:** ~1.52 GB RAM (~5% del total).

- **Consumo por cliente (Chatwoot):** ~972 MB vacía (`rails` ~429 MB + `sidekiq` ~534 MB + `redis` ~9 MB); **1.2 a 1.5 GB RAM** bajo carga real.

- **Capacidad recomendada en SRV01:**

  - Operación cómoda y estable: **15 a 18 clientes**.

  - Límite máximo (bajo tráfico): **~20 clientes**.

  - *Cuello de botella:* La memoria RAM llegará al límite mucho antes que el almacenamiento (1 TB SSD / 2 TB HDD). A partir de 15–20 clientes se planifica escalamiento vertical a 48–64 GB RAM o distribución horizontal en un segundo nodo.

