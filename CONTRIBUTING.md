# Guía de Contribución / Contribution Guide

---

## Español

### ¿Quién puede contribuir?

Cualquier persona que use Claude Code con GoHighLevel. No se necesita experiencia en programación — solo conocimiento de la plataforma GHL y capacidad de verificar la información en la documentación oficial.

### ¿Qué se puede contribuir?

- **Actualizar un skill existente:** si GHL cambió algo que ya está documentado, o falta información que confirmaste en la plataforma
- **Crear un nuevo skill:** si trabajaste un tema de GHL que no tiene skill todavía (workflows, pipelines, websites, email, etc.)
- **Corregir errores:** si algo documentado es incorrecto o ya no funciona así

### Proceso de contribución

1. **Fork** — haz un fork del repositorio a tu cuenta de GitHub
2. **Rama** — crea una rama descriptiva:
   ```bash
   git checkout -b update/ghl-agents-human-handover
   git checkout -b add/ghl-workflows
   ```
3. **Cambios** — edita o crea el archivo correspondiente en `skills/`
4. **Commit** — con mensaje claro:
   ```bash
   git commit -m "feat: add ghl-workflows skill"
   git commit -m "fix: correct human handover retry limit in ghl-agents"
   git commit -m "update: mark Zoom dynamic links as deprecated in ghl-calendars"
   ```
5. **Pull Request** — abre un PR hacia la rama `main` de este repositorio

### Criterios de aceptación

Un PR será aceptado si cumple **todos** estos puntos:

| Criterio                         | Detalle                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| Fuente oficial                   | El contenido puede verificarse en `help.gohighlevel.com/support` — incluir el link |
| Sin referencias a proyectos      | No puede mencionar clientes, negocios o configuraciones específicas                |
| Estructura estándar              | Sigue la estructura de skills existentes (ver abajo)                               |
| Genérico                         | Aplica a cualquier sub-cuenta de GHL, no a un caso particular                      |
| Observaciones empíricas marcadas | Si no hay doc oficial, marcado como `[Observación empírica, sin doc oficial]`      |
| Deprecaciones marcadas           | Si algo fue eliminado de GHL, marcado con `[DEPRECADO - YYYY-MM]`                  |

### Estructura estándar de un skill nuevo

```markdown
---
name: ghl-[tema]
description: Use when [descripción de cuándo cargar este skill — triggers específicos]. Load ghl skill first for variable namespaces.
---

# GHL — [Título del tema]

Fuente oficial: https://help.gohighlevel.com/support/...

## [Sección principal]

[Contenido verificado con fuentes]

## Limitaciones conocidas

| Limitación | Detalle |
| ---------- | ------- |
| ...        | ...     |

## Auto-actualización

Si durante la sesión se descubre algo nuevo sobre [tema] en GHL:

- **[Tipo de cambio]** → [dónde y cómo actualizarlo]
- **Algo deprecado** → marcar `[DEPRECADO - YYYY-MM]`, no borrar
- **Fuente:** incluir siempre el link a `help.gohighlevel.com/support/...`
- **Sin doc oficial:** marcar `[Observación empírica, sin doc oficial]`
```

**Importante al crear un nuevo skill:** agregar la entrada en la tabla "Sub-Skills disponibles" de `skills/ghl/SKILL.md`.

### Herramientas recomendadas para contribuir

Estas no son requisitos del plugin en sí — son herramientas que facilitan el trabajo de quienes quieren crear o editar skills y manejar PRs desde Claude Code.

