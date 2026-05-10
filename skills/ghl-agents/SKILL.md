---
name: ghl-agents
description: Use when configuring a GHL Conversation AI agent — writing prompts, setting up Bot Goals (contact info actions, appointment booking, human handover), configuring multi-calendar routing, or adjusting advanced settings. Load ghl skill first for variable namespaces.
---

# GHL — Configuración de Agentes IA (Conversation AI)

Fuente oficial: https://help.gohighlevel.com/support/solutions/folders/155000000929

## Plantillas al crear un bot nuevo

Al crear un bot en **AI Agents → Conversation AI → Create New Bot**, GHL ofrece dos plantillas iniciales:

- **General Q&A Template** — para soporte y consultas generales
- **Appointment Booking Template** — para programación y gestión de citas

Las plantillas solo pre-rellenan los prompts iniciales. Los 3 campos son completamente editables después de la creación.

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000004401-setting-up-conversation-ai

## Los 3 campos de prompt

Los 3 campos están en la pestaña **Bot Goals → Prompt**. Todos son editables:

| Campo en GHL                             | Nombre en UI (ES)     | Propósito                                                                   |
| ---------------------------------------- | --------------------- | --------------------------------------------------------------------------- |
| **"Who is the bot?"**                    | Personalidad          | Identidad, tono, nombre del agente, restricciones de comportamiento         |
| **Goal / Intent**                        | Objetivo              | Función principal del bot — qué quiere lograr en cada interacción           |
| **"Anything else the Bot should know?"** | Información adicional | Contexto del negocio, servicios, reglas de conversación, flujo de preguntas |

**Nota:** El campo Goal/Objetivo SÍ es editable. La plantilla solo lo pre-rellena; no lo bloquea.

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000002255-customize-your-ai-responses-using-prompts

### Reglas de formato

