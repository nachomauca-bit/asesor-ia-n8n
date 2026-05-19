# AsesorIA · Pipeline de informe financiero

Flujo n8n que automatiza la generación de informes financieros previos a reuniones de asesoramiento. Dado que un cliente sube sus CCAA a una carpeta de Drive, el flujo extrae datos, calcula ratios, redacta el informe con IA, pasa por revisión humana y genera los documentos finales.

## Stack

- **n8n** self-hosted v2.17.7 (Windows)
- **Claude Sonnet 4.6** (`claude-sonnet-4-6`) vía HTTP Request directo a la API de Anthropic (no nodo nativo; compatibilidad con versiones donde el nodo Anthropic puede faltar)
- **Google Drive** OAuth2 (credencial: `Drive AsesorIA - cuenta Nachomc`)
- **Credencial Anthropic**: `Anthropic - AsesorIA - cuenta Nacho`

## Archivos clave

| Archivo | Descripción |
|---|---|
| `backup/AsesorIA - Pipeline informe financiero.json` | Workflow n8n exportado (fuente de verdad) |
| `n8n Asesoramiento Financiero/bloque6_diseno_extraccion.md` | Diseño técnico de la Fase 3: schemas JSON, prompts y lógica de validación |
| `n8n Asesoramiento Financiero/CCAA Anonimizado (1).xlsx` | Ejemplo real de CCAA de entrada |
| `n8n Asesoramiento Financiero/INFORME FINANCIERO Anonimizado (1).docx` | Ejemplo real de informe de salida esperado |

## Las 8 fases del flujo

### Fase 1 · Trigger por carpeta en Drive
- Nodo: `Google Drive Trigger` (poll cada minuto)
- Evento: `folderCreated` — se dispara cuando el asesor crea una subcarpeta nueva dentro de la carpeta raíz vigilada (ID: `1SxdZxVvax4SUxk5Ur-PIJ_JPzVUWA3vu`)
- La subcarpeta representa un cliente/expediente nuevo.

### Fase 2 · Validación de archivos
- Nodo: `Search files and folders` → lista los archivos dentro de la carpeta nueva
- Un Code node identifica Balance, PyG y Pool bancario por nombre de archivo
- Un nodo `If` comprueba `status === "ok"` antes de continuar; si falla, notifica al asesor y para el flujo

### Fase 3 · Extracción paralela (Balance / PyG / Pool)
Tres ramas independientes en paralelo, cada una con la misma topología:

```
Drive · Download → Build Anthropic Request (Code) → HTTP Request → Parse Response (Code) → Validate (Code)
```

- La llamada a Claude usa **tool_choice forzado** (`"type": "tool", "name": "extraer_*"`) para garantizar JSON estructurado
- Soporta PDF (enviado como `document` en base64) y XLSX (parseado a markdown tabla)
- Modelo: `claude-sonnet-4-6`, `max_tokens: 4096`, timeout: 60 s
- Cabecera obligatoria: `anthropic-version: 2023-06-01`

**Schemas de salida** (ver `bloque6_diseno_extraccion.md` sección 3 para el JSON Schema completo):
- **Balance**: `ejercicio_inicio/fin`, `datos_inicio/fin` (activo/pasivo/patrimonio), `metadatos.calidad`
- **PyG**: `ejercicio_inicio/fin`, `datos_inicio/fin` (cifra negocios, EBITDA, gastos con signo negativo, resultado), `metadatos`
- **Pool bancario**: array `operaciones` (categoría CIRCULANTE/LARGO_PLAZO/FIRMA_OTROS), `totales`, `exposicion_por_entidad`

**Validaciones post-extracción**:
- Balance: `activo_total ≈ pasivo_no_corriente + pasivo_corriente + patrimonio_neto` (tolerancia 1 €)
- PyG: `ebitda` no nulo, `importe_neto_cifra_negocios > 0`, signos correctos
- Pool: `totales.saldo_total_dispuesto = SUM(operaciones[].saldo_dispuesto)`
- `status` resultante: `"ok"` / `"warning"` / `"error"` — solo `"error"` detiene el flujo

Las 3 ramas convergen en un **Merge global** antes de Fase 4.

### Fase 4 · Cálculo de ratios (Code JS)
A partir de los datos extraídos se calculan ratios financieros estándar para España:
- Liquidez, Solvencia, Endeudamiento, Fondo de Maniobra, NOF
- Cobertura de gastos financieros (EBITDA / Gastos financieros)
- Rentabilidades (ROE, ROA), margen EBITDA

