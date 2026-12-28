# 01. Arquitectura del Sistema y Flujo Conversacional

Este documento describe cómo interactúan Meta WhatsApp Cloud API, `n8n`, `PostgreSQL` y `Chatwoot` para operar bots conversacionales con escalamiento humano transparente y control automático de abandono (*timeouts*).

## 1. Integración Técnica entre Componentes

### Flujo de Webhooks y Comunicación (n8n ↔ Chatwoot)

1. **Ingreso de mensajes (Meta → Chatwoot):** Meta WhatsApp Cloud API entrega los mensajes entrantes a `Chatwoot` a través de Cloudflare Tunnel.

2. **De Chatwoot hacia n8n (Agent Bots):** En Chatwoot (v4.20.3), el *Agent Bot* se configura desde `Super Admin → Agent Bots` y envía cada evento al Webhook de `n8n` (`https://n8n.[tu-dominio]/webhook/[WEBHOOK_UUID]`). Por la protección SSRF de Chatwoot, que bloquea direcciones privadas, se usa la URL HTTPS pública.

3. **De n8n hacia Chatwoot (Red Interna):** Para enviar mensajes o actualizar estados, `n8n` realiza peticiones HTTP directamente por la red interna de contenedores sin salir a Internet:

```
POST http://cw-rails:3000/api/v1/accounts/{{cuenta_id}}/conversations/{{conversacion_id}}/messages
```


## 2. Máquina de Estados del Bot y Handoff Humano

El objetivo del diseño es evitar que la bandeja principal de agentes humanos en Chatwoot se sature con chats atendidos por el bot o abandonados a mitad del menú.

### Ciclo de Vida de una Conversación

```mermaid
%%{init: {"themeVariables": {"fontFamily": "arial"}}}%%
stateDiagram-v2  
    [*] --> Pendientes_Bot: Cliente escribe (Nuevo chat)  
    Pendientes_Bot --> Abiertas_Humano: Elige "Cotizar" o "Hablar con agente"  
    Pendientes_Bot --> Abiertas_Incompleto: 1h sin respuesta del cliente  
    Abiertas_Humano --> Pendientes_Bot: Fin de atención (quita etiqueta / presiona 0)  
    Abiertas_Incompleto --> Pendientes_Bot: 24h sin gestión (reseteo automático)  
    Abiertas_Incompleto --> Abiertas_Humano: Agente da seguimiento manual
```

### Reglas de Negocio y Etiquetas

| Situación | Estado en Chatwoot | Etiqueta Aplicada | Comportamiento del Bot |
| - | - | - | - |
| **Atención inicial / Menú** | `Pendientes` | *(Ninguna)* | Responde con menú de botones (Servicios, Cotizar, Agente) y registra timestamp en PostgreSQL (`contactos`). |
| **Solicitud de humano** | `Abiertas` | `humano` | Se silencia completamente y detiene el contador de *timeout*. Notifica al equipo en Chatwoot. |
| **Abandono (1 hora)** | `Abiertas` | `incompleto` | Un flujo programado cada 5 min detecta inactividad > 1h y marca el chat para seguimiento humano dentro de la ventana de 24h de WhatsApp. |
| **Expiración (24 horas)** | `Pendientes` | *(Se remueve)* | Si tras 24h el chat sigue abierto con `incompleto`, el bot limpia la etiqueta y devuelve la conversación al flujo inicial. |
| **Fin de atención humana** | `Pendientes` | *(Se remueve)* | Al retirar la etiqueta `humano` (o ingresar comando `0`), el usuario regresa al menú principal. |


### Reglas Operativas para Agentes y Pruebas

- **Seguimiento comercial:** Si aparece un chat con etiqueta `incompleto`, el agente debe remover la etiqueta y responder el mismo día antes de que cierre la ventana gratuita de 24 horas de Meta.

- **Descartar curiosos:** Si no requiere seguimiento, remover `incompleto` y cambiar a `Pendiente` (o dejar que expire a las 24h).

- **Reinicio de demos/pruebas:** Para probar el flujo desde cero con un mismo número, se debe eliminar la conversación en Chatwoot Web **y** eliminar la fila correspondiente en la tabla `contactos` de PostgreSQL.

