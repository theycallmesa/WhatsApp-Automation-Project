# 04. Monitoreo, Alertas y Runbook Operativo

## 1. Sistema de Monitoreo Independiente (Telegram)

La observabilidad del servidor corre directamente sobre el sistema operativo anfitrión mediante `cron` cada 5 minutos (`~/n8n-stack/monitor-srv01.sh`). Al ejecutarse fuera de los contenedores, las alertas siguen operando incluso si `n8n`, `Chatwoot` o `cloudflared` colapsan.

### Verificaciones Realizadas (Solo Lectura)

El script no reinicia servicios ni altera datos; ejecuta 4 inspecciones de solo lectura:

1. **Estado de Contenedores:** Valida vía `podman inspect` que los 6 servicios críticos estén en estado `Running` (`cloudflared`, `n8n-postgres`, `n8n`, `cw-redis`, `cw-rails`, `cw-sidekiq`).

2. **Salud de Base de Datos:** Ejecuta `pg_isready` contra `n8n-postgres` para confirmar que acepta conexiones activas.

3. **Vigencia de Respaldos:** Revisa la marca temporal del respaldo físico más reciente. Si transcurren **>10 horas** sin respaldo nuevo (2 horas de margen sobre el ciclo de 8h), dispara alerta.

4. **Capacidad de Almacenamiento:** Evalúa `df -P` en `/` (SSD) y `/mnt/respaldos` (HDD). Dispara alerta preventiva si el uso alcanza o supera el **85%**.

### Lógica Anti-Spam y Ciclo de Alertas

- Mantiene estado previo por chequeo en `~/.monitor-state/` (directorio oculto en el stack).

- **Operación normal:** Silencioso.

- **Falla detectada:** Envía **1 única alerta** (`🚨 ALERTA servidor: ...`) y suprime avisos repetidos cada 5 minutos mientras persista el mismo incidente.

- **Resolución:** Al normalizarse la métrica, envía **1 aviso de confirmación** (`✅ RECUPERADO servidor: ...`).

### Seguridad y Privacidad del Monitor

- **Cero acceso a datos de negocio:** No interactúa con tablas de clientes, WhatsApp ni Chatwoot.

- **Protección de credenciales:** Token y Chat ID almacenados en `monitor.env` (creado con `umask 077`, lectura exclusiva del usuario de servicio). Las peticiones HTTPS a la API de Telegram se ejecutan internamente vía Python (`urllib.request`), evitando exponer el token en argumentos de línea de comandos visibles en `ps`.

- **Control de acceso en Telegram:** Bot con *Modo Privacidad* activo dentro de un grupo cerrado integrado exclusivamente por los administradores.

### Limitación Conocida (Roadmap)

- Un corte total de energía o pérdida completa de enlace ISP impedirá que el servidor envíe la alerta hasta recuperar conectividad. Se contempla complementar con un monitor externo (*heartbeat* / *dead man's switch* vía Healthchecks.io o UptimeRobot) reportando al mismo canal.


## 2. Runbook Operativo (Procedimientos Comunes)

### A. Diagnóstico Rápido en Servidor

```
# Ver estado de los 6 servicios Quadlet (como usuario de servicio)  
systemctl --user status cloudflared n8n-postgres n8n cw-redis cw-rails cw-sidekiq  
  
# Ver contenedores en ejecución  
podman ps  
  
# Consultar bitácoras recientes de respaldos y monitoreo  
tail -n 30 ~/n8n-stack/backup-pg-incremental.log  
tail -n 30 ~/n8n-stack/backup-r2.log  
tail -n 30 ~/n8n-stack/monitor-srv01.log
```

### B. Procedimiento de Restauración ante Desastre (Resumen)

En caso de fallo irrecuperable de base de datos:

1. Detener servicios dependientes (`n8n`, `cw-rails`, `cw-sidekiq`).

2. Si el respaldo está en Cloudflare R2, descargar y descifrar con `rclone copy r2-cifrado:...` (requiere `rclone.conf` / claves guardadas en gestor de contraseñas).

3. Si se parte de una cadena incremental, reconstruir el directorio completo con:

```
pg_combinebackup <ruta_completo> <ruta_incr_1> ... -o /ruta/restaurada  
pg_verifybackup /ruta/restaurada
```

4. Validar levantando un contenedor temporal aislado antes de reemplazar el volumen productivo.

