# Backend n8n — Vinoteca

> Qué hace cada workflow, quién lo llama y su estado: [workflows-n8n.md](workflows-n8n.md).

## Configuración

n8n está desplegado de forma autónoma en `n8n.rabadanhouse.space` (Portainer/Docker).

La URL base se configura vía variable de entorno:

```
VITE_N8N_BASE_URL=https://n8n.rabadanhouse.space
```

## Cliente HTTP (`src/lib/n8n.ts`)

Todas las llamadas pasan por la función interna `post<T>()`:

```typescript
async function post<T>(path: string, body: unknown): Promise<T>
```

- **Timeout:** 60 segundos (AbortController)
- **Método:** POST
- **Content-Type:** `application/json`
- **URL construida:** `${N8N_BASE}/webhook/${path}`
- **Errores:** Lanza `Error` con el status HTTP y el body de texto si `!res.ok`. Lanza `Error` con mensaje `"Timeout en n8n/${path} (30s)"` si la petición es abortada.

## Modelos de IA: OpenAI directo u Omniroute

Los workflows usan dos credenciales de n8n: **«OpenAI Carlos»** (OpenAI directo) y **«OpenAI Omnirouter»** (pasarela compatible con OpenAI en `madrid`, modelo `Combo_n8n`). Solo funcionan con Omniroute los nodos de chat (`lmChatOpenAi` con la API Responses desactivada, que llaman a `/v1/chat/completions`).

| Workflow | Modelo / credencial | Nota |
|----------|---------------------|------|
| `sommelier-chat`, `ayuda-chat`, `sommelier-enriquecimiento` | `Combo_n8n` / Omnirouter | |
| `stats-insight` | `Combo_n8n` / Omnirouter (antes `gpt-5-mini`) | Quita el Markdown (`**`) de la respuesta: la app no lo renderiza |
| `sommelier-maridaje` | `Combo_n8n` / Omnirouter (antes `gpt-4o`) | Extrae el JSON con regex del primer `{...}` y, si no se puede leer, devuelve el texto; quita el Markdown |
| `cata-tutor` | `gpt-4o-mini` / OpenAI Carlos | Con `Combo_n8n` tardaba 20–24 s: es interactivo |
| `Wine Enrich` | `gpt-4o-mini` / OpenAI Carlos | Usa el nodo OpenAI de n8n (API Responses, `/v1/responses`) y es extracción estricta con `null` |
| `Scan Analizar v2` (visión `gpt-4o`) | OpenAI Carlos | Lee la etiqueta: un combo podría enrutar a un modelo sin visión |
| `Improve Photo` (`gpt-image-2.6-sunburst`; antes `gpt-image-2` y `gpt-image-1`) | OpenAI Carlos | Edición de imágenes de OpenAI |

La latencia de `Combo_n8n` varía mucho (de 4 a 20 s en la misma consulta de stats), por eso no se usa en lo interactivo. Para volver un workflow a OpenAI directo basta cambiar la credencial y el modelo del nodo de chat.

### Publicar los cambios en n8n

Editar un workflow (también por el MCP) **solo guarda un borrador**: el webhook de producción sigue ejecutando la **versión activa** hasta que se publica. Ejecutar «manualmente» (o con el MCP) usa el borrador, así que una prueba manual puede salir bien con producción aún en la versión vieja. Tras cambiar un workflow hay que **publicarlo** y comprobar que `activeVersionId` coincide con `versionId`, y probar la URL de producción (`/webhook/...`, no `/webhook-test/...`).

## Endpoints

### 1. Sommelier — Chat libre

**Ruta:** `POST /webhook/vinoteca/sommelier/chat`  
**Función cliente:** `callSommelierChat(messages, wineCollection, userMessage)`

**Request:**
```typescript
{
  messages:       ChatMessage[]      // historial de conversación
  wineCollection: WineCollection[]   // hasta 50 vinos del usuario
  userMessage:    string             // último mensaje del usuario
}
```

**Response:**
```typescript
{ reply: string }
```

**Uso:** Preguntas generales sobre vinos, consultas sobre la bodega personal del usuario.

---

### 2. Sommelier — Maridaje

**Ruta:** `POST /webhook/vinoteca/sommelier/maridaje`  
**Función cliente:** `callMaridaje(plato, wineCollection, ocasion?)`

