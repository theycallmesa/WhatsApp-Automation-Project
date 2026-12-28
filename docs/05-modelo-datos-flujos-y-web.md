# 05. Modelo de Datos (n8n Data Tables), Flujos y Sitio Web

Este documento detalla el esquema lógico utilizado por la capa de automatización en `n8n`, la lógica de sus dos flujos principales y la arquitectura de despliegue del sitio web corporativo.


## 1. Modelo de Datos en `n8n` (Data Tables sobre PostgreSQL 18)

Los flujos utilizan **n8n Data Tables** respaldadas físicamente por PostgreSQL (`data_table_user_*` en la base `n8n`). Esta decisión permite iteración rápida y edición operativa visual (por ejemplo, limpieza de registros durante demos) manteniendo protección automática dentro de los respaldos físicos incrementales (`pg_basebackup`) y réplica en Cloudflare R2.

### Tabla A: `contactos`

Almacena el estado de sesión, identificadores de Chatwoot y temporizadores para el control de abandono por contacto.

| Columna | Tipo | Descripción |
| - | - | - |
| `telefono_canonico` | `string` | Clave normalizada: `52` + últimos 10 dígitos (MX) o `cw-contacto-<id>` si no tiene teléfono. |
| `wa_id_original` | `string` | Identificador/teléfono original recibido del remitente. |
| `nombre` | `string` | Nombre del contacto registrado en el canal. |
| `user_id` | `string` | ID auxiliar para contactos sin número telefónico (ej. chat web). |
| `cuenta_id` | `number` | ID de la cuenta en Chatwoot (soporte multi-tenant dinámico). |
| `conversacion_id` | `number` | ID de la conversación activa en Chatwoot. |
| `ultima_interaccion` | `dateTime` | Marca temporal del último mensaje procesado. |
| `ultima_actividad` | `dateTime` | Temporizador de espera con el bot (`null` cuando pasa a `humano` o `incompleto`). |
| `abierto_desde` | `dateTime` | Marca temporal al escalar como `incompleto` tras 1h (`null` al regresar al bot a las 24h). |


### Tabla B: `mensajes_procesados`

Garantiza la **idempotencia** de los webhooks y registra métricas de rendimiento.

| Columna | Tipo | Descripción |
| - | - | - |
| `wamid` | `string` | ID único del mensaje (`source_id` de WhatsApp o `cw-<id>`). Evita procesamientos duplicados. |
| `telefono_canonico` | `string` | Referencia al contacto normalizado. |
| `user_id` | `string` | Identificador web auxiliar (si aplica). |
| `fecha` | `dateTime` | Fecha y hora de registro. |
| `tiempo_ms` | `number` | Latencia total de procesamiento del bot en milisegundos (`Date.now() - t_inicio`). |



## 2. Flujos de Automatización (`n8n`)

### Flujo 1: `WhatsApp Bot` (Orquestador Principal)

- **Disparador:** Webhook `POST` desde Chatwoot *Agent Bot*.

- **Filtros de entrada:**

  1. Solo eventos `message_created` con `message_type = incoming`.

  2. Solo actúa si la conversación **no** tiene etiqueta `humano` (excepción: si el usuario escribe `0` o `menu` para reactivar el bot).

- **Normalización e Idempotencia:**

  1. Estandariza el teléfono a `52` + 10 dígitos e inicia cronómetro (`t_inicio`).

  2. Verifica en `mensajes_procesados` que el `wamid` no exista previamente.

  3. Hace `upsert` en `contactos` actualizando `ultima_actividad` e IDs de Chatwoot.

- **Validación de contenido:**

  1. Si no es texto (audio, imagen, sticker), responde amablemente indicando que solo procesa mensajes de texto.

  2. Si es texto, un nodo *Code* (JavaScript) normaliza tildes/mayúsculas (`NFD`) y enruta según intención:

     - **Menú principal** (`hola`, `0`, `menu`, `inicio`): Presenta 3 botones (`input_select`): *Ver servicios*, *Quiero cotizar*, *Hablar con agente*.

     - **Submenú de servicios** (*Bot de WhatsApp*, *Página web*, *Hosting*): Muestra detalle y botones de conversión (*Quiero cotizar*, *Hablar con agente*, *Menú principal*).

     - **Escalamiento humano** (*Cotizar* / *Agente*): Cambia conversación a `status: open`, aplica etiqueta `["humano"]` y limpia `ultima_actividad` (`null`) para detener el contador de abandono.

     - **Retorno al bot** (`0` / `menu`): Limpia etiquetas (`labels: []`).

- **Entrega y Métrica:** Responde por red interna (`http://cw-rails:3000/api/v1/...`) con reintentos automáticos y guarda el registro final con `tiempo_ms` en `mensajes_procesados`.


### Flujo 2: `Timeout del bot` (Control de Abandono y Retorno)

- **Disparador:** `Schedule Trigger` periódico (cada 5 minutos) con dos ramas paralelas sobre la tabla `contactos` y verificación en vivo contra la API interna de Chatwoot (`cw-rails:3000`):

1. **Rama A — Abandono con el Bot (1 hora):**

   - Consulta contactos donde `ultima_actividad < ahora - 1 hora`.

   - Confirma en Chatwoot que el chat siga en estado `pending`.

   - Lo cambia a `open`, agrega la etiqueta `incompleto`, limpia `ultima_actividad = null` y guarda `abierto_desde = ahora`.

2. **Rama B — Expiración y Regreso al Bot (24 horas):**

   - Consulta contactos donde `abierto_desde < ahora - 24 horas`.

   - Confirma en Chatwoot que el chat siga `open` y conserve la etiqueta `incompleto`.

   - Lo devuelve a `pending`, remueve únicamente la etiqueta `incompleto` (conservando cualquier otra etiqueta) y limpia `abierto_desde = null`.


## 3. Sitio Web Corporativo (Cloudflare Pages)

- **Tecnología:** Sitio estático ligero desarrollado en **HTML5 y CSS3** puros (sin dependencias pesadas ni servidor backend requerido).

- **Despliegue Continuo (CI/CD):** Alojado en **Cloudflare Pages** conectado directamente a su repositorio en GitHub; cada *push* a la rama principal compila y publica automáticamente en la red edge global de Cloudflare con TLS gestionado y cero consumo de recursos en el servidor.

