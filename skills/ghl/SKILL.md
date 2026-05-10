---
name: ghl
description: Use when working on any GoHighLevel (GHL) configuration task — agents, calendars, pipelines, websites, automations, or workflows. Load this first, then load the specific sub-skill for the task at hand.
---

# GHL — GoHighLevel: Índice de Configuración

## Overview

Skill raíz para cualquier trabajo en GoHighLevel. No repite contenido — enruta al sub-skill correcto según la tarea. Cargar solo el sub-skill necesario para mantener el contexto liviano.

## Sub-Skills disponibles

| Tarea                                                                     | Sub-skill           |
| ------------------------------------------------------------------------- | ------------------- |
| Agente IA conversacional: prompts, acciones, escenarios, multi-calendario | `ghl-agents`        |
| Calendarios: configuración, disponibilidad, ubicación, notificaciones     | `ghl-calendars`     |
| Campos personalizados de contacto: tipos, keys, variables, Contact Info   | `ghl-custom-fields` |
| Pipelines y etapas de oportunidades                                       | _(pendiente)_       |
| Sitios web, funnels, SEO en GHL                                           | _(pendiente)_       |
| Automatizaciones y workflows                                              | _(pendiente)_       |
| Correo con dominio propio (DKIM, SPF, DMARC)                              | _(pendiente)_       |

## Principio fundamental: nunca hardcodear

Nunca escribir en GHL un valor que puede vivir en una variable. Aplica a prompts, mensajes de workflow, páginas, y cualquier campo de texto en la plataforma.

| En lugar de...                     | Usar...                                      |
| ---------------------------------- | -------------------------------------------- |
| Nombre del negocio fijo            | `{{location.name}}` o `{{ai.business_name}}` |
| URL de política de privacidad fija | `{{custom_values.privacy_policy}}`           |
| Dirección fija                     | `{{location.address}}, {{location.city}}`    |
| Teléfono fijo                      | `{{location.phone}}`                         |
| Nombre del asesor fijo             | `{{appointment.user.first_name}}`            |

## Namespaces de variables en GHL

| Namespace              | Contenido                                         |
| ---------------------- | ------------------------------------------------- |
| `{{contact.*}}`        | Datos del contacto y campos personalizados        |
| `{{location.*}}`       | Datos de la cuenta/negocio — nunca hardcodear     |
| `{{appointment.*}}`    | Datos de citas agendadas                          |
| `{{custom_values.*}}`  | Textos, links y valores configurables del negocio |
| `{{ai.business_name}}` | Nombre del negocio en el contexto del agente IA   |
| `{{user.*}}`           | Usuario asignado al contacto                      |

---

## Sistema de auto-actualización

Este skill crece con el uso. Las siguientes reglas definen cuándo y cómo actualizar.

### Cuándo actualizar un sub-skill existente

Actualizar si durante la sesión ocurrió alguno de estos:

- Se descubrió un comportamiento de GHL que el skill no documenta
- Se confirmó que algo documentado ya no funciona así en la plataforma
- Se encontró una limitación no registrada
- Se probó una configuración y el resultado fue distinto al documentado

### Cuándo crear un nuevo sub-skill

Crear si se trabajó un tema de GHL que no tiene sub-skill todavía:

1. Verificar que el tema tiene cobertura en `help.gohighlevel.com/support`
2. Crear `skills/ghl-[tema]/SKILL.md` con la estructura estándar (ver CONTRIBUTING.md)
3. Agregar la entrada en la tabla "Sub-Skills disponibles" de este índice

### Cómo actualizar

1. Localizar el sub-skill afectado
2. Agregar o corregir solo la información verificada — nunca especular
3. Si es una limitación nueva: agregarla a la sección "Limitaciones conocidas" del sub-skill relevante
4. Si GHL deprecó algo: marcarlo con `[DEPRECADO - YYYY-MM]` en lugar de borrarlo
5. Si el cambio es relevante para la comunidad: abrir un Pull Request en el repositorio público

### Fuente de verdad

- Toda información debe poder verificarse en `help.gohighlevel.com/support`
- Si algo no tiene documentación oficial, marcarlo explícitamente: `[Observación empírica, sin doc oficial]`
- Incluir el link al artículo fuente cuando sea posible
