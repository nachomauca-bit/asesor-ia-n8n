# Bloque 6 · Diseño de la fase de extracción

Documento técnico con la arquitectura, schemas JSON y prompts del LLM
para la Fase 3 (Extracción paralela) del flujo AsesorIA.

---

## 1. Arquitectura por rama (con detección de formato)

Cada uno de los 3 documentos (Balance, PyG, Pool) se procesa en su propia
rama. La rama interna del flujo es idéntica para los 3, solo cambia el
prompt y el schema de salida:

```
[ Drive: Download file ]
            ↓
  [ Switch (por mimeType) ]
            ├─ application/pdf
            │   └─ [ Anthropic / OpenAI - vision ]
            │           └─ envía PDF como imagen
            │           └─ tool use con schema JSON
            │
            └─ application/vnd.openxmlformats... (xlsx)
                └─ [ Spreadsheet File - parse ]
                └─ [ Code - JSON → markdown table ]
                └─ [ Anthropic / OpenAI - text ]
                        └─ envía tabla como texto
                        └─ tool use con schema JSON
            ↓
  [ Code - validar JSON contra schema ]
            ↓
  ( merge con las otras 2 ramas )
```

**Por qué este diseño**

- Una sola rama lógica por documento, sin duplicar nodos según formato.
- El LLM siempre devuelve el **mismo schema** independientemente del input.
- La validación JSON detecta cualquier extracción defectuosa antes de Fase 4.
- Si el documento es un escaneo, el LLM con visión hace OCR automáticamente.

---

## 2. Modelo del LLM recomendado

**Claude Sonnet 4.6** (`claude-sonnet-4-6`) para todas las extracciones.

Razones:
- Visión nativa (lee PDFs como imagen, OCR incluido).
- Tool use estructurado (garantiza que la salida cumpla el schema).
- Coste razonable (~0,02–0,08 € por documento de 1–2 páginas).
- Calidad excelente para documentos financieros en español.

**Alternativa más barata:** Claude Haiku 4.5 — un 70 % más barato, con
calidad ligeramente inferior. Razonable para PyG y Pool simples.
**Mantener Sonnet para Balance** porque es el más sensible.

---

## 3. Schemas de salida

Todos los importes son **números en euros** (sin separador de miles, con
punto decimal). Si un campo no existe en el documento, devolver `null`.

### 3.1 Schema · Balance

```json
{
  "type": "object",
  "required": ["ejercicio_inicio", "ejercicio_fin", "datos_inicio", "datos_fin", "metadatos"],
  "properties": {
    "ejercicio_inicio": { "type": "string", "description": "Año del primer período (ej: '2023')" },
    "ejercicio_fin":    { "type": "string", "description": "Año del segundo período (ej: '2024')" },
    "datos_inicio":     { "$ref": "#/definitions/datosBalance" },
    "datos_fin":        { "$ref": "#/definitions/datosBalance" },
    "metadatos": {
      "type": "object",
      "properties": {
        "fuente_formato":   { "enum": ["PDF", "XLSX"] },
        "calidad":          { "enum": ["alta", "media", "baja"] },
        "campos_no_encontrados": { "type": "array", "items": { "type": "string" } },
        "notas":            { "type": "string" }
      }
    }
  },
  "definitions": {
    "datosBalance": {
      "type": "object",
      "required": ["activo_total", "pasivo_total", "patrimonio_neto"],
      "properties": {
        "activo_no_corriente": {
          "type": "object",
          "properties": {
            "inmovilizado_material_neto":      { "type": ["number", "null"] },
            "inmovilizado_intangible_neto":    { "type": ["number", "null"] },
            "inversiones_grupo_lp":            { "type": ["number", "null"] },
            "otros_activos_no_corrientes":     { "type": ["number", "null"] },
            "total":                           { "type": ["number", "null"] }
          }
        },
        "activo_corriente": {
          "type": "object",
          "properties": {
            "existencias":                     { "type": ["number", "null"] },
            "clientes_y_deudores_comerciales": { "type": ["number", "null"] },
            "otros_deudores":                  { "type": ["number", "null"] },
            "inversiones_financieras_cp":      { "type": ["number", "null"] },
            "tesoreria_y_equivalentes":        { "type": ["number", "null"] },
            "total":                           { "type": ["number", "null"] }
          }
        },
        "activo_total": { "type": "number" },
        "patrimonio_neto": {
          "type": "object",
          "properties": {
            "capital_social":                  { "type": ["number", "null"] },
            "reservas":                        { "type": ["number", "null"] },
            "resultado_ejercicio":             { "type": ["number", "null"] },
            "otros_fondos_propios":            { "type": ["number", "null"] },
            "total":                           { "type": "number" }
          }
        },
        "pasivo_no_corriente": {
          "type": "object",
          "properties": {
            "deudas_lp_entidades_credito":     { "type": ["number", "null"] },
            "deudas_lp_empresas_grupo":        { "type": ["number", "null"] },
            "otras_deudas_lp":                 { "type": ["number", "null"] },
            "total":                           { "type": ["number", "null"] }
          }
        },
        "pasivo_corriente": {
          "type": "object",
          "properties": {
            "deudas_cp_entidades_credito":     { "type": ["number", "null"] },
            "proveedores_comerciales":         { "type": ["number", "null"] },
            "otras_deudas_comerciales":        { "type": ["number", "null"] },
            "deudas_administraciones_publicas":{ "type": ["number", "null"] },
            "otras_deudas_cp":                 { "type": ["number", "null"] },
            "total":                           { "type": ["number", "null"] }
          }
        },
        "pasivo_total": { "type": "number" }
      }
    }
  }
}
```