**Request:**
```typescript
{
  plato:          string             // plato o ingrediente principal
  wineCollection: WineCollection[]   // bodega del usuario
  ocasion?:       string             // contexto opcional (ej. "cena romántica")
}
```

**Response:**
```typescript
{ recomendacion: string; wineId?: string }
```

`wineId` está presente cuando n8n identifica un vino concreto de la colección como recomendación.

**Activación:** `detectIntent()` en `Sommelier.tsx` activa este endpoint cuando el mensaje contiene palabras clave de maridaje ("maridar", "con carne", "esta noche", etc.).

---

### 3. Sommelier — Enriquecimiento

**Ruta:** `POST /webhook/vinoteca/sommelier/enriquecimiento`  
**Función cliente:** `callEnriquecimiento(denominacion, region?, uva?)`

**Request:**
```typescript
{
  denominacion: string
  region?:      string
  uva?:         string
}
```

**Response:**
```typescript
{ info: string; fuente?: string }
```

**Activación:** `detectIntent()` activa este endpoint cuando el mensaje menciona denominaciones de origen (Rioja, Priorat, Rías Baixas, etc.).

---

### 4. Scan — Identificar (archivado)

> **Archivado el 2026-09-28.** La app dejó de llamarlo cuando la identificación pasó a `Wine Identify` (§7); el workflow `Vinoteca – Scan Identificar` está archivado en n8n y `callScanIdentificar` se eliminó de `src/lib/n8n.ts`. Se conserva la descripción como referencia histórica.

**Ruta:** `POST /webhook/vinoteca/scan/identificar`  
**Función cliente:** ~~`callScanIdentificar(frontImageDataUrl, userId)`~~ (eliminada)

**Request:**
```typescript
{
  front:   string   // imagen frontal en base64 (sin prefijo data:image/...)
  user_id: string
}
```

**Response** (discriminated union):
```typescript
// Vino encontrado:
{ found: true; match_type: 'qr' | 'wine_uid'; wine_id: string; wine: Wine }

// Vino no encontrado:
{ found: false; match_type: null; nombre: string | null; bodega: string | null; anada: number | null }
```

**Descripción:** Primera fase del escaneo. n8n extrae texto de la etiqueta, genera el `wine_uid` con el mismo algoritmo que el cliente, y busca en la tabla `wines` del usuario. Si hay coincidencia, devuelve el vino completo. Si no, devuelve los datos extraídos para continuar al análisis completo.

---

### 5. Scan — Analizar

**Ruta:** `POST /webhook/vinoteca/scan/analizar`  
**Función cliente:** `callScanAnalizar(frontImageDataUrl, backImageDataUrl?)`

**Request:**
```typescript
{
  front: string         // base64 imagen frontal (sin prefijo)
  back:  string | null  // base64 imagen trasera (sin prefijo), opcional
}
```

**Response** (`ScanResult`):
```typescript
{
  nombre:             string | null
  bodega:             string | null
  anada:              number | null
  region:             string | null
  denominacion:       string | null
  uva:                string | null
  tipo:               string | null
  alcohol:            string | null
  crianza:            string | null
  descripcion:        string | null
  url_bodega:         string | null
  temp_servicio:      string | null
  contiene:           string | null
  volumen:            string | null
  imagen_url:         string | null
  imagen_trasera_url: string | null
}
```

**Descripción:** Segunda fase del escaneo. Solo se llama si la fase de identificación devuelve `found: false`. Realiza un análisis exhaustivo de ambas etiquetas con GPT-4o Vision.

---

### 6. Stats — Insight

**Ruta:** `POST /webhook/vinoteca/stats/insight`  
**Función cliente:** `callStatsInsight(stats)`

**Request** (`StatsPayload`):
```typescript
{
  totalVinos:        number
  totalCatas:        number
  puntuacionMedia:   number
  topRegiones:       { region: string; count: number }[]
  distribucionTipos: { tipo: string; count: number }[]
  anadas:            { decada: string; count: number }[]
  mejorVino:         { nombre: string; puntuacion: number } | null
}
```

**Response:**
```typescript
{ insight: string }
```

**Descripción:** Genera un comentario narrativo sobre las estadísticas de la bodega del usuario.

---

### 7. Wine Identify

**Ruta:** `POST /webhook/vinoteca/wine/identify`
**Función cliente:** `callWineIdentify(campos, userId)`

