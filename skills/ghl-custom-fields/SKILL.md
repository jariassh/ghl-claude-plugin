---
name: ghl-custom-fields
description: This skill should be used when the user asks to "create a custom field", "add a custom field to contacts", "create a contact field", "what key should I use for a field", "suggest a field name and key", "configure custom fields for GHL", or needs to capture additional contact data beyond GHL's standard fields. Also use when configuring a Contact Info action in Conversation AI that requires a custom field.
---

# GHL — Campos Personalizados (Custom Fields)

Fuente oficial: https://help.gohighlevel.com/support/solutions/articles/48001161579-how-to-use-custom-fields

## Dónde se crean

**Settings → Custom Fields → [selector de objeto: Contact / Opportunity]**

Importante: una vez creado, el campo no puede cambiar de objeto. Definir bien el objeto antes de guardar.

## Nombre vs. Clave (Key)

Todo campo personalizado tiene dos identificadores:

|                           | Propósito                                     | Ejemplo               |
| ------------------------- | --------------------------------------------- | --------------------- |
| **Nombre (display name)** | Lo que ve el usuario en la UI                 | "Proyecto de interés" |
| **Clave (key/field key)** | Lo que usa la variable en prompts y workflows | `project_interest`    |

GHL genera la key automáticamente desde el nombre. **Siempre editar la key antes de guardar** — una vez guardado no se puede cambiar.

### Convención de nombres recomendada

- Nombre display: en español, legible para el usuario ("Proyecto de interés")
- Key: en inglés, snake_case, descriptiva (`project_interest`)
- Sin espacios, acentos ni caracteres especiales en la key
- Variable resultante: `{{contact.FIELD_KEY}}`

### Cuando sugerir campos personalizados

Siempre incluir nombre display + key + tipo + variable resultante:

```
Nombre:   Proyecto de interés
Key:      project_interest
Tipo:     Short Text  ← si el bot lo va a capturar via Contact Info action
          Dropdown    ← si solo se usa en formularios o actualizaciones manuales
Variable: {{contact.project_interest}}
```

## Tipos de campo disponibles

| Tipo               | Cuándo usarlo                                | Compatible con Contact Info action   |
| ------------------ | -------------------------------------------- | ------------------------------------ |
| **Short Text**     | Respuestas cortas de texto libre             | ✅ Sí                                |
| **Long Text**      | Notas o respuestas extensas                  | ✅ Sí                                |
| **Date Picker**    | Fechas (cita preferida, fecha de nacimiento) | ✅ Sí                                |
| **Phone**          | Número de teléfono adicional                 | ✅ Sí                                |
| **Email**          | Email adicional                              | ✅ Sí                                |
| **URL**            | Sitios web, links                            | ✅ Sí                                |
| **Dropdown**       | Lista fija de opciones conocidas             | ❌ No aparece en Contact Info action |
| **Radio Select**   | Selección única visible                      | ❌ No confirmado                     |
| **Checkbox Group** | Selección múltiple                           | ❌ No confirmado                     |

> **Limitación confirmada [Observación empírica]:** Los campos de tipo **Dropdown no aparecen como opción seleccionable** en el Contact Info action de Conversation AI. Para campos que el bot debe actualizar, usar **Short Text** aunque los valores sean un conjunto fijo — la IA igualmente mapea la respuesta al valor correcto mediante los ejemplos de salida configurados.

## Campos estándar que ya existen (no duplicar)

Estos campos existen por defecto en GHL y no requieren campo custom:

```
{{contact.first_name}}   — primer nombre
{{contact.last_name}}    — apellido
{{contact.name}}         — nombre completo
{{contact.email}}        — email principal
{{contact.phone}}        — teléfono principal
{{contact.address1}}     — dirección
{{contact.city}}         — ciudad
{{contact.state}}        — provincia/estado
{{contact.country}}      — país
{{contact.postal_code}}  — código postal
{{contact.company_name}} — empresa
{{contact.website}}      — sitio web
{{contact.source}}       — fuente del lead
{{contact.date_of_birth}}— fecha de nacimiento
```

Solo crear campo custom cuando el dato no existe como campo estándar.

## Integración con Conversation AI (Contact Info action)

Al usar un campo custom en el **Bot Goals → Contact Info action**:

1. Crear el campo en Settings → Custom Fields primero
2. En el Contact Info action, seleccionar el campo del dropdown
3. Agregar mínimo **2 ejemplos de salida** para entrenar al bot (ej: "Gema de la Merced" y "Villareal")
4. Actualizar el prompt del bot para instruirle a preguntar ese dato — sin instrucción en el prompt, el bot no lo pedirá
5. El campo solo se actualiza si está vacío — no sobrescribe valores existentes

## Formato de variable en prompts y workflows

```
{{contact.FIELD_KEY}}
```

Sensible a mayúsculas. Usar exactamente la key definida al crear el campo.

Si el campo está vacío, la variable se renderiza en blanco — GHL no soporta valores de fallback.

## Ejemplos de campos personalizados comunes

Campos frecuentes en proyectos con agente IA — usar como referencia de convención de nombres:

| Nombre display      | Key                  | Tipo (Contact Info action) | Variable                         |
| ------------------- | -------------------- | -------------------------- | -------------------------------- |
| Servicio de interés | `service_interest`   | Short Text                 | `{{contact.service_interest}}`   |
| Presupuesto         | `budget_range`       | Short Text                 | `{{contact.budget_range}}`       |
| Cómo nos conoció    | `lead_source_detail` | Short Text                 | `{{contact.lead_source_detail}}` |
| Fecha preferida     | `preferred_date`     | Date Picker                | `{{contact.preferred_date}}`     |
| Notas del prospecto | `prospect_notes`     | Long Text                  | `{{contact.prospect_notes}}`     |

Usar Short Text para campos que el bot captura via Contact Info action — Dropdown no aparece en esa acción.

Agregar solo los campos que el bot va a preguntar activamente. Campos sin instrucción en el prompt no se capturan.

## Auto-actualización

Si durante la sesión se descubre algo nuevo sobre campos personalizados en GHL:

- **Tipo de campo nuevo** → agregar a la tabla de tipos
- **Comportamiento no documentado** → agregar nota con `[Observación empírica]`
- **Campo estándar faltante en la lista** → agregar a la sección de campos estándar
- **Fuente oficial:** incluir siempre el link a `help.gohighlevel.com/support/...`