### 3.2 Schema · PyG

```json
{
  "type": "object",
  "required": ["ejercicio_inicio", "ejercicio_fin", "datos_inicio", "datos_fin", "metadatos"],
  "properties": {
    "ejercicio_inicio": { "type": "string" },
    "ejercicio_fin":    { "type": "string" },
    "datos_inicio":     { "$ref": "#/definitions/datosPyg" },
    "datos_fin":        { "$ref": "#/definitions/datosPyg" },
    "metadatos":        { "$ref": "#/definitions/metadatos" }
  },
  "definitions": {
    "datosPyg": {
      "type": "object",
      "required": ["importe_neto_cifra_negocios", "ebitda", "resultado_ejercicio"],
      "properties": {
        "importe_neto_cifra_negocios":  { "type": "number", "description": "Volumen de negocio / Ventas netas" },
        "variacion_existencias":        { "type": ["number", "null"] },
        "aprovisionamientos":           { "type": ["number", "null"], "description": "En negativo" },
        "gastos_personal":              { "type": ["number", "null"], "description": "En negativo" },
        "otros_gastos_explotacion":     { "type": ["number", "null"], "description": "En negativo" },
        "amortizacion":                 { "type": ["number", "null"], "description": "En negativo" },
        "ebitda":                       { "type": "number", "description": "Resultado de explotación antes de amortizaciones" },
        "ebit":                         { "type": ["number", "null"], "description": "EBITDA - amortización" },
        "ingresos_financieros":         { "type": ["number", "null"] },
        "gastos_financieros":           { "type": ["number", "null"], "description": "En negativo" },
        "otros_resultados_excepcionales": { "type": ["number", "null"] },
        "resultado_antes_impuestos":    { "type": ["number", "null"] },
        "impuesto_sociedades":          { "type": ["number", "null"] },
        "resultado_ejercicio":          { "type": "number" }
      }
    },
    "metadatos": {
      "type": "object",
      "properties": {
        "fuente_formato": { "enum": ["PDF", "XLSX"] },
        "calidad":        { "enum": ["alta", "media", "baja"] },
        "notas":          { "type": "string" }
      }
    }
  }
}
```

### 3.3 Schema · Pool bancario

```json
{
  "type": "object",
  "required": ["operaciones", "totales", "exposicion_por_entidad", "metadatos"],
  "properties": {
    "operaciones": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["categoria", "entidad", "producto", "limite", "saldo_dispuesto"],
        "properties": {
          "categoria":         { "enum": ["CIRCULANTE", "LARGO_PLAZO", "FIRMA_OTROS"] },
          "entidad":           { "type": "string", "description": "Nombre del banco" },
          "producto":          { "type": "string", "description": "Tipo de producto financiero" },
          "limite":            { "type": "number", "description": "Límite o importe inicial concedido" },
          "saldo_dispuesto":   { "type": "number", "description": "Importe actualmente dispuesto" },
          "vencimiento":       { "type": ["string", "null"], "description": "Fecha YYYY-MM-DD o null si N/A" },
          "cuota_mensual":     { "type": ["number", "null"], "description": "Solo aplica a préstamos L/P" }
        }
      }
    },
    "totales": {
      "type": "object",
      "properties": {
        "limite_total":              { "type": "number" },
        "saldo_total_dispuesto":     { "type": "number" },
        "cuota_mensual_total":       { "type": ["number", "null"] },
        "cuota_anual_total":         { "type": ["number", "null"], "description": "cuota_mensual_total * 12" }
      }
    },
    "exposicion_por_entidad": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "entidad":              { "type": "string" },
          "saldo_dispuesto":      { "type": "number" },
          "porcentaje_pool":      { "type": "number", "description": "Saldo / total dispuesto" },
          "limite_concedido":     { "type": "number" },
          "porcentaje_limite":    { "type": "number" }
        }
      }
    },
    "metadatos": {
      "type": "object",
      "properties": {
        "fuente_formato":     { "enum": ["PDF", "XLSX"] },
        "numero_operaciones": { "type": "integer" },
        "numero_entidades":   { "type": "integer" },
        "calidad":            { "enum": ["alta", "media", "baja"] },
        "notas":              { "type": "string" }
      }
    }
  }
}
```