### Fase 5 · Agente IA para redacción ✅ IMPLEMENTADA
Nodos: `Build Anthropic Request - Analysis` → `Anthropic - Generate Analysis` → `Parse Analysis Response`
- Claude genera análisis estructurado en JSON: resumen ejecutivo, rating crediticio, mapa de riesgos, plan de acción (corto/medio/largo plazo), frases bancarias para slides

### Fase 6 · Revisión humana ✅ IMPLEMENTADA
Nodos: `Build Report HTML` → `Build Drive Upload Request` → `Drive · Upload Doc via API` → `Format Document Output` → `Build Approval Email` → `Send message and wait for response`
- Se genera el informe como Google Doc y se sube a Drive
- Se envía email HTML al asesor con resumen ejecutivo, rating, riesgos y plan de acción
- El email incluye botón para abrir el Google Doc y un formulario de aprobación (nodo Gmail con espera)
- El asesor tiene 2 opciones: **Aprobar y entregar** o **Regenerar con comentarios** (máx. 2 iteraciones)

### Fase 7 · Generación de documentos ⚠️ PARCIAL
- Google Doc generado y subido a Drive ✅
- PPT (.pptx) pendiente de implementar

### Fase 8 · Archivo y notificación ✅ IMPLEMENTADA
Nodos: `Switch · Decisión` → dos ramas:

**Rama "Aprobar"** (output 0):
- `Notify Approval` — email Gmail confirmando aprobación con enlace al Google Doc

**Rama "Regenerar"** (output 1) — máx. 1 iteración adicional (2 en total):
- `Build Regeneration Request` — Code: construye llamada Claude con feedback del asesor + análisis previo
- `Anthropic - Regenerate Analysis` — HTTP Request: misma API, timeout 120 s
- `Parse Regeneration Response` — Code: extrae análisis revisado
- `Build Report HTML v2` — Code: HTML del informe revisado
- `Build Drive Upload Request v2` — Code: multipart Drive API, nombre lleva sufijo ` (v2)`
- `Drive · Upload Doc v2` — HTTP Request: sube el Google Doc v2
- `Format Document Output v2` — Code: extrae URL y nombre del Doc
- `Build Approval Email v2` — Code: email con solo la opción "aprobar" (sin regenerar)
- `Send message and wait v2` — Gmail: espera la aprobación final
- `Notify Approval v2` — Gmail: confirmación final de cierre

El formulario de `Send message and wait for response` tiene: `aprobar` / `regenerar`.
El formulario de `Send message and wait v2` tiene solo: `aprobar` (límite de 2 iteraciones).

## Convenciones críticas de los prompts

- **Signos en PyG**: gastos SIEMPRE en negativo (aprovisionamientos, gastos personal, amortización, gastos financieros, impuesto). Ingresos en positivo.
- **EBITDA en español**: buscar "Resultado de Explotación" o "Resultado bruto de explotación" — es ANTES de amortizaciones.
- **Pool bancario**: nunca incluir filas "TOTAL" como operación en el array; calcular totales sumando las operaciones.
- **Importes**: siempre en euros sin separador de miles, con punto decimal (`1234567.89`, nunca `"1.234.567,89 €"`).
- **Campos no encontrados**: devolver `null`, no `0` ni omitir.

## Costes estimados (Claude Sonnet 4.6)

| Documento | Coste aprox. por análisis |
|---|---|
| Balance | ~0,06 € |
| PyG | ~0,04 € |
| Pool | ~0,07 € |
| **Total por cliente** | **~0,17 €** |

100 análisis/mes ≈ 17 € en API.

## Cómo importar/actualizar el flujo

1. En n8n: Settings → Import workflow → seleccionar `backup/AsesorIA - Pipeline informe financiero.json`
2. Revisar que las credenciales `Drive AsesorIA` y `Anthropic - AsesorIA` están asignadas
3. Activar el flujo (el trigger es poll, no webhook)
4. Para exportar tras cambios: en n8n, menú "..." → Export → sobrescribir el JSON en `backup/`

## Pendientes / decisiones abiertas

- [ ] Generación de PPT (.pptx) para la reunión (Fase 7 aún incompleta)
- [ ] Rama "Aprobar": mover Doc a carpeta de archivo definitiva en Drive (actualmente solo notifica)