**Descripción:** V1.4 del pipeline de identificación — normaliza nombre/bodega/añada extraídos por OCR, genera el `wine_uid` canónico, y consulta `wines` en Supabase para detectar si el vino ya está registrado (por `wine_uid`, o como fallback por nombre+bodega+añada / nombre+añada). Es el único workflow que llama directamente a la API REST de Supabase (ver "Credenciales requeridas" arriba).

---

### 8. Cata — Tutor

**Ruta:** `POST /webhook/vinoteca/cata/tutor`
**Workflow:** `vinoteca-cata-tutor` (id `z7XSxU1hF5lZwX7H`, carpeta Proyecto Vinoteca)
**Función cliente:** `callCataTutor({ seccion, respuesta, wine, notasPro })`

**Request:**
```typescript
{
  seccion:   'vista' | 'nariz' | 'boca'
  respuesta: string          // lo que ha escrito el usuario; en boca, las escalas en palabras (describeBoca)
  wine:      { nombre, bodega, anada, tipo, uva, region, denominacion, crianza }
  notasPro:  TutorNotaPro[]  // [] en la primera revisión de la cata; luego, las que devolvió n8n
}
```

**Response:**
```typescript
{
  valoracion: string; falta: string[]; version_pro: string
  terminos: { termino: string; definicion: string }[]
  comparacion_pro: string | null; siguiente: string
  notasPro: { titulo: string; url: string; texto: string }[]
}
```

**Flujo:** Normalize Input → si `notasPro` viene vacío, **Brave Search** (HTTP Request con la credencial `Brave Search account`, tipo `braveSearchApi`; `Accept: application/json` obligatorio o Brave responde 422) → extraer título/URL/extracto → agente «Tutor de Cata» (`gpt-4o-mini` + Structured Output Parser; con `Combo_n8n` tardaba 20–24 s y ahora unos 3 s)  → `Normalize Feedback` (Code: arregla claves con tilde como `definición`, que el modelo a veces devuelve) → Respond. Si Brave falla, sigue sin notas (`onError: continueRegularOutput`). El cliente reenvía `notasPro` en las demás secciones para hacer **una sola búsqueda por cata**.

---

### 9. Wine Enrich — web de la bodega (`url_bodega`)

Workflow `Vinoteca – Wine Enrich` (`rV1BrlPmkUB87jnn`), `POST /webhook/vinoteca/wine/enrich`. Se ejecuta tras cada escaneo y rellena uva, crianza, alcohol, temperatura, descripción, precio y `url_bodega`. Cómo se obtiene la URL de la bodega (revisado el 2026-10-06 tras fallos reales con Remelluri, Macán y Tesalia):

1. **`Brave Search`** busca el vino (alimenta el grounding de OpenAI); **`Brave Search Bodega`** busca solo `"<bodega> bodega sitio web oficial"` (10 resultados). Buscar con el nombre del vino devolvía sobre todo fichas de tiendas, no la web oficial. La búsqueda de la bodega va **encadenada** tras la del vino (no en paralelo) por el límite de peticiones por segundo de Brave.
2. **`Preparar Grounding`** elige el candidato: descarta agregadores, redes y tiendas conocidas; prefiere el resultado cuyo **dominio contiene el nombre de la bodega** (`remelluri.com`, `pagodecarraovejas.com`); si ninguno coincide **no hay candidato** (se probó usar el host más repetido, pero eligió un importador, `thespanishacquisition.com`: mejor dejar el campo vacío que guardar una tienda); devuelve la **raíz del sitio** (`https://host/`), no una ficha de producto. Si la bodega viene vacía, usa el nombre del vino.
3. **`Validar Respuesta`** comprueba que el sitio responda (GET con `User-Agent` de navegador, `ignoreHttpStatusErrors`). Cuentan como vivo los 2xx/3xx y también 401/403/429 (la web bloquea bots); un fallo TLS se reintenta sin validar el certificado (`remelluri.com` sirve el certificado de su hosting). También se **descartan las páginas que no son la web de la bodega**: la página por defecto del hosting (`Test Page for the Apache HTTP Server`, `Welcome to nginx`), dominios en venta o aparcados y cuentas suspendidas, aunque respondan 200/403 (caso real: `remelluri.com` sirve la página de prueba de Apache, con lo que no hay URL válida y el campo queda vacío). Solo se descarta, además, con 404/5xx o error de red. La `descripcion` solo se conserva si el candidato se verificó como web real; si no, el modelo solo vio fragmentos de tiendas y se descarta. El candidato real tiene **prioridad** sobre la URL que OpenAI recuerda de memoria, que solo se usa si el candidato falla **y su dominio también contiene el nombre de la bodega** (si no, guardaba guías como `spanishwinelover.com`). El nombre de la bodega ignora palabras genéricas (`granja`, `bodegas`, `nuestra`, `ntra`...).

