---
name: ghl-calendars
description: Use when creating or configuring a GHL calendar — setting name, description, meeting location, availability, booking rules, forms, confirmation, notifications, widget appearance, or calendar groups. Does not cover AI agent routing; for that, see ghl-agents.
---

# GHL — Configuración de Calendarios

Fuente oficial: https://help.gohighlevel.com/support/solutions/folders/155000000688

## Ruta para crear un calendario

**Calendars → Calendar Settings → Create Calendar → elegir tipo**

---

## Tipos de calendario

| Tipo                 | Uso                                                                      |
| -------------------- | ------------------------------------------------------------------------ |
| **Simple / Event**   | Un host, un servicio — calendario básico de reserva individual           |
| **Round Robin**      | Distribuye citas entre múltiples usuarios del equipo                     |
| **Personal Booking** | Igual a Round Robin pero limitado a un solo miembro, vinculado al perfil |
| **Class Booking**    | Múltiples contactos reservan el mismo slot (talleres, clases, grupos)    |
| **Collective**       | Requiere disponibilidad simultánea de varios usuarios                    |
| **Service Calendar** | Vinculado a servicios con precio, logo y grupo configurable              |

Fuente: https://help.gohighlevel.com/support/solutions/folders/155000000686

---

## Tab 1 — Detalles Básicos

| Campo                    | Detalle                                                                                                                           |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| **Logotipo**             | Imagen 180x180px — se muestra en el widget de reserva                                                                             |
| **Nombre**               | Admite variables de campos. El agente IA lo usa para enrutar intención en multi-calendario.                                       |
| **Descripción**          | Admite texto enriquecido. También usada por el agente IA para identificar el calendario correcto.                                 |
| **URL / Slug**           | Genera la URL pública: `/widget/bookings/[slug]`. Editar antes de guardar — usar kebab-case sin acentos. `[Observación empírica]` |
| **Grupo**                | Asigna el calendario a un Calendar Group existente. Ver sección Calendar Groups abajo.                                            |
| **Título de la reunión** | Nombre del evento en la invitación. Admite variables. Ej: `Reunión con {{location.name}} \| {{contact.first_name}}`               |
| **Color de conferencia** | Color fijo para sincronización con Google Calendar. Solo colores predeterminados del sistema (ver abajo).                         |

### Colores de conferencia disponibles

`#D50000` · `#E67C73` · `#F4511E` · `#F6BF26` · `#33B679` · `#039BE5` · `#3F51B5` · `#7986CB` · `#8E24AA` · `#616161`

No se pueden agregar colores personalizados — solo los predeterminados listados. `[Observación empírica]`

---

## Tab 2 — Personal & Ubicación

**Personal:** seleccionar los usuarios del sistema que atenderán este calendario. Un usuario como mínimo.

**Lugar de reunión:** por usuario asignado. Opciones:

| Opción             | Descripción                                                                              | Dinámico                   |
| ------------------ | ---------------------------------------------------------------------------------------- | -------------------------- |
| **Phone**          | El asesor llama al contacto                                                              | N/A                        |
| **Address**        | Dirección física — usar `{{location.address}}, {{location.city}}` en lugar de texto fijo | N/A                        |
| **Custom**         | URL o dirección libre — Zoom estático, Teams, dirección personalizada                    | No                         |
| **Zoom**           | Link único por cita — requiere Zoom integrado en My Profile del usuario                  | Sí (Round Robin / Service) |
| **Google Meet**    | Link único por cita — requiere Google Calendar vinculado en My Profile                   | Sí (Round Robin / Service) |
| **Ask the booker** | El contacto elige la ubicación al reservar                                               | —                          |

**Multiple Meeting Location:** activar varias opciones simultáneamente. El widget muestra todas para que el contacto elija. Requiere **widget Neo** y un solo team member.

Event/Simple Calendar **no soporta** Zoom/Meet dinámico — solo Custom o Address.

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000002706-multiple-meeting-location-selector-in-calendar

