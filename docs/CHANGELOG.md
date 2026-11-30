# CHANGELOG

Todos los cambios funcionales importantes de Vinoteca se documentan aquí.
No es un volcado de commits — solo cambios relevantes para el producto.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es/).
El versionado sigue [Semantic Versioning](https://semver.org/). El proyecto permanece en rama `0.x` hasta alcanzar estabilidad de producción.

---

## [Unreleased]

### Added

- **Girar la foto de un vino ya guardado (2026-11-22, en producción).** Un usuario de la app tenía fotos guardadas del revés (180º) por no haber pulsado «Girar» en la cámara antes de subirlas, y la ficha no permitía corregirlas. Nueva opción **Girar foto 180º** en el menú ⋮ de la ficha, para cualquier usuario con foto: gira la imagen en el navegador, la sube con la sesión del propio usuario (sin clave de servicio) y borra la antigua. Gira también la foto original que usa «Foto de estudio». Ver [supabase.md](supabase.md#girar-una-foto-ya-guardada).

- **Política de DELETE en Storage (2026-11-22, en producción).** `storage.objects` solo tenía políticas de INSERT, SELECT y UPDATE, así que borrar una foto con la sesión del usuario fallaba en silencio y dejaba archivos huérfanos. Nueva política `Users can delete wine labels` (cada usuario borra solo su carpeta), migración `20261122120000_storage_delete_wine_labels.sql`. Ver [supabase.md](supabase.md#políticas-de-acceso-storageobjects).

- **Correos de Auth con diseño propio (2026-09-29, en producción).** La recuperación de contraseña fallaba con «Error sending recovery email» porque Gmail exigía una contraseña de aplicación en `SMTP_PASS`; corregido. Los correos de recuperación, confirmación de registro y cambio de email pasan del texto plano en inglés de GoTrue a plantillas HTML en español con el diseño de la app (`public/email/`), cargadas con `GOTRUE_MAILER_TEMPLATES_*` y `GOTRUE_MAILER_SUBJECTS_*` en el `docker-compose.yml` de Supabase. Ver [supabase.md](supabase.md#correos-de-auth-smtp-y-plantillas).

- **V3.1 — Tutor de cata y glosario (2026-09-28, en producción).** En la ficha guiada, Vista, Nariz y Boca tienen un botón «🎓 Revisar»: el workflow n8n `vinoteca-cata-tutor` valora lo que has escrito, dice qué te falta observar, lo reescribe como un sumiller (con tus descriptores; «Usar esta versión» lo aplica), explica 2–4 términos técnicos y lo compara con notas de cata profesionales buscadas con **Brave Search** (una búsqueda por cata). Los términos se guardan en un **glosario personal** (`glossary_terms`, página `/glosario`, acceso 📖 desde el cuaderno). Migración `20260928120000_glosario_cata.sql`; ver [fase-13-tutor-cata.md](roadmap/fase-13-tutor-cata.md). El agente usa `gpt-4o-mini` (unos 3 s por revisión; con `Combo_n8n` tardaba 20–24 s).

- **V3 — Cuaderno de catas estilo Moleskine (2026-09-28, en producción).** La pestaña Catas pasa a ser "Cuaderno": un único diario de todo lo que bebes, incluidos **vinos de fuera** (restaurante, casa de amigos) que no están en tu bodega. Se identifican con el escáner de siempre (`/scan?destino=cuaderno`) pero se guardan con `wines.en_bodega = false` y no cuentan en la bodega ni en el inventario de estadísticas/Sommelier; "Lo he comprado" los pasa a la bodega. Nueva **ficha de cata guiada** (Vista, Nariz, Boca con escalas 1–5 de dulzor/acidez/tanino/cuerpo + final, con quién, dónde, ocasión) con el chat IA como ayuda opcional que la prerrellena; el consumo rápido se mantiene. **Índice por tipo** (pestañas) y búsqueda/filtros por región y uva en el cuaderno. Borrar un vino con catas ofrece por defecto quitarlo de la bodega conservándolas. La cola offline ahora se detiene en la primera operación fallida para respetar el orden vino → cata. Migración `20260927120000_cuaderno_catas.sql`; ver [fase-12-cuaderno-catas.md](roadmap/fase-12-cuaderno-catas.md) y [ADR 0008](adr/0008-cuaderno-unico-flag-en-bodega.md).

- **Despliegue en Dokploy (2026-09-27).** `Dockerfile` multi-stage (Node 24 build → nginx 1.27) + `docker/nginx.conf` (fallback SPA, caché inmutable en `/assets/`, `no-cache` en `sw.js`/manifest/`index.html` para que el `autoUpdate` de la PWA detecte versiones nuevas) + `.dockerignore`. Las `VITE_*` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_N8N_BASE_URL`) se pasan como **build args** porque Vite las incrusta al compilar; el build falla si falta `VITE_SUPABASE_URL`. Contenedor escucha en el puerto 80.

- Prototipo navegable de la Fase 7 (Gestión de bodega): grid 2 columnas, vista lista con agrupación, búsqueda con sugerencias, panel de filtros completo, indicadores de stock, estados vacíos y skeletons
- Icono de salir de la app en el header (`Layout.tsx`), con modal de confirmación antes de cerrar sesión

### Changed

- **Improve Photo pasa a `gpt-image-2.6-sunburst`.** `gpt-image-2` se retira el 2027-02-10 según trackers de terceros (sin fuente oficial confirmada). Se elige `sunburst` por la prueba del 2026-11-23 con la misma foto: conserva el texto de la etiqueta; `flare` lo alteraba. El cambio es solo del nodo «OpenAI Improve Photo» del workflow `2vA9Ze6ARZ6EwlP6` en n8n; la app no cambia. Ver [workflows-n8n.md](workflows-n8n.md#5-wine-improve-photo--2va9ze6arz6ewlp6) y el punto 9 de [roadmap.md](roadmap.md).

- **Eliminadas las referencias a Supabase Cloud (2026-09-26).** El proyecto cloud antiguo (`xagsblgwvfitqkzjtwyc`) ya no existe; todo apunta al self-hosted `supabase-api.rabadanhouse.space`. `.env` local migrado (URL + publishable key del self-hosted, la misma que usa producción). `vite.config.ts`: los patrones de caché Workbox (`supabase-api`, `supabase-storage`) estaban fijados a `*.supabase.co` y en producción no coincidían con nada desde la migración — el service worker no cacheaba ni API ni imágenes; ahora se derivan de `VITE_SUPABASE_URL`. Docs vigentes (`supabase.md`, `storage.md`, `architecture.md`, `backend-n8n.md`) actualizados; los handoffs históricos se dejan tal cual. Verificado que ninguna columna de texto de `public`/`auth` contiene ya `supabase.co`.

- **Workflow n8n `Vinoteca – Scan Analizar` sustituido por `Vinoteca – Scan Analizar v2`**: descompuesto en un orquestador + un sub-workflow (`Vinoteca – Scan · Foto de Estudio`), siguiendo el patrón nativo de n8n Execute Workflow / Execute Workflow Trigger. La rama de "foto de estudio" (que llama a dos microservicios locales) queda aislada en su propio sub-workflow con manejo de errores explícito (`onError: continueErrorOutput`): un fallo en esa rama (p. ej. el microservicio local de eliminación de fondo) ya no tumba toda la ejecución del escaneo — degrada de forma controlada usando la foto subida en crudo en vez de la foto de estudio procesada. Esto fue un bug real encontrado y corregido durante las pruebas de hoy: un 500 real del microservicio en `192.168.1.10:8090` tumbaba antes toda la ejecución del escaneo. De paso se eliminaron tres nodos vestigiales/con bugs: un nodo Set de código muerto (`Debug Datos Vino`), un nodo IF ya sin sentido (`Tiene Nombre`) y un nodo de respuesta roto (`Responder Sin nombre`) que devolvía un string suelto en vez del objeto `ScanResult` completo — un bug latente que desaparece al no existir ya ese camino especial (un `nombre` ausente ahora simplemente fluye como `null`, igual que cualquier otro campo faltante, verificado con un caso de prueba real). El contrato `ScanResult` de cara al cliente (`src/lib/n8n.ts`) no cambia — es un refactor interno de n8n, sin cambios en el frontend. El workflow original se conserva (no se borra), renombrado a `Vinoteca – Scan Analizar Previo` y archivado, siguiendo el mismo patrón usado hoy para otras retiradas de workflows en este proyecto. Ver el diseño en [`docs/superpowers/specs/2026-08-28-scan-analizar-orquestador-design.md`](superpowers/specs/2026-08-28-scan-analizar-orquestador-design.md), el plan de implementación en [`docs/superpowers/plans/2026-08-28-scan-analizar-orquestador.md`](superpowers/plans/2026-08-28-scan-analizar-orquestador.md) y el backup previo al cambio en [`docs/n8n-backups/`](n8n-backups/README.md). **Corrección (2026-08-28, más tarde — ver el hallazgo completo dos entradas más abajo): el 500 de `rembg-service` que motivó este manejo de errores no parece ser un bug real del servicio.** El manejo de errores explícito se mantiene igualmente como buena práctica (un fallo de cualquier tipo en esa rama no debe tumbar el escaneo), pero investigado con los logs del contenedor no hay evidencia de una incidencia de producción activa — ver detalle abajo.

- **Investigada la posible duplicación entre la rama de "foto de estudio" y `Vinoteca – Wine Improve Photo`** (2026-08-28, tras el corte de arriba): confirmada. Son dos pipelines independientes para el mismo propósito (fondo de estudio homogéneo para la foto de la botella), con estilos visuales distintos y sin relación entre sí. La rama de "foto de estudio" (sub-workflow `Vinoteca – Scan · Foto de Estudio`) llama a dos microservicios Docker propios — `rembg-service` (`192.168.1.10:8090/remove-background`) y `vinoteca-image-service` (`192.168.1.10:8088/compose`), ambos confirmados funcionando correctamente (ver corrección abajo) — y solo se dispara automáticamente al escanear un vino **nuevo** (`Scan.tsx` → `callScanAnalizar`). El workflow separado `Vinoteca – Wine Improve Photo` (`2vA9Ze6ARZ6EwlP6`) usa OpenAI `gpt-image-1` con un prompt fijo, y solo se dispara al cambiar la foto de un vino **existente** o desde el botón manual "Mejorar foto" (`WineDetail.tsx` → `callImprovePhoto`) — nunca se llama desde el alta de un vino nuevo. Un comentario en `src/pages/WineDetail.tsx:261-264` afirma que una foto nueva "pasa por el mismo procesado de estudio con IA" que el flujo de `WineDetail.tsx`; eso es incorrecto tal y como está implementado hoy, lo que sugiere que `Wine Improve Photo` se construyó (2026-08-03) para sustituir a los microservicios locales pero esa migración nunca se completó en `Scan.tsx`. **Decisión:** por ahora se mantienen `rembg-service`/`vinoteca-image-service` como el mecanismo activo para altas nuevas — no están huérfanos, siguen en uso real. No se aplica ningún cambio de código ni consolidación en esta sesión; queda documentado como hallazgo pendiente de decidir más adelante.

- **Principio de arquitectura señalado (2026-08-28): ningún servicio n8n debería tener direcciones IP locales hardcodeadas.** `rembg-service` y `vinoteca-image-service` se llaman hoy por IP fija (`192.168.1.10:8090` y `:8088` respectivamente — la Raspberry Pi 5 donde viven los backends de Carlos), repetida en 3 nodos `httpRequest` distintos del sub-workflow `Vinoteca – Scan · Foto de Estudio`. Ya se había detectado como hallazgo de arquitectura durante el diseño de la descomposición de hoy (ver `docs/superpowers/specs/2026-08-28-scan-analizar-orquestador-design.md`) pero quedó fuera de alcance de ese plan. Carlos aportó la dirección Tailscale estable de la Pi5 (`100.115.151.21`) como alternativa a la IP de LAN — queda documentado como pendiente, no se ha aplicado ningún cambio todavía.

- **Corrección: el "500 de `rembg-service`" no era un bug del servicio — coincide con pruebas propias de esta sesión, no con tráfico real.** Investigado pidiendo a Carlos los logs del contenedor Docker (`docker logs rembg-service --tail 200 -t`; el contenedor se llama `rembg-service`, no `rmbg-service` como se escribió arriba por error). Cronología completa: **11–27 de agosto, varias semanas de uso real de la app — `200 OK` sin una sola excepción.** El 28 de agosto aparecen tres 500, y los tres coinciden con pruebas de esta sesión, no con usuarios reales: 08:12 (`OSError: broken data stream`, al leer el EXIF) coincide con la primera prueba manual de hoy, antes de recortar la imagen de prueba; 09:54–09:55 (`PIL.UnidentifiedImageError`, dos veces) coincide con las verificaciones de "sin nombre"/"no es vino" de la Task 5, que usan datos fijados (`test_workflow`/pin data) — la rama de foto de estudio corre en paralelo sin depender de lo fijado, así que si esas pruebas concretas no mandaron una imagen real completa, esto lo explica. Entre medias y después, **dos ejecuciones reales limpias (09:42 y una prueba de verificación posterior, ambas con una foto JPEG válida) devolvieron `200 OK`**, incluyendo la composición completa (`rembg-service` + `vinoteca-image-service`), confirmando que ambos microservicios funcionan correctamente de punta a punta. Conclusión: no hay evidencia de un bug de producción en `rembg-service` — las entradas anteriores de este CHANGELOG que lo daban por hecho estaban equivocadas. El manejo de errores explícito añadido en el refactor de arriba se mantiene igualmente como buena práctica defensiva, no porque haya un fallo activo que mitigar.

### Fixed

- **Imágenes desaparecidas tras la migración a Supabase self-hosted (2026-09-26).** 23 vinos dados de alta antes del 11/08 (y los 2 avatares) seguían guardando en BD URLs del proyecto Supabase cloud antiguo (`xagsblgwvfitqkzjtwyc.supabase.co`), que ya no existe (el dominio no resuelve), así que se mostraban rotas. Las URLs firmadas no podían simplemente cambiar de host porque la firma es del proyecto antiguo. **Datos:** se re-firmaron contra `supabase-api.rabadanhouse.space` (10 años, igual que `uploadWineImage`) y se actualizaron las filas, con backup previo. Se descubrió además que en la migración solo se copiaron los binarios de `frontal.jpg`: los `studio-*.png`, `original.jpg` y los avatares existen en `storage.objects` como metadatos pero su archivo da 500. Para los 9 vinos cuya foto de estudio apuntaba a un `studio-*.png` perdido se usa `frontal.jpg` (verificado: contiene la foto de estudio); las 10 `imagen_original_url` perdidas quedan a `null` (`WineDetail` la regenera desde la frontal al pulsar "Mejorar foto") y los 2 avatares quedan a `null` (hay que volver a subirlos). **Prevención:** nuevo hook `useStorageUrl` + `resolveStorageUrl` en `src/lib/storage.ts`: al renderizar, cualquier URL de Storage de un host distinto a `VITE_SUPABASE_URL` se reescribe (públicas) o se re-firma (firmadas) contra el Supabase actual. Una futura migración de host ya no rompe las imágenes aunque la BD conserve URLs antiguas — siempre que los binarios se migren completos. Pendiente: limpiar las filas huérfanas de `storage.objects` sin binario.

- **App caída en producción tras migrar Supabase a self-hosted (2026-08-19)**: `VITE_SUPABASE_URL` en Vercel quedó vacío, y un cambio de red (rebind de Kong a Tailscale) tumbó silenciosamente el dominio público de la API (`supabase-api.rabadanhouse.space`, 502). De paso se encontró y corrigió un bug preexistente en `kong.yml`: los consumers no tenían grupo ACL asignado, así que ninguna API key habría funcionado contra el self-hosted aunque el resto estuviera bien configurado. Ver [`docs/supabase.md`](supabase.md) para el detalle de la infraestructura resultante.

### Removed

- **Rama de lectura de QR en el workflow n8n `Vinoteca – Scan Analizar`** (13 nodos: `20 Preparar Trasera` → `21 Tiene Trasera` → `Convierte Trasera` → `22 Leer QR` → `23 Tiene QR` → `24 Abrir URL QR` → `Preparar Datos QR` → `25 Analizar Datos QR` → `Parsear Datos QR` / `QR Vacio` → `Merge QR` → `Merge Datos`). El escáner de QR ya se había eliminado del cliente en V1.3 (`@zxing/browser` desinstalado — los QR de etiquetas de vino apuntan mayoritariamente al portal AECOC, no a datos útiles) pero la rama equivalente en el backend n8n nunca se limpió: seguía llamando a un microservicio local de decodificación de QR y a un segundo prompt de OpenAI en cada escaneo con foto trasera, sin que el frontend leyera nada de su resultado (`ScanResult` en `src/lib/n8n.ts` nunca declaró `has_qr`/`qr_fuente`/`certificaciones`/`maridaje`, y `Wine.qr_fuente` nunca se rellenaba desde `Scan.tsx`). La foto trasera en sí no se toca — sigue enviándose a GPT Vision como segunda imagen para OCR. `30 Fusionar Datos del Vino` se simplificó para leer solo de `12 Parsear Vision` (antes hacía fallback a los datos del QR, siempre vacíos en la práctica). Workflow reducido de 31 a 18 nodos. Verificado con una ejecución real (GPT-4o Vision incluido) contra una etiqueta real antes de publicar — sin errores, sin datos inventados. Publicado y activo en producción. Backup del JSON previo en [`docs/n8n-backups/`](n8n-backups/README.md).

---

## [0.6.0] — 2026-07-06

### Added

- **Ficha del vino rediseñada** (`WineDetail`): hero 238px con imagen de etiqueta, gradiente y datos de identidad
- **Acciones rápidas** en la ficha: Catar · Consumir · Editar
- **Bloque de características** técnicas (uva, crianza, alcohol, temperatura de servicio) — se oculta si está vacío
- **Bloque de información** (descripción + URL de bodega) — se oculta si está vacío
- **Últimas catas**: muestra las 3 más recientes con estrellas y estado vacío
- **Mi colección colapsable**: botellas, precio, ubicación, fecha de compra, favorito — cerrado por defecto
- **Menú ⋯**: acceso a web oficial de la bodega y opción de eliminar vino

### Changed

- Jerarquía visual de la ficha completamente rediseñada: primero la identidad del vino, después las acciones, después los datos técnicos
- El bloque de colección personal pasa a un panel colapsable (antes era una sección siempre visible)

### Fixed

- Navegación correcta a la ficha del vino recién creado tras guardar en el formulario

---

## [0.5.0] — 2026-07-05

### Added

- **Schema de colección personal**: 6 nuevas columnas en la tabla `wines` de Supabase (`precio`, `num_botellas`, `ubicacion`, `fecha_compra`, `favorito`, `consumido`)
- **WineForm rediseñado**: secciones agrupadas (Identidad · Características · Descripción · Colección personal)
- **Indicadores de confianza** en WineForm: cada campo muestra su origen (OCR / enriquecimiento / manual) y nivel de confianza (alto / medio / bajo)
- **Stepper de confianza global**: resumen visual de la calidad de los datos del vino

### Changed

- Estado de WineForm unificado en `data: Partial<Wine>` — eliminados estados locales aislados por campo
- La función `normalize()` establece defaults para los nuevos campos de colección cuando `initialData` no los tiene

---

## [0.4.0] — 2026-07-04

### Added

- **Pipeline V1.4 — Enriquecimiento**: endpoint `POST /webhook/vinoteca/wine/enrich` en n8n
- **FieldTrace**: trazabilidad por campo con fuente, URL, prioridad, fecha y nivel de confianza
- **SourceType**: jerarquía de fuentes (`official_winery` > `technical_sheet` > `do_oficial` > `distributor` > `vivino` > `other`)
- **Corrección de orientación 180°**: botón "Girar" en preview de cámara para portrait invertido en iOS (Safari no reporta 180° vía API)

### Changed

- Identidad y enriquecimiento son ahora bloques separados: el enriquecimiento nunca sobreescribe los campos de identidad del vino

### Removed

- **Escáner QR eliminado**: `@zxing/browser` desinstalado. Los QR en etiquetas de vino apuntan mayoritariamente al portal AECOC, no a datos útiles. El OCR de etiqueta cubre el caso de uso completamente.

---

## [0.3.0] — 2026-06-25

### Added

- **Pipeline V1.4 — Identificación**: endpoint `POST /webhook/vinoteca/wine/identify` en n8n
- **wine_uid**: identificador determinístico SHA-256 de `nombre|bodega|añada` normalizados — algoritmo idéntico en frontend (`src/lib/uuid.ts`) y en n8n
- Si el vino ya existe en la bodega del usuario, el pipeline navega directamente a su ficha sin llamar a GPT
- **IdentifyResponse**: tipo TypeScript con `wine_uid`, `wine_id`, `identified_as`, `confidence`, `exists`, `normalizado`

### Fixed

- Fix en el workflow n8n "Scan Analizar": dos nodos `Merge` con `combineByPosition` quedaban bloqueados cuando no había imagen trasera — corregidas las conexiones de los NoOp a los puertos correctos

---

## [0.2.0] — 2026-06-18

### Added

- **Pipeline OCR completo**: captura frontal + trasera opcionales → n8n → GPT-4o Vision → campos extraídos
- **Backend Sommelier** con tres endpoints n8n:
  - `sommelier/chat`: chat libre con contexto de la bodega del usuario
  - `sommelier/maridaje`: recomendación de maridaje con vino concreto de la colección
  - `sommelier/enriquecimiento`: información sobre denominaciones de origen
- **Enrutamiento de intención** (`detectIntent`) en `Sommelier.tsx`: activa el endpoint correcto según palabras clave
- **Historial de consumo** (`es_consumo_rapido`): nuevo tipo de entrada en `tastings` para registrar consumos rápidos sin cata completa
- **ConsumoQuickForm**: modal bottom sheet con fecha, ocasión, lugar y botella terminada
- **TastingMiniCard**: badge visual CATA / CONSUMO

### Changed

- `callScanAnalizar` envía `back: null` (no `undefined`) cuando no hay imagen trasera — compatibilidad con n8n

---

## [0.1.0] — 2026-06-10

### Added

- **Autenticación** con Supabase (email + contraseña)
- **Captura de foto** desde cámara del móvil con `CameraView` y `useCamera`
- **CRUD completo de vinos** en Supabase con imágenes en bucket `wine-labels`
- **IndexedDB offline** (`src/lib/idb.ts`) con cola de sync (`src/hooks/useSync.ts`)
- **Lista de bodega** (`Bodega.tsx`) con búsqueda por texto, filtros por tipo y scroll infinito (páginas de 20)
- **Catas**: formulario completo, puntuación con estrellas, notas libres, historial de chat con Sommelier
- **PWA instalable**: Service Worker con Workbox `NetworkFirst` para llamadas a Supabase, manifest con icono
- **Tema centralizado** (`src/constants/theme.ts`): colores, espaciado 4px, tipografías, border-radius
- **Routing** con React Router v7: `AuthLayout` (login/registro) y `TabsLayout` (bodega/añadir/catas/sommelier)