---

## 4. Prompts del LLM

Estos son los prompts que enviaremos al LLM en cada rama. Llevan
recordatorios explícitos de las normas y trampas más comunes.

### 4.1 Prompt · Balance

```
Eres un analista financiero senior de banca privada en España.

Tu tarea: extraer los datos del balance de situación que se adjunta como
imagen y devolverlos en formato JSON estricto, conforme al schema que se
te proporciona vía la herramienta `extraer_balance`.

Reglas innegociables:
1. Solo extraes datos que veas literalmente en el documento. Nunca
   inventes ni completes con datos por defecto.
2. Si un campo del schema no aparece en el documento, devuélvelo como
   null (no lo omitas, no pongas 0).
3. Los importes son SIEMPRE en euros, sin separador de miles, con punto
   decimal (ej: 1234567.89, no "1.234.567,89 €").
4. Si el documento tiene dos columnas (típicamente "Año Inicio" y "Año
   Fin"), extrae las dos y rellena ambos objetos `datos_inicio` y
   `datos_fin`. Si solo hay una columna, devuelve los mismos datos en
   ambos campos y anótalo en `metadatos.notas`.
5. NO calcules totales ni ratios. Si el documento contiene ratios pre-
   calculados (FM, NOF, Liquidez, Endeudamiento, etc.), IGNÓRALOS por
   completo. Solo extrae cifras de líneas del balance.
6. Suma con cuidado las partidas que el schema agrupa. Por ejemplo, si
   el documento separa "H.P. Acreedora IVA", "H.P. Acreedora IRPF" y
   "H.P. Acreedora Sociedades", agrúpalos bajo
   `deudas_administraciones_publicas` sumándolos.
7. En `metadatos.calidad` evalúa honestamente la confianza de la
   extracción: "alta" si el documento es claro y todo cuadra, "media" si
   has tenido que sumar partidas para encajar el schema, "baja" si has
   tenido que hacer estimaciones por documento borroso o ambiguo.
8. En `metadatos.campos_no_encontrados` lista los nombres de campos del
   schema para los que no has encontrado datos en el documento.

Devuelve solo el JSON resultante mediante la herramienta. Nada más.
```

### 4.2 Prompt · PyG

```
Eres un analista financiero senior de banca privada en España.

Tu tarea: extraer los datos de la cuenta de Pérdidas y Ganancias que se
adjunta y devolverlos en JSON estricto vía la herramienta `extraer_pyg`.

Reglas innegociables:
1. Solo extraes datos que veas literalmente. No inventes.
2. Los gastos van en NEGATIVO (aprovisionamientos, gastos de personal,
   otros gastos, amortización, gastos financieros, impuesto). Los
   ingresos van en POSITIVO (cifra de negocios, ingresos financieros,
   variación existencias positiva).
3. Importes en euros, sin separador de miles, con punto decimal.
4. Si el documento tiene dos columnas, extrae ambas y rellena
   `datos_inicio` y `datos_fin`.
5. NO calcules ratios. Si el documento contiene "Cobertura de Gastos
   Financieros", "ROE" u otros ratios pre-calculados, IGNÓRALOS.
6. EBITDA: en muchos documentos españoles aparece como "Resultado de
   Explotación" o "Resultado bruto de explotación". Asegúrate de coger
   el dato ANTES de amortizaciones. Si el documento separa
   "Amortización" debajo del EBITDA, ese es el EBITDA correcto.
7. Si el documento da `EBITDA` como tal etiqueta, úsala directamente.
8. Si no encuentras un campo, devuélvelo null (no lo omitas).

Devuelve solo el JSON mediante la herramienta.
```

### 4.3 Prompt · Pool bancario