---

## Tab 3 — Disponibilidad

### Disponibilidad de reserva

Vinculada a los horarios configurados en el **perfil del usuario** (My Profile → Availability). Cada usuario puede tener horarios propios que el calendario hereda.

### Reglas de reserva

| Campo                         | Descripción                                                                              |
| ----------------------------- | ---------------------------------------------------------------------------------------- |
| **Duración de la reunión**    | Duración de cada cita en minutos                                                         |
| **Intervalo de reunión**      | Frecuencia con que aparecen los slots disponibles en el widget (ej: cada 15, 30, 60 min) |
| **Buffer Time**               | Tiempo bloqueado antes y/o después de cada cita (preparación, traslado)                  |
| **Minimum Scheduling Notice** | Anticipación mínima requerida para agendar (en horas o días)                             |
| **Date Range**                | Cuántos días hacia adelante puede agendarse una cita                                     |
| **Appointments per Slot**     | Citas simultáneas permitidas en el mismo horario                                         |
| **Appointments per Day**      | Límite máximo de citas diarias para este calendario                                      |

Fuente: https://help.gohighlevel.com/support/solutions/articles/48001155718-adjusting-availability-settings-for-individual-calendars

---

## Tab 4 — Configuración Avanzada

### Sub-tab: Formulario & Confirmación

| Campo                        | Opciones / Detalle                                                                           |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| **Formulario**               | Predeterminado (nombre, apellido, email, teléfono) o formulario personalizado creado en GHL  |
| **Página de confirmación**   | 3 modos: **Por defecto** (mensaje interno GHL) / **Redirigir a URL** / **Custom Form Rules** |
| **Meta Pixel ID**            | ID del pixel de Facebook/Meta para tracking de conversiones de reserva                       |
| **Auto-confirmar reuniones** | Toggle — si está activo, la cita se confirma al instante; si no, queda en estado "pendiente" |

### Sub-tab: Payments (Pagos)

Activar si el calendario requiere pago al momento de reservar. Configurar pasarela de pago y monto.

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000000875-collecting-payments-in-calendars

### Sub-tab: Notificaciones y Políticas

#### 6 tipos de notificación

| Tipo                     | Cuándo se dispara                          |
| ------------------------ | ------------------------------------------ |
| **Booked (Unconfirmed)** | Al reservar cuando la cita queda pendiente |
| **Booked (Confirmed)**   | Al confirmar la cita                       |
| **Cancellation**         | Al cancelar o marcar no-show               |
| **Reschedule**           | Al cambiar fecha u hora                    |
| **Reminder**             | Antes de la cita (tiempo configurable)     |
| **Follow-up**            | Después de la cita (tiempo configurable)   |

**Canales:** Email · In-App · SMS · WhatsApp

**Receptores:** Contact · Guest · User (asesor) · Additional emails/phones

> Alternativa recomendada: desactivar las notificaciones del calendario y gestionarlas desde **Workflows** para mayor control y personalización.

#### Configuraciones adicionales

| Configuración                             | Descripción                                                                                                |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Asignación de contactos**               | Asignar automáticamente el contacto al usuario del calendario al agendar                                   |
| **Permitir reprogramación / cancelación** | Habilita al contacto para reagendar o cancelar desde el link de confirmación                               |
| **Notas de invitación**                   | Texto que aparece en el evento de calendarios externos (Google, Outlook, iCloud)                           |
| **Invitaciones por email**                | Toggle — permite que Google, Outlook e iCloud envíen emails de invitación y actualización a los asistentes |

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000003441-calendar-email-in-app-sms-whatsapp-appointment-notifications

### Sub-tab: Apariencia del Widget

> Las personalizaciones de esta sección **solo funcionan con widget Neo**. El widget Classic no las soporta.

