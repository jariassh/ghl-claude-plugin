# ghl-claude-plugin

Plugin de Claude Code con skills para GoHighLevel (GHL). Permite configurar agentes IA, calendarios, workflows, pipelines y más, directamente asistido por Claude Code con conocimiento basado en la documentación oficial de GHL.

---

## Instalación

**Paso 1 — Agregar el marketplace:**

```bash
claude plugins marketplace add jariassh/ghl-claude-plugin
```

**Paso 2 — Instalar el plugin:**

```bash
claude plugins install ghl-claude-plugin -s user
```

Reinicia Claude Code. Las skills estarán disponibles automáticamente en tus sesiones.

> Para actualizar a una versión nueva: `claude plugins update ghl-claude-plugin`

---

## Skills disponibles

| Skill           | Cuándo usarla                                                              |
| --------------- | -------------------------------------------------------------------------- |
| `ghl`           | Punto de entrada para cualquier tarea en GHL — carga el sub-skill correcto |
| `ghl-agents`    | Configurar agente IA: prompts, Bot Goals, multi-calendario, Human Handover |
| `ghl-calendars` | Crear o configurar calendarios: disponibilidad, notificaciones, tipos      |

### En construcción

| Skill           | Tema                                 |
| --------------- | ------------------------------------ |
| `ghl-workflows` | Automatizaciones y workflows         |
| `ghl-pipelines` | Pipelines y etapas de oportunidades  |
| `ghl-websites`  | Sitios web, funnels y SEO            |
| `ghl-email`     | Correo con dominio propio (DKIM/SPF) |

---

## Uso

En cualquier sesión de Claude Code trabajando con GHL, carga primero la skill raíz:

```
/ghl
```

Claude te indicará qué sub-skill cargar según la tarea. Por ejemplo, para configurar un agente IA:

```
/ghl-agents
```

---

## Auto-actualización de skills

Este plugin está diseñado para crecer con el uso. Cuando trabajes con GHL en una sesión de Claude Code y descubras algo nuevo (comportamiento, limitación, configuración), actualiza el skill correspondiente antes de cerrar la sesión.

**Reglas:**

- Solo documentar lo verificado en la plataforma o en `help.gohighlevel.com/support`
- Si no hay doc oficial, marcar como `[Observación empírica, sin doc oficial]`
- Si GHL deprecó algo, marcarlo con `[DEPRECADO - YYYY-MM]` en lugar de borrarlo
- Si el aprendizaje es útil para otros, abrí un Pull Request

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para el flujo completo de contribución.

---

## Fuente de verdad

Todo el contenido de las skills está basado en la documentación oficial:
[help.gohighlevel.com/support](https://help.gohighlevel.com/support)

---

## Contribuir

¿Encontraste algo que falta o está desactualizado? ¡Las contribuciones son bienvenidas!

Lee [CONTRIBUTING.md](CONTRIBUTING.md) para conocer el proceso completo.

---

## Licencia

MIT
