# 03. Estrategia de Respaldos y Recuperación ante Desastres (DRP)

La plataforma implementa una estrategia de respaldos **3-2-1 adaptada** (copias locales en disco secundario dedicado + réplica cifrada *offsite* en Cloudflare R2), combinando respaldos físicos incrementales de PostgreSQL 18 con verificación automática de integridad.


## 1. Respaldos Físicos Incrementales (Local — HDD 2 TB)

- **Motor respaldado:** PostgreSQL 18 (`n8n-postgres`, incluye las bases `n8n`, `chatwoot` y futuras bases por cliente).

- **Requisitos WAL activos:** `wal_level = replica`, `summarize_wal = on`, `wal_summary_keep_time = 10d`.

- **Script automatizado:** `~/n8n-stack/backup-pg-incremental.sh` (permisos `700`).

### Política de Frecuencia y Retención (~8 semanas totales)

- **Completo semanal (`pg_basebackup`):** Domingos `06:00`.

- **Incremental cada 8 horas:** Lunes a sábado `06:00`, y todos los días `14:00` y `22:00`.

- **Retención activa (4 semanas):** Almacenadas sin comprimir en `/mnt/respaldos/respaldos-n8n/pg-fisicos/` (`YYYY-MM-DD_HHMM_completo` e `_incr`).

- **Archivo histórico (+4 semanas):** Al entrar la 5.ª semana, el script comprime la cadena más antigua en `.tar.gz`, verifica el archivo (`tar -tzf`) y solo entonces elimina las carpetas originales (`/mnt/respaldos/respaldos-n8n/pg-fisicos-archivo/`).

### Mecanismos de Seguridad en Tiempo de Ejecución

1. **Concurrencia:** Bloqueo mediante `flock` para evitar ejecuciones simultáneas.

2. **Validación obligatoria:** Cada respaldo (completo o incremental) pasa por `pg_verifybackup` antes de moverse al directorio final; si falla, limpia archivos temporales y registra el error.

3. **Auto-conversión:** Si se dispara un incremental y no existe una base completa válida previa, el script ejecuta automáticamente un respaldo completo.

### Respaldos Complementarios Activos

- **Archivos de Chatwoot (`21:15` diario):** `backup-chatwoot-files.sh` (almacenamiento adjunto y configuración).

- **Configuración de infraestructura (`21:30` domingos):** Archivo `.tar.gz` con configuración de `n8n` y unidades `systemd` Quadlets (retención de 60 días). *(Nota: El respaldo lógico diario con `pg_dump` fue retirado del cron tras validar la estabilidad de los respaldos físicos incrementales, evitando duplicidad nocturna).*


## 2. Respaldo Offsite Cifrado (Cloudflare R2)

Para proteger el negocio ante fallos físicos del servidor o siniestros locales, los respaldos se replican diariamente hacia **Cloudflare R2** con cifrado en origen (del lado del cliente).

- **Herramienta:** `rclone` (binario oficial v1.76.1).

- **Aislamiento de credenciales:**

  - Remoto `r2:` (S3): llave API restringida exclusivamente a lectura/escritura del bucket de respaldos (`no_check_bucket = true`).

  - Remoto `r2-cifrado:` (`crypt`): cifrado estándar de contenido, nombres de archivo y estructura de carpetas. Las claves de descifrado (`password` y `salt`) se resguardan fuera del servidor en gestor de contraseñas.

- **Script:** `~/n8n-stack/backup-r2.sh` (`22:30` diario).

- **Protección anti-borrado:** Incluye `flock` y un doble candado que aborta la sincronización si detecta ausencia de cadenas `*_completo` locales, evitando propagar un borrado accidental hacia la nube.

### Contenido Replicado en R2

1. `r2-cifrado:pg-fisicos-tgz`: Paquetes `.tar.gz` verificados correspondientes a las 4 semanas activas (cacheados localmente en `r2-cache/` para subida rápida).

2. `r2-cifrado:sueltos`: Archivos de configuración empaquetados (incluyendo `.env` y `tunnel.env` protegidos por el cifrado `crypt`), respaldos de Chatwoot y dumps históricos remanentes.


## 3. Horario Maestro de Automatización (`cron`)

| Horario (`cron`) | Tarea / Script | Propósito |
| :-: | - | - |
| `*/5 * * * *` | `monitor-srv01.sh` | Monitoreo de salud y alertas a Telegram |
| `0 6 * * 0` | `backup-pg-incremental.sh completo` | Respaldo físico completo semanal |
| `0 6 * * 1-6` | `backup-pg-incremental.sh incremental` | Respaldo físico incremental matutino |
| `0 14,22 * * *` | `backup-pg-incremental.sh incremental` | Respaldos físicos incrementales (tarde/noche) |
| `15 21 * * *` | `backup-chatwoot-files.sh` | Respaldo diario de adjuntos/archivos Chatwoot |
| `30 21 * * 0` | Empaquetado `.tar.gz` config + `systemd` | Respaldo semanal de configuración (retención 60d) |
| `30 22 * * *` | `backup-r2.sh` | Replicación cifrada diaria hacia Cloudflare R2 |



## 4. Validación de DRP (Simulacro Real de Restauración)

Para garantizar que la estrategia de respaldos es funcional y no meramente teórica, la arquitectura fue sometida a una **prueba real de restauración**:

1. Se reconstruyó una cadena (`completo` + `incremental`) utilizando `pg_combinebackup`.

2. Se validó la integridad del directorio reconstruido mediante `pg_verifybackup`.

3. Se levantó un contenedor PostgreSQL aislado (`pg-prueba`) montando el respaldo reconstruido, comprobando el arranque limpio del motor y la integridad total de las **202 tablas de `n8n`** y los registros operativos de **`chatwoot`**.

