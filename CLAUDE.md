# CLAUDE.md - Proyecto Infoleg: Agentes IA para n8n

## Objetivo del Proyecto

Crear flujos de trabajo avanzados y eficientes en n8n mediante instrucciones por prompts. Este archivo sirve como contexto base para que Claude pueda generar, modificar y optimizar workflows directamente en una instancia de n8n.

---

## Arquitectura General

- **Interfaz**: Claude Code (prompts en lenguaje natural)
- **Orquestador**: n8n (instancia propia)
- **Conexión**: MCP de n8n (permite a Claude interactuar directamente con la instancia)
- **Capacidades**: Skills de n8n (7 habilidades instaladas en `~/.claude/skills/`)

---

## Skills de n8n (Instaladas)

Fuente: [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills)

7 habilidades complementarias instaladas en `~/.claude/skills/` que se activan automáticamente según el contexto de la solicitud:

| # | Skill | Activación | Función |
|---|-------|------------|---------|
| 1 | **n8n Expression Syntax** | "expresiones n8n", "{{}}..." | Sintaxis correcta de expresiones, patrones comunes, gotcha: webhook data bajo `$json.body` |
| 2 | **n8n MCP Tools Expert** (PRIORIDAD MÁXIMA) | "buscar nodo", "crear workflow" | Guía experta sobre uso de herramientas MCP: `get_node`, `validate_node`, `search_nodes` |
| 3 | **n8n Workflow Patterns** | "construir flujo", "patrón webhook" | 5 patrones arquitectónicos: webhook, HTTP API, database, AI, scheduled |
| 4 | **n8n Validation Expert** | errores de validación | Interpreta errores, maneja falsos positivos, auto-fix con `n8n_autofix_workflow` |
| 5 | **n8n Node Configuration** | configuración de nodos | Configuración consciente de operaciones, dependencias de propiedades |
| 6 | **n8n Code JavaScript** | "código JS en n8n" | JavaScript en nodos Code: `$helpers`, DateTime, acceso a datos |
| 7 | **n8n Code Python** | "código Python en n8n" | Python en nodos Code, consciencia de limitaciones (sin librerías externas) |

### Composición de Skills

Las skills se combinan sin conflictos. Una solicitud compleja activa múltiples skills coordinadamente:

1. **Workflow Patterns** identifica la estructura
2. **MCP Tools Expert** encuentra los nodos necesarios
3. **Node Configuration** configura cada nodo
4. **Expression Syntax** mapea datos entre nodos
5. **Code JavaScript/Python** para lógica personalizada
6. **Validation Expert** valida el resultado final

---

## MCP de n8n (Configurado)

Fuente: [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)

Servidor MCP que conecta Claude con n8n. Proporciona acceso a 1,084 nodos (537 core + 547 community), 2,709 plantillas y gestión completa de workflows.

### Configuración

Archivo: `.mcp.json` en la raíz del proyecto. Método: NPX (`npx n8n-mcp`).

Variables de entorno requeridas:
- `MCP_MODE`: `stdio` (obligatorio para evitar errores de JSON parsing)
- `N8N_API_URL`: URL de la instancia n8n
- `N8N_API_KEY`: API Key para autenticación
- `LOG_LEVEL`: `error`
- `DISABLE_CONSOLE_OUTPUT`: `true`

### Herramientas MCP Disponibles

#### Descubrimiento de Nodos
- `search_nodes` - Buscar nodos por palabra clave
- `get_node` - Info de nodo con niveles de detalle (minimal, standard, full) y modos (info, docs, search_properties, versions)

#### Validación
- `validate_node` - Validación con modos (minimal, full) y perfiles (runtime, ai-friendly, strict)
- `validate_workflow` - Validación completa de workflow

#### Gestión de Workflows
- `n8n_create_workflow` - Crear workflows nuevos
- `n8n_update_partial_workflow` - Actualizaciones incrementales (17 tipos de operación, incluye `activateWorkflow`)
- `n8n_validate_workflow` - Validar por ID
- `n8n_autofix_workflow` - Auto-corrección de problemas comunes
- `n8n_deploy_template` - Desplegar plantilla en la instancia
- `n8n_workflow_versions` - Historial de versiones y rollback
- `n8n_test_workflow` - Ejecución de prueba
- `n8n_executions` - Gestión de ejecuciones