| Herramienta     | Para qué sirve                                                | Cómo instalar                                                                                                                                                                                 |
| --------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `skill-creator` | Crear, editar y validar skills siguiendo las buenas prácticas | Plugin oficial de Anthropic: `/plugin install skill-creator@claude-plugins-official` · [Ver en GitHub](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator) |
| `git-workflow`  | Manejar ramas, commits y PRs con convenciones profesionales   | `npx skills add supercent-io/skills-template@git-workflow -g` · [Ver en skills.sh](https://skills.sh/supercent-io/skills-template/git-workflow)                                               |

### Convenciones de idioma

- Skills: en español (mercado objetivo LATAM y España)
- Descripciones del frontmatter (`description:`): en inglés (las usa Claude Code internamente para decidir cuándo cargar el skill)
- README y CONTRIBUTING: en español e inglés

---

## English

### Who can contribute?

Anyone who uses Claude Code with GoHighLevel. No programming experience needed — just knowledge of the GHL platform and the ability to verify information against official documentation.

### What can be contributed?

- **Update an existing skill:** if GHL changed something already documented, or information is missing that you confirmed on the platform
- **Create a new skill:** if you worked on a GHL topic that doesn't have a skill yet (workflows, pipelines, websites, email, etc.)
- **Fix errors:** if something documented is incorrect or no longer works that way

### Contribution process

1. **Fork** — fork the repository to your GitHub account
2. **Branch** — create a descriptive branch:
   ```bash
   git checkout -b update/ghl-agents-human-handover
   git checkout -b add/ghl-workflows
   ```
3. **Changes** — edit or create the corresponding file in `skills/`
4. **Commit** — with a clear message:
   ```bash
   git commit -m "feat: add ghl-workflows skill"
   git commit -m "fix: correct human handover retry limit in ghl-agents"
   git commit -m "update: mark Zoom dynamic links as deprecated in ghl-calendars"
   ```
5. **Pull Request** — open a PR toward the `main` branch of this repository

### Acceptance criteria

A PR will be accepted if it meets **all** of these:

| Criteria                      | Detail                                                                       |
| ----------------------------- | ---------------------------------------------------------------------------- |
| Official source               | Content can be verified at `help.gohighlevel.com/support` — include the link |
| No project references         | Must not mention specific clients, businesses, or particular configurations  |
| Standard structure            | Follows the structure of existing skills (see below)                         |
| Generic                       | Applies to any GHL sub-account, not a specific case                          |
| Empirical observations marked | If no official doc, marked as `[Empirical observation, no official doc]`     |
| Deprecations marked           | If something was removed from GHL, marked with `[DEPRECATED - YYYY-MM]`      |

### Standard structure for a new skill

```markdown
---
name: ghl-[topic]
description: Use when [description of when to load this skill — specific triggers]. Load ghl skill first for variable namespaces.
---

# GHL — [Topic title]

Official source: https://help.gohighlevel.com/support/...

## [Main section]

[Verified content with sources]

## Known limitations

| Limitation | Detail |
| ---------- | ------ |
| ...        | ...    |

## Auto-update

If during the session something new is discovered about [topic] in GHL:

- **[Type of change]** → [where and how to update it]
- **Something deprecated** → mark `[DEPRECATED - YYYY-MM]`, do not delete
- **Source:** always include the link to `help.gohighlevel.com/support/...`
- **No official doc:** mark `[Empirical observation, no official doc]`
```

**Important when creating a new skill:** add the entry to the "Available Sub-Skills" table in `skills/ghl/SKILL.md`.

### Recommended tools for contributors

These are not plugin requirements — they are tools that make it easier to create or edit skills and manage PRs from within Claude Code.

| Tool            | Purpose                                                         | How to install                                                                                                                                                                               |
| --------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `skill-creator` | Create, edit, and validate skills following best practices      | Official Anthropic plugin: `/plugin install skill-creator@claude-plugins-official` · [View on GitHub](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator) |
| `git-workflow`  | Manage branches, commits, and PRs with professional conventions | `npx skills add supercent-io/skills-template@git-workflow -g` · [View on skills.sh](https://skills.sh/supercent-io/skills-template/git-workflow)                                             |

### Language conventions

- Skills: in Spanish (target market: LATAM and Spain)
- Frontmatter descriptions (`description:`): in English (used by Claude Code internally to decide when to load the skill)
- README and CONTRIBUTING: in Spanish and English