| Campo                      | Descripción                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Imagen de portada**      | 180x180px — imagen decorativa en el widget                                                            |
| **Estilo del widget**      | Classic o Neo                                                                                         |
| **Color principal**        | Color de botones, fechas y slots — selector libre (cualquier color HEX)                               |
| **Color de fondo**         | Color de fondo del widget — selector libre                                                            |
| **Texto del botón**        | Texto del CTA de reserva (ej: "Agendar cita", "Reservar visita")                                      |
| **Toggles de visibilidad** | Mostrar u ocultar: título del calendario, descripción, detalles (duración, fecha, hora, zona horaria) |
| **Allow Select Staff**     | Permite al contacto elegir el asesor al reservar                                                      |
| **Remover logo**           | Oculta el logo del calendario en el widget                                                            |
| **Código personalizado**   | Campo para insertar código adicional — uso no documentado oficialmente `[Observación empírica]`       |

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000001529-calendar-widget-customization

---

## Calendar Groups (Grupos de calendarios)

Permiten agrupar múltiples calendarios bajo un solo enlace de reserva. El contacto elige entre los calendarios del grupo.

**Ruta:** Calendars → Calendar Settings → **Crear Grupo**

**Parámetros del grupo:**

- Nombre y descripción opcional
- Plantilla: Classic o Neo
- URL / slug propio del grupo
- Calendarios asignados (deben existir previamente)

**Usos:** organizar por departamento, servicio, o equipo. Solo calendarios en un grupo pueden incluirse en un Service Menu.

Fuente: https://help.gohighlevel.com/support/solutions/articles/48001161037-highlevel-group-calendar-overview-and-setup-guide

---

## Calendarios vinculados y de conflicto

**Calendarios vinculados:** importan eventos de Google, Outlook, iCloud para mostrar disponibilidad real.

**Calendarios de conflicto:** bloquean slots en GHL cuando hay eventos en calendarios externos marcados como "OCUPADO".

Configuración: **Settings → Calendars → pestaña Connections → + Add New**

Fuente: https://help.gohighlevel.com/support/solutions/articles/155000002374-setting-up-linked-calendars-conflict-calendars

---

## Multi-calendario con el agente IA

El **nombre** y la **descripción** del calendario son los campos que el agente IA usa para enrutar la intención del contacto. Las palabras clave adicionales se configuran en el agente (Bot Goals → Appointment Booking → AI Description), no aquí.

Ver skill `ghl-agents` para detalles de configuración multi-calendario.

---

## Limitaciones conocidas

| Limitación                     | Detalle                                                                    |
| ------------------------------ | -------------------------------------------------------------------------- |
| Zoom/Meet dinámico             | Solo en Round Robin y Service Calendar — Event/Simple usa links estáticos  |
| Multiple Meeting Location      | Requiere widget Neo y un solo team member                                  |
| Widget customizations          | Solo funcionan con Neo — Classic no las soporta                            |
| Colores de conferencia         | Solo los 10 colores predeterminados del sistema — no se pueden agregar más |
| Service Calendar slot interval | Fijo en 15 minutos — no configurable                                       |
| Conflict calendar              | Solo bloquea slots si el evento externo está marcado como "OCUPADO"        |
| Calendar Groups                | No crean calendarios — son contenedores de calendarios existentes          |
| Publicar ≠ Guardar             | Los cambios requieren guardado explícito para activarse                    |

---

## Auto-actualización

Si durante la sesión se descubre algo nuevo sobre calendarios en GHL:

- **Parámetro nuevo** → agregar a la tab y sub-tab correspondiente
- **Tipo de calendario nuevo** → agregar a la tabla de tipos
- **Limitación nueva** → agregar a "Limitaciones conocidas"
- **Algo deprecado** → marcar `[DEPRECADO - YYYY-MM]`, no borrar
- **Fuente:** incluir siempre el link a `help.gohighlevel.com/support/...`
- **Sin doc oficial:** marcar `[Observación empírica, sin doc oficial]`