Historial del fallo: el chequeo de alcance descartaba webs válidas (sin `User-Agent` muchas dan 403, y `simple: false` no existe en el helper `httpRequest`), y el candidato se elegía por «menciona la bodega», lo que daba tiendas.

## Tipo `WineCollection`

Subconjunto de `Wine` enviado al Sommelier para contextualizar las respuestas:

```typescript
interface WineCollection {
  id:           string
  nombre:       string
  bodega:       string | null
  anada:        number | null
  region:       string | null
  uva:          string | null
  denominacion: string | null
}
```

Se trunca a los primeros 50 vinos de la bodega (`wines.slice(0, 50)`).

## Credenciales requeridas (setup manual en n8n)

### Header Auth para proteger los webhooks

- **Tipo:** Header Auth account
- **ID en n8n:** `mSeQOoORfe8qLqNH`
- **Name:** `Authorization`
- **Value:** `Bearer sk-...` (clave propia)

### Variables de entorno en Portainer

```
VINOTECA_SUPABASE_URL=https://supabase-api.rabadanhouse.space
VINOTECA_SUPABASE_SERVICE_KEY=<service_role_key>
```

Ya declaradas en el `docker-compose.yml` del stack de n8n (servicio `n8n`), junto con `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` (necesario para que los Code nodes puedan leer `$env`).

**Dónde se cambian:** las dos variables viven en el stack **n8n** de Portainer en `madrid` (Stacks → n8n → Environment variables; en disco, `stack.env` dentro del volumen de Portainer). El compose las lee como `${VINOTECA_SUPABASE_URL}` y `${VINOTECA_SUPABASE_SERVICE_KEY}`. Cambiarlas y pulsar *Update the stack* recrea el contenedor `n8n` y corta unos segundos todos los workflows del servidor. La clave es la `SERVICE_ROLE_KEY` de `/srv/docker/supabase/.env` en `debian` (JWT que empieza por `eyJ`, 180 caracteres). El mismo stack tiene otras `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` que apuntan a otro proyecto de Supabase Cloud: no son de Vinoteca.

**Incidente 2026-10-17:** tras migrar a Supabase autoalojado, estas variables siguieron apuntando a `xagsblgwvfitqkzjtwyc.supabase.co` (Supabase Cloud, ya inexistente) con la clave antigua (208 caracteres). Wine Identify fallaba en cada escaneo (`getaddrinfo ENOTFOUND`, error en ~100 ms desde el 4 de octubre como mínimo), la app se quedaba sin `wine_uid` y **se saltaba Wine Enrich**: no había búsqueda de URL de la bodega, ni descripción, ni precio, aunque el propio Wine Enrich funcionaba. Cómo detectarlo: en n8n, ejecuciones de Wine Identify en `error`; y ninguna ejecución de Wine Enrich lanzada por la app tras los escaneos. Corregido con la URL `https://supabase-api.rabadanhouse.space` y la `SERVICE_ROLE_KEY` nueva; probado con un vino existente (`exists: true`) y uno nuevo (`exists: false`).

La service key permite a n8n leer y escribir en Supabase sin restricciones RLS. Actualmente el único workflow que la usa es **Wine Identify** (`vinoteca/wine/identify`, ver más abajo), en el nodo de código "Build Stub Response", que hace `GET /rest/v1/wines` para buscar coincidencias de un vino ya registrado.

**2026-08-16:** hasta esta fecha, la service_role key estaba escrita en texto plano dentro del código del nodo (visible en cualquier export/backup del workflow). Se movió a `$env.VINOTECA_SUPABASE_URL` / `$env.VINOTECA_SUPABASE_SERVICE_KEY` — el nodo ahora falla explícitamente si esas variables no están presentes, en vez de degradarse en silencio.