```
Eres un analista financiero senior de banca privada en España.

Tu tarea: extraer el detalle del pool bancario que se adjunta y
devolverlo en JSON estricto vía la herramienta `extraer_pool`.

Estructura esperada del documento:
- Una tabla con todas las operaciones de financiación de la empresa
  con su entidad, producto, límite, saldo dispuesto, vencimiento y
  posiblemente cuota mensual.
- Las operaciones se categorizan en: CIRCULANTE (pólizas, confirmings,
  líneas), LARGO_PLAZO (préstamos hipotecarios, ICOs amortizables) y
  FIRMA_OTROS (avales, garantías).

Reglas innegociables:
1. Cada fila operación va en el array `operaciones`. NUNCA agregues
   filas TOTAL como operación.
2. La categoría: si el documento la indica explícitamente, úsala. Si
   no, infiere por el producto:
   - PÓLIZA, CONFIRMING, MULTIPRODUCTO, COMEX, DESCUENTO → CIRCULANTE
   - PRÉSTAMO HIPOTECARIO, PRÉSTAMO ICO, PRÉSTAMO AMORTIZABLE → LARGO_PLAZO
   - AVAL, GARANTÍA → FIRMA_OTROS
3. Las fechas de vencimiento en formato YYYY-MM-DD. Si pone "N/A" o no
   hay fecha, devolver null.
4. Cuota mensual: solo en operaciones de LARGO_PLAZO. Para CIRCULANTE
   y FIRMA_OTROS, devolver null.
5. En `totales` calcula sumando las operaciones (no copies del documento
   si trae fila TOTAL — verifícalo igualmente con tus sumas). El campo
   `cuota_anual_total` lo calculas como cuota_mensual_total * 12.
6. En `exposicion_por_entidad`, agrupa por entidad sumando todos los
   saldos dispuestos y los límites concedidos. El porcentaje sobre pool
   se calcula respecto al total dispuesto / límite total.
7. Importes en euros, sin separador de miles, punto decimal.

Devuelve solo el JSON mediante la herramienta.
```

---

## 5. Validación post-extracción (Code node)

Tras la llamada al LLM, un Code node valida cada JSON antes de pasar
al merge. Checks por documento:

**Balance:**
- `datos_inicio.activo_total ≈ datos_inicio.pasivo_total + datos_inicio.patrimonio_neto.total` (tolerancia 1 €).
- Mismo check para `datos_fin`.
- Si no cuadra: marcar `calidad = "baja"` y añadir nota.

**PyG:**
- `ebitda` no nulo.
- `importe_neto_cifra_negocios` > 0.
- Si gastos no son negativos cuando deberían serlo: invertir signo y
  loggear.

**Pool:**
- `totales.saldo_total_dispuesto = SUM(operaciones[].saldo_dispuesto)`.
- `totales.limite_total = SUM(operaciones[].limite)`.
- `numero_entidades > 0`.

Si cualquier validación falla **gravemente**, parar la rama y notificar
al asesor. Si falla **levemente** (calidad media), seguir pero anotar.

---

## 6. Implementación en n8n por rama (referencia)

Cada rama (Balance, PyG, Pool) tendrá la misma topología:

| # | Nodo                          | Función                                         |
|---|-------------------------------|-------------------------------------------------|
| 1 | Google Drive · Download file  | Descarga el archivo binario desde Drive        |
| 2 | Switch (mimeType)             | Bifurca según PDF o XLSX                        |
| 3a| Anthropic Chat (vision)       | Si PDF: llamada con imagen + prompt + tool     |
| 3b| Spreadsheet File              | Si XLSX: parsea hojas a JSON                   |
| 3c| Code (JSON → markdown)        | Convierte JSON a tabla legible                  |
| 3d| Anthropic Chat (text)         | Llamada con tabla markdown + prompt + tool      |
| 4 | Merge (rama PDF + rama XLSX)  | Une ambos caminos para reusar nodo siguiente   |
| 5 | Code (validar JSON)           | Aplica las reglas de la sección 5               |
| → | (a Merge global con otras 2 ramas) |                                            |

Las 3 ramas en paralelo convergen en un Merge global, y de ahí pasamos
a Fase 4 (cálculo de ratios).

---

## 7. Pendientes para empezar a montar en n8n

- [ ] Cuenta de API en Anthropic con clave. (Coste ~10–30 € primer mes
      según volumen real de pruebas.)
- [ ] Credencial Anthropic creada en n8n.
- [ ] Decisión: ¿qué identificador exacto del modelo usamos?
      Recomendado: `claude-sonnet-4-6`.
- [ ] Confirmar nombres exactos de los nodos en n8n self-hosted v2.17.7
      (en algunas versiones falta el nodo Anthropic nativo y hay que
      usar HTTP Request).

---

## 8. Coste estimado por análisis completo

Asumiendo Claude Sonnet 4.6 (referencia 2026):

| Documento | Tokens entrada | Tokens salida | Coste aprox. |
|-----------|----------------|---------------|--------------|
| Balance   | 3.000 (imagen) | 1.200         | ~0,06 €      |
| PyG       | 2.500 (imagen) | 800           | ~0,04 €      |
| Pool      | 4.000 (tabla)  | 2.000         | ~0,07 €      |
| **Total** |                |               | **~0,17 €**  |

Coste mensual estimado para 100 análisis: **~17 €**. Marginal frente al
ahorro de tiempo del asesor.