#### Plantillas
- `search_templates` - Búsqueda por modos: keyword, by_nodes, by_task, by_metadata
- `get_template` - Detalle de plantilla

#### Guías
- `tools_documentation` - Meta-documentación de todas las herramientas
- `ai_agents_guide` - Guía para workflows de agentes IA

### Patrones de Uso Más Comunes

| Patrón | Frecuencia | Detalle |
|--------|-----------|---------|
| `search_nodes` → `get_node` | Alto | ~18s entre pasos |
| `n8n_update_partial_workflow` → `n8n_validate_workflow` | 7,841 ocurrencias | ~23s pensando, ~58s corrigiendo |
| `n8n_update_partial_workflow` | 38,287 usos | 99.0% éxito, ~56s entre ediciones |

---

## Nodos y Recursos de n8n

### Nodos Base

- **Control y lógica**: `IF`, `Switch`, `Merge`, `Split In Batches`, `Wait`, `Stop and Error`, `NoOp`
- **Transformación de datos**: `Edit Fields (Set)`, `Item Lists`, `Date & Time`, `Code`, `Move Binary Data`
- **HTTP y webhooks**: `HTTP Request`, `Webhook`, `Respond to Webhook`
- **Archivos y formatos**: `Read Binary File`, `Write Binary File`, `Spreadsheet File` (CSV/Excel), `HTML Extract`, `XML`

### Triggers

- `Manual Trigger` - Pruebas y ejecuciones ad-hoc
- `Webhook` - Eventos externos vía HTTP
- `Schedule/Cron` - Ejecuciones programadas
- `Triggers de apps` - Eventos en Slack, GitHub, Gmail, Stripe, etc.

### Integraciones

- **APIs externas**: `HTTP Request` + autenticación (Header, OAuth2, API Key)
- **Bases de datos**: Postgres, MySQL, SQLite, MongoDB, MS SQL
- **Cloud Storage**: S3, Google Drive, Dropbox
- **Mensajería**: Slack, Telegram, Discord, Twilio, Email (SMTP/IMAP)
- **DevOps/Producto**: GitHub, GitLab, Jira, Notion, Airtable

Para el listado exacto de nodos en la instancia: usar `search_nodes` vía MCP o el buscador del panel n8n.

---

## Reglas para Generación de Workflows

### Principios

1. **Eficiencia**: Minimizar nodos redundantes, reutilizar datos entre pasos.
2. **Robustez**: Incluir manejo de errores y reintentos donde sea necesario.
3. **Claridad**: Nombrar nodos de forma descriptiva, organizar el flujo visualmente.
4. **Modularidad**: Separar lógica en sub-workflows cuando la complejidad lo requiera.

### Estructura de un Workflow

1. **Trigger** - Evento que inicia el flujo.
2. **Procesamiento** - Transformación, consultas, lógica condicional.
3. **Acción** - Resultado final (envío, almacenamiento, notificación).
4. **Error Handling** - Captura y gestión de fallos.

### Convenciones

- Nombres de nodos en español descriptivo.
- Comentarios en nodos complejos explicando la lógica.
- Variables de entorno para credenciales y URLs externas.

### Seguridad

- NUNCA editar workflows de producción directamente con IA.
- Hacer copia del workflow antes de modificar.
- Probar en entorno de desarrollo.
- Exportar backups de workflows importantes.
- Validar todos los cambios antes de producción.

---

## Prompt Engineering para Workflows

### Formato de Solicitud

Al pedir un workflow, especificar:

- **Objetivo**: Qué debe lograr el flujo.
- **Trigger**: Qué evento lo dispara.
- **Entradas**: Datos de origen.
- **Salidas**: Resultado esperado.
- **Integraciones**: Servicios externos involucrados.
- **Condiciones**: Lógica condicional o reglas de negocio.

### Ejemplo de Prompt

```
Crear un workflow que:
- Se dispare cuando llega un email con asunto "Factura"
- Extraiga los archivos adjuntos PDF
- Los procese con OCR
- Almacene los datos extraídos en una base de datos
- Notifique por Slack al canal #contabilidad
```

---

## Flujo de Trabajo Recomendado (Claude → n8n)