- **Markdown en los prompts: SÍ recomendado.** El LLM que corre detrás de GHL interpreta la estructura markdown (##, -, ✗/✓, negrita) y sigue las instrucciones con más precisión. Usar headers, bullets y ejemplos de contraste mejora los resultados.
- **Markdown en las respuestas al cliente: NO.** GHL no renderiza markdown en el chat — el bot debe responder con texto plano, sin `**`, `#` ni `---` en sus mensajes al usuario.
- Agregar variables con el botón **+ Add Custom Values** — no escribirlas a mano si la UI lo permite
- El campo "Información adicional" admite hasta 2,000 caracteres en bots basados en formularios
- Mantener información estática bajo 100-200 palabras (recomendación de GHL)

## Mejores prácticas de prompting (AI Prompting 101)

Estructura recomendada por GHL para los prompts:

1. **Role (Rol):** Define la persona y contexto. Especifica cómo debe interactuar el bot. Usa lenguaje coloquial y mantén una "persona de asistente humano".
2. **Task (Tarea):** Instrucciones claras y objetivos específicos. Prompts vagos generan respuestas inesperadas.
3. **Guidelines (Directrices):** Límites de comportamiento — qué puede y qué no puede hacer el bot.

**Técnicas avanzadas:**

- Repetir instrucciones críticas varias veces para reforzar el comportamiento
- Proporcionar ejemplos concretos de respuestas esperadas (más efectivo que describir)
- Probar con **Bot Trial** y ajustar iterativamente
- Usar delimitadores como `>`, `"""` para destacar información importante dentro de un campo

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000002254-ai-prompting-101

## Reglas de captura de datos

1. La pregunta por el nombre debe incluir la palabra **"nombre"** de forma explícita para que GHL mapee el campo correctamente
2. Preguntar servicio de interés después del nombre — nunca invertir el orden
3. No repetir preguntas sobre datos que el contacto ya mencionó
4. Máximo 2 preguntas por mensaje
5. Estructura mínima de mensaje: validación de lo anterior + transición + pregunta

## Bot Goals — Acciones disponibles

Las acciones se configuran en **AI Agents → Conversation AI → Bot Goals → Setup Your Actions**. No van en el texto del prompt.

### Contact Info (actualización de campos)

- Solo actualiza campos vacíos — no sobrescribe datos existentes
- Email y teléfono se actualizan automáticamente sin necesidad de esta acción
- Campos custom requieren al menos 2 ejemplos de salida para entrenar la IA
- Después de configurar cada acción, actualizar el prompt para instruir al bot a solicitar ese dato — si no está en el prompt, el bot no lo pedirá
- **[Observación empírica]** Los campos de tipo **Dropdown NO aparecen como opción seleccionable** en el Contact Info action — usar **Short Text** para cualquier campo que el bot deba capturar via esta acción

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000004097-bot-actions-add-contact-info

### Appointment Booking

**Calendario único:** seleccionar el calendario y configurar comportamiento post-reserva (pausar bot, activar workflow).

Sub-característica: **Transfer Employee Post Appointment Booking** — transfiere la conversación a otro bot una vez completada la reserva.

**Múltiples calendarios:**

1. Seleccionar los calendarios a incluir — GHL toma automáticamente el nombre y descripción de cada calendario
2. Por cada calendario, agregar una **Descripción IA** (AI Description) con palabras clave adicionales que ayuden al bot a identificar la intención del contacto → esto va en el agente, no en el calendario
3. Definir un **calendario fallback** para solicitudes que no coincidan con ninguno
4. El bot elige el calendario comparando la entrada del usuario contra: nombre del calendario + descripción del calendario + descripción IA del agente

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000006559-conversation-ai-multiple-calendars-support-for-appointment-booking

### Trigger Workflow (Activar flujo de trabajo)

Dispara un workflow publicado cuando se cumple una condición conversacional.

Configuración:

- **Nombre de acción:** identificador personalizado (ej: "Workflow de suscripción")
- **Workflow a disparar:** seleccionar del menú desplegable — debe estar publicado
- **Condición de disparo:** descripción concisa que guía a la IA (ej: "El cliente quiere comprar la suscripción")

Limitaciones:

- No configurar el mismo trigger en Workflow Automation y en el bot simultáneamente — causaría ejecución duplicada
- Si varios triggers coinciden a la vez, la priorización la decide la IA
- El bot debe tener nombre asignado antes de acceder a esta acción

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000004098-trigger-a-workflow-within-conversation-ai

### Stop Bot (Detener el bot)

Detiene el bot para ese contacto basándose en reglas o palabras clave definidas. Una vez detenido, el bot no vuelve a responder a ese contacto salvo reinicio manual o por workflow.

Es una de varias formas de detener el bot:

- **Stop Bot action** (en Bot Goals) — basado en condiciones conversacionales
- **Max Messages** (en Bot Settings) — límite de mensajes por conversación
- **Desactivar manualmente** en la vista de Conversations

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000005427-conversation-ai-agents-dashboard [Observación empírica complementada con doc oficial]

### Human Handover (Transferencia a humano)

Transfiere la conversación a un humano cuando se cumple alguno de estos criterios:

- **Human Requested:** el contacto pide hablar con una persona (se pueden personalizar las frases que lo activan)
- **Lack of Information:** el bot no tiene información relevante para responder
- **Failed to Resolve Issue:** múltiples intentos fallidos (máximo 2 reintentos)

Acciones disponibles post-transferencia: asignar a usuario, mensaje final de despedida, pausar bot (por horas/días/minutos), crear tarea, agregar tags (default: `human_handover`).

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000005615-conversation-ai-human-handover-action

### Transfer Bot (Transferir bot)

Redirige la conversación a uno de estos 4 destinos:

1. **Live Chat** — transfiere a representante humano en tiempo real
2. **Another Bot** — dirige a otro bot publicado (útil para dividir por tema o idioma)
3. **Workflow** — inicia una automatización (reservas, emails, actualización de contactos)
4. **Agent/Team** — asigna a usuario o equipo específico con filtros opcionales

Se puede controlar con Condition Steps (basados en tags o atributos) y Wait Steps (para retrasar la transferencia).

Si no hay agentes disponibles: se puede configurar fallback, dejar mensaje o reintentar.

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000005371-conversation-ai-transfer-bot-action

### Auto Follow-Up (Seguimiento automático)

Envía mensajes automáticos a contactos inactivos sin necesidad de workflows externos.

**3 escenarios detectados automáticamente:**

1. Contacto dejó de responder — envía seguimiento tras inactividad
2. Contacto indicó que está ocupado — reagrupa cuando indica disponibilidad
3. Contacto solicitó seguimiento en una hora específica — respeta esa hora

**Configuración:**

- Hasta **5 secuencias** de seguimiento por escenario
- Retraso configurable en minutos, horas o días
- Mensajes generados por IA o personalizados manualmente
- Opción de activar un workflow en cada secuencia
- Horarios activos para respetar zonas horarias
- Cambio dinámico de canal (ej: Chat → SMS, Facebook → WhatsApp)

**Comportamiento automático:**

- Se suprime si el contacto muestra desinterés, frustración o cierre natural
- Se cancela si el contacto responde antes del seguimiento programado

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000005500-conversation-ai-auto-follow-up-action

## Configuración avanzada

| Configuración                       | Descripción                                                                        |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| Tiempo de espera antes de responder | 5–20 segundos recomendado — crea flujo natural                                     |
| Límite máximo de mensajes           | Al alcanzarlo, el bot se detiene; se puede reiniciar manualmente o por workflow    |
| Enviar bot a dormir                 | Desactiva el bot temporalmente cuando un agente responde manualmente               |
| Bot Trial                           | Herramienta para probar el bot antes de publicarlo — usar siempre antes del deploy |

## Canales disponibles

SMS, Email, Facebook Messenger, Instagram, Live Chat. Se activan por canal en la configuración del bot.

## Bot primario vs no primario

Un solo bot puede ser **primario** por sub-cuenta. El bot primario responde en todos los canales no asignados a otro bot. Los bots no primarios se asignan a canales o contactos específicos.

## Limitaciones conocidas

| Limitación                 | Detalle                                                                       |
| -------------------------- | ----------------------------------------------------------------------------- |
| Markdown en respuestas     | GHL no renderiza markdown en el chat — el bot debe responder en texto plano   |
| Contact Info               | Solo actualiza campos vacíos — no sobrescribe                                 |
| Multi-calendario           | Solo disponible para bots basados en prompts, no en flujos (flow builder)     |
| Publicar ≠ Guardar         | Los cambios requieren publicación explícita para activarse                    |
| Trigger Workflow duplicado | No configurar el mismo trigger en Workflow Automation y en Bot Goals a la vez |
| Información adicional      | Límite de 2,000 caracteres en bots basados en formulario                      |

## Variables disponibles en prompts

Usar el botón **+ Add Custom Values** en la UI para insertarlas sin errores tipográficos.

### Location (subcuenta/negocio)

```
{{location.name}}          — nombre del negocio
{{location.full_address}}  — dirección completa (SÍ existe — confirmado)
{{location.address}}       — solo calle y número
{{location.city}}          — ciudad
{{location.state}}         — provincia/estado
{{location.country}}       — país
{{location.postal_code}}   — código postal
{{location.phone}}         — teléfono de la subcuenta
{{location.email}}         — email de la subcuenta
{{location.website}}       — sitio web
{{location.logo_url}}      — URL del logo
```

### Contact (prospecto/cliente)

```
{{contact.first_name}}     — primer nombre
{{contact.last_name}}      — apellido
{{contact.name}}           — nombre completo
{{contact.email}}          — email
{{contact.phone}}          — teléfono
{{contact.company_name}}   — empresa del contacto
{{contact.full_address}}   — dirección completa del contacto
{{contact.city}}           — ciudad del contacto
{{contact.state}}          — provincia del contacto
```

### Fecha y hora

```
{{right_now.date}}         — fecha actual completa
```

### Custom Values (valores personalizados de la subcuenta)

```
{{custom_values.NOMBRE_CLAVE}}  — valor personalizado definido en Configuración → Custom Values
```

Fuente: https://growthable.io/gohighlevel-tutorials/general-articles/list-of-custom-values-for-gohighlevel/ [tercero confirmado] + confirmación empírica del usuario

---

**Nota sobre `{{ai.business_name}}`:** No está documentada en fuentes oficiales. Puede ser un custom value creado manualmente o un alias de `{{location.name}}`. Usar `{{location.name}}` como alternativa confirmada.

---

## Variables de appointment (en workflows de recordatorio)

```
{{appointment.start_time}}        — fecha + hora completa
{{appointment.only_start_time}}   — solo hora
{{appointment.only_start_date}}   — solo fecha
{{appointment.meeting_location}}  — ubicación del calendario
{{appointment.reschedule_link}}   — link para reagendar
{{appointment.user.first_name}}   — nombre del asesor asignado
```

Usar `{{appointment.reschedule_link}}`, NO `{{reschedule_link}}`.

## Auto-actualización

Si durante la sesión se descubre algo nuevo sobre el agente IA en GHL:

- **Comportamiento nuevo o corregido** → actualizar la sección correspondiente
- **Limitación no documentada** → agregar a "Limitaciones conocidas" con detalle
- **Variable nueva confirmada** → agregar al bloque de variables con descripción
- **Algo deprecado** → marcar `[DEPRECADO - YYYY-MM]`, no borrar
- **Fuente:** incluir siempre el link a `help.gohighlevel.com/support/...`
- **Sin doc oficial:** marcar `[Observación empírica, sin doc oficial]`