```
1. Recibir solicitud en lenguaje natural
2. Activar skills relevantes automáticamente
3. search_nodes → encontrar nodos necesarios
4. get_node → obtener configuración detallada
5. n8n_create_workflow → crear el workflow
6. n8n_validate_workflow → validar
7. n8n_autofix_workflow → corregir si hay errores
8. n8n_test_workflow → probar ejecución
9. Activar si todo es correcto
```

---

## Referencia Rápida

| Concepto | Descripción |
|----------|-------------|
| Workflow | Flujo de trabajo completo en n8n |
| Nodo | Unidad individual de acción dentro del workflow |
| Trigger | Nodo que inicia la ejecución del workflow |
| Webhook | Endpoint HTTP que puede disparar un workflow |
| Credential | Credencial almacenada para autenticación con servicios |
| Expression | Expresión dinámica `{{ }}` para acceder a datos entre nodos |
| Sub-workflow | Workflow invocado desde otro workflow |
| MCP | Model Context Protocol - puente entre Claude y n8n |
| Skill | Habilidad de Claude para guiar la construcción de workflows |

---

## Workflow: InfoLEG (Estado Actual)

**ID en n8n**: `CBI9pBXLAvzDo0nv`
**Archivo local**: `workflow.json`
**Estado**: Activo
**Última actualización**: 2026-03-02

### Objetivo

Monitoreo mensual automático de nuevas normas de la SRT (Superintendencia de Riesgos del Trabajo) publicadas en InfoLEG. Envía un email con resúmenes y enlaces a las normas encontradas.

### Flujo (16 nodos)

```
Trigger Mensual (09:00) → Iniciar Sesión InfoLEG → Extraer Sesión y Generar Rangos
  → Iterar Rangos → Wait 2s → Buscar Normas en InfoLEG → Extraer Normas del HTML → (loop)
  → Recopilar Normas SRT → ¿Sin Resultados?
    → [SI] Procesar de a Una → Esperar 2s → Obtener Ficha → Extraer Resumen → (loop)
      → Consolidar Resúmenes en Email → HTML → Enviar Email Informe
    → [NO] (sin rama de "sin novedades" actualmente)
```

### Nodos Clave

| Nodo | Tipo | Función |
|------|------|---------|
| Trigger Mensual | scheduleTrigger | Ejecuta el día 1 de cada mes a las 09:00 |
| Iniciar Sesión InfoLEG | httpRequest | GET para obtener JSESSIONID |
| Extraer Sesión y Generar Rangos | code | Parsea cookies, calcula mes anterior |
| Buscar Normas en InfoLEG | code | POST a buscarNormas.do con sesión propia por intento |
| Recopilar Normas SRT | code | Extrae IDs de normas del HTML con regex |
| Extraer Resumen y URL Texto | code | Parsea ficha individual (resumen + URL texto completo) |
| Consolidar Resúmenes en Email | code | Genera HTML del email con todas las normas |
| Enviar Email Informe | gmail | Envía a consultoraexcon@gmail.com |

### Parámetros de Búsqueda InfoLEG

- **Dependencia**: `327` (SRT)
- **Rango**: Mes anterior completo (día 1 al último día)
- **Encoding**: ISO-8859-1 (latin1)
- **Sesión**: Cada intento de búsqueda obtiene su propia JSESSIONID

### Errores Conocidos y Soluciones

| Error | Causa | Solución |
|-------|-------|----------|
| `URLSearchParams is not defined` | No disponible en sandbox n8n Code | Usar `encodeURIComponent()` manual con función `encodeFormData()` |
| `Cannot find bean` | Sesión expirada en InfoLEG | Reintentar con nueva sesión (ya implementado) |
| Validación "Cannot return primitive values" | Falso positivo del validador estático | Ignorar - el código retorna `[{json:{...}}]` correctamente |

### Credenciales

- **Gmail OAuth2**: `D16WWfnvd2QOiWtO` (Gmail account)

---

## Notas

- Este archivo se actualiza conforme se incorporen nuevas capacidades.
- Los workflows generados deben probarse en la instancia antes de producción.
- Créditos n8n-skills y n8n-mcp: Conceived by Romuald Członkowski - [aiadvisors.pl/en](https://www.aiadvisors.pl/en)
