# docs/ — Documentación del Proyecto Integrador METIS

Esta carpeta contiene la documentación de trazabilidad y auditoría del
proyecto — separada de `.claude/rules/`, que es documentación operativa
para Claude Code (cómo construir y operar el sistema). Acá vive el
registro de qué se decidió, qué se verificó, y por qué el sistema es
como es — pensado para ser legible por cualquiera que abra el repo,
no solo por una sesión de IA.

## Estructura

### `auditoria/`
Auditoría de fidelidad estadística del motor de METIS contra la tesis de
maestría de Facundo Ganancias Martínez (fuente bibliográfica única para
toda fórmula implementada). Incluye:
- `fases/` — las cuatro fases formales de auditoría (fidelidad a la
  tesis, cableado/integración, testing, regresión E2E).
- `regresion/` — comparación numérica con los resultados que publica la
  tesis para 9 estaciones (la planilla con la que se calcularon nunca se
  recibió), en tres capas complementarias que no se reemplazan entre sí:
  `regresion-unitaria/` (fidelidad de fórmula aislada por estación),
  `regresion-pipeline/` (el orquestador real reproduce los valores
  correctos end-to-end) y `regresion-e2e-coreEstadistico/`
  (consolidación de sistema completo — ranking y selección de modelo).
  Las tres se mantienen activas como herramienta de verificación
  continua, no como historial de versiones superadas.
- `pendientes/` — ambigüedades de fórmula o de dominio aún sin resolver,
  pendientes de escalar a Facundo o Carlos Catalini.
- `hallazgos/` — auditorías dirigidas a un tema puntual, posteriores al
  cierre de las cuatro fases originales y no parte de su secuencia (no son
  "fase 5"). Un archivo por tema, no por fecha — cada entrada adentro va
  fechada, mismo patrón de append que `pendientes/` y `decisiones/`. Vive
  acá y no en `pendientes/` porque no siempre son preguntas abiertas a
  Facundo: pueden ser huecos de implementación que la auditoría original no
  detectó, verificados y documentados sin necesitar su intervención.
- `comparacion-herramientas/` — las mismas series corridas en METIS, la
  planilla de la tesis, una hoja de cálculo con funciones nativas, librerías
  de referencia de R y Python, y SAMHIA, con los scripts para reproducirlo
  (08/10/2026).

### `decisiones/`
Un archivo por decisión (`decision001.md` a `decision043.md`, número
inmutable — citado en código de producción y en toda la documentación),
más `README.md` como índice. No es un ADR estándar en sentido estricto:
mezcla decisiones de arquitectura de software con hallazgos de fidelidad
estadística. Es transversal a todo el proyecto (auth, base de datos,
testing, gobernanza de ramas, etc.) — no es específico de auditoría
estadística, por eso no vive dentro de `auditoria/`.

### `autoria-y-aportes.md`
Aporte de cada integrante más allá de los commits: métricas de autoría por área, relevamiento de pendientes y
consultas a los directores, implementación de las respuestas y fuentes fuera del repositorio.

### `autoria-y-aportes-anexo.md` y `autoria-y-aportes-evidencia/`
El anexo respalda, hecho por hecho, las piezas de `autoria-y-aportes.md` con autoría repartida o declarada. La carpeta
tiene la evidencia que estaba fuera del repositorio; su `README.md` es el índice, con el SHA-256 de cada archivo.

### `historico/`
Documentos que quedaron superados por trabajo posterior. Nunca se
borran — se mueven acá con una nota en `historico/README.md` explicando
qué eran, cuándo se superaron, y qué los reemplaza. Mismo criterio de
trazabilidad que rige el resto del proyecto: preservar el camino
recorrido, no solo el estado final. Los planes de implementación ya
cerrados viven en `historico/planes/` (con su subcarpeta `frontend/`); el
resumen de todos está en [`planes-implementados.md`](planes-implementados.md).

### `planes-implementados.md`
Índice cronológico de los planes de implementación ejecutados: qué pedía
cada uno, qué se hizo de verdad, qué decisiones dejó, qué quedó abierto y
dónde vive ahora. Es lo que se lee; los planes originales están en
`historico/planes/`. Los planes todavía activos siguen en la raíz de
`docs/` y se archivan cuando cierran, con su entrada en el índice.

### `frontend/`
Documentación de la implementación real del frontend — no encaja en
`auditoria/` (no es fidelidad estadística) ni en `decisiones/` como archivo
único (son documentos vivos que se actualizan fase a fase, no una decisión
cerrada de una vez):
- `frontend-implementation-plan.md` — plan de integración del frontend,
  fuente de verdad decisión por decisión (§10).
- `frontend-integration.md` — contrato real backend↔frontend observado
  (shapes de eventos SSE, discrepancias con `api-contracts.md`).

Los planes e informes de cada pasada de trabajo sobre el frontend (Fases 1-6,
pasadas 2 a 5, SonarCloud, UI rota, feedback de UX, pre-reunión, feedback de
Facundo) se archivaron el 01/10/2026 en `historico/planes/frontend/`. Qué hizo
cada uno, en una página: [`planes-implementados.md`](planes-implementados.md).

### `pendientes-tecnicos.md`
Registro vivo de deuda técnica conocida y sin dueño — lo que no es ni una
decisión ya tomada (`decisiones/`) ni una pregunta de dominio para Facundo o
Carlos (`auditoria/pendientes/`) ni parte de un plan que se borra al
cerrarse. Cada entrada dice qué falta, qué bloquea y quién la cierra; las
que se cierran se tachan con la fecha, no se borran.

Contenido nuevo que no encaje claramente en `auditoria/`, `decisiones/`,
`historico/`, `frontend/`, `planes-implementados.md` o `pendientes-tecnicos.md` se discute antes de
crear una carpeta nueva o forzarlo en la que más se le parezca.

## Trazabilidad de requerimientos (`RF-XXX`)

Los identificadores `RF-XXX` citados en código, tests y documentación de
este repositorio refieren a **METIS — Manual de Requerimientos v2.0**
(Octavio Carpineti, Kevin Massholder), documento de especificación
formal del Proyecto Integrador, gestionado por fuera de este
repositorio de código.

Toda cita `RF-XXX` en este repo corresponde a esa versión del manual.
Si el manual se actualiza a una versión posterior, actualizar esta nota
para reflejar la versión vigente y confirmar que las citas existentes
siguen siendo válidas contra el nuevo contenido.

## Historial de esta estructura

Cada vez que se agregue o modifique un directorio o archivo directamente
bajo `docs/`, se actualiza este README con la fecha y una línea breve de
qué cambió — no se sobreescribe la descripción de arriba sin dejar
registro de cuándo se estableció o modificó.

- **17/07/2026** — Creación de este README. Estructura inicial:
  `auditoria/` (fases, regresión en tres capas, pendientes),
  `decisiones/` (decisions-log.md), `historico/` (reimplementacion-etapa2.md).
  Ancla de trazabilidad `RF-XXX` establecida.
- **18/07/2026** — `decisiones/decisions-log.md` (monolito de 29 entradas)
  separado en un archivo por decisión (`decision001.md` a `decision029.md`)
  más `decisiones/README.md` como índice. RESUELTO — GVE ML pasó a
  `DECISIÓN 029` (no tenía número). CONVENCIÓN — Usuario de prueba movida a
  `sprint.md`; PENDIENTE — Tabla IV-1 movida a `pendientes/pendientes-facundo.md`
  (ninguna de las dos era una decisión cerrada).
- **18/07/2026 (ronda posterior)** — `DECISIÓN 030` (elevar
  `CONTRACT_WRONG_ORDER` a error bloqueante, pendiente de implementar) y
  `DECISIÓN 031` (reorganización de repo post-cierre de Core Etapa 2, con
  árboles de archivos real antes/después) agregadas a `decisiones/`.
  Total actual: `decision001.md` a `decision031.md`.
- **19-20/07/2026** — Cierre de Auth Parte 2 (envío real de mail via
  `aiosmtplib`, primero contra Gmail y luego contra el relay SMTP real de
  la UCC). `DECISIÓN 032` (orden mail-antes-que-commit en `register`),
  `DECISIÓN 033` (bump de FastAPI/Starlette diferido) y `DECISIÓN 034`
  (dos bugs de configuración SMTP encontrados en el smoke test real:
  hostname vs. certificado, y `SMTP_USER` usado indebidamente como
  remitente) agregadas a `decisiones/`. Total actual: `decision001.md` a
  `decision034.md`. `historico/` sumó `oauth-descartado.md` a su propio
  README — no estaba listado ahí pese a existir en el directorio.
  Auditoría de referencias obsoletas a Google OAuth (mecanismo
  descartado por `DECISIÓN 001`): corregidas en `CLAUDE.md`, `sprint.md`,
  `decision001.md` (sección "Estado actual del código", que describía
  OAuth como vigente), `decision002.md` y `decision028.md`.
- **29/07/2026** — `informe-implementacion-frontend-fase1-6.md` agregado:
  informe consolidado de la implementación de Fases 1 a 5 del frontend
  (Auth, Config+Stream, Resultados, Historial, Mocks de Etapa 2) y la
  primera verificación E2E completa contra el backend real, con los 2
  bugs reales encontrados y corregidos en el proceso. Resume y enlaza a
  `frontend-implementation-plan.md` §10 (fuente de detalle decisión por
  decisión) — pensado como punto único de retoma para una persona o para
  otra sesión de Claude Code sin contexto previo.
- **29/07/2026 (pasada de mejora)** — `plan-mejora-frontend-pasada2.md`
  agregado (diagnóstico y plan de una segunda revisión sobre el trabajo de
  Fases 1-5). `frontend-implementation-plan.md` y `frontend-integration.md`
  existían desde el 22-28/07/2026 sin estar listados en este README,
  incumplimiento de la regla de abajo detectado y corregido en esta ronda.
  `decisiones/` pasó de `decision001.md`-`034.md` a `decision001.md`-`042.md`
  (036-042 de esta pasada — DECISIÓN 036/037/038 hallazgos de backend,
  DECISIÓN 039/040/041/042 promoción de las decisiones de frontend).
  `frontend/frontend-design/` (wireframes, identidad, prototipo, `versiones/`)
  commiteado por primera vez — no es parte de `docs/` pero se registra acá
  por ser el mismo evento de trazabilidad.
- **29/07/2026 (pasada de mejora, misma ronda)** — Nueva carpeta `docs/frontend/`
  creada: los cuatro archivos de arriba (`frontend-implementation-plan.md`,
  `frontend-integration.md`, `informe-implementacion-frontend-fase1-6.md`,
  `plan-mejora-frontend-pasada2.md`) movidos con `git mv` (historia
  preservada) desde la raíz de `docs/`. Decisión de Kevin, no ejecutada
  unilateralmente — ver la propuesta que motivó la pregunta en la entrada
  anterior. Todas las referencias cruzadas del repo (`CLAUDE.md`,
  `sprint.md`, `docs/decisiones/`, `frontend/src/`) actualizadas a la ruta
  nueva en el mismo cambio, incluyendo dos enlaces relativos
  (`../docs/decisiones/...` dentro del propio plan, `../plan-mejora...`
  dentro de `decisiones/README.md`) que la profundidad extra de carpeta
  hubiera dejado rotos si no se ajustaban.
- **29/07/2026 (cierre de la pasada)** — `informe-pasada2-resultados.md`
  agregado a `docs/frontend/`: resultado ítem por ítem de los Bloques A-E
  del plan de mejora, con la salida real de la verificación final (lint,
  123/123 tests, build, chequeo bidireccional de códigos de error, sweep
  de enlaces del repo). Backend: `ruff` verificado real; `pytest -m unit`
  no se pudo correr por dependencias faltantes en el Python local (sin
  `venv`) — brecha de entorno preexistente, sin riesgo real porque esta
  pasada no tocó ningún archivo `backend/metis/*.py`.
- **29/07/2026 (pasada 3, cierre)** — `plan-mejora-frontend-pasada3.md` e
  `informe-pasada3-resultados.md` agregados. `pytest -m unit` corrido por
  primera vez de punta a punta vía Docker (131 passed, 1 skipped) — cierra
  la brecha que la entrada anterior dejó pendiente. `decisiones/` pasó de
  `decision001.md`-`042.md` a `decision001.md`-`043.md` (DECISIÓN 043 —
  contraste WCAG del tema Instrumento, movida desde `sprint.md`). El merge
  de `fix/frontend-pasada2` a `staging` quedó diferido por falta de acceso
  a GitHub en esta máquina (`gh` no instalado, sin token) — decisión
  explícita de Kevin de seguir con el resto del plan primero. Ver
  `informe-pasada3-resultados.md` §2 para el estado real y los pasos
  pendientes antes de que este trabajo sea visible fuera de este checkout.
- **31/07/2026** — `informe-diagnostico-ui-rota.md`, `plan-arreglo-ui-rota.md`
  e `informe-resultados-arreglo-ui-rota.md` agregados a `docs/frontend/`:
  doce defectos (F1-F12) encontrados al probar en vivo el resultado de
  `fix/frontend-pasada2` (ya mergeada a `staging` vía PR #18) — dos PRs con
  CI verde y 98 tests en verde, pero el stream se abortaba a sí mismo bajo
  `StrictMode` y la navegación entre pantallas estaba rota. Los cuatro
  bloques del plan (reproducir, bloqueantes, navegación, infraestructura)
  se cerraron en la rama `fix/frontend-ui-integracion`, incluyendo el
  primer `frontend/Dockerfile` del proyecto y la primera verificación
  end-to-end del stack completo vía nginx en la historia del repo. Rama sin
  pushear todavía — ver el informe de resultados §2. `feedback-ux-pendiente-analisis.md`
  también agregado: relevamiento de feedback de UX/diseño recibido al
  probar esa rama, explícitamente para analizar después, no un plan.
- **09/08/2026 (Bloque 0 del plan de implementación de Etapa 2)** —
  `pendientes-tecnicos.md` creado: registro vivo de deuda técnica sin dueño
  (los tres directorios de test vacíos, `resolucion_temporal` sin consumir,
  `AnalysisRequest` muerto, entre otros), que hasta ahora no tenía dónde
  vivir. `docs/superpowers/` (un solo archivo, el plan ya ejecutado de la
  Fase 0 del frontend) reubicado a `historico/` — encajaba en su criterio de
  documento superado conservado por trazabilidad.
- **13/08/2026** — `auditoria/hallazgos/` creado: primer archivo,
  `restricciones-dominio-etapa2.md`, segunda pasada de auditoría (posterior
  al cierre de `fases/`) sobre restricciones de dominio matemático en
  distribuciones de Etapa 2 — ceros en la serie, x0 vs. mínimo, signo de
  parámetros. Se evaluó `bloque/Julio/`, `bloque/Agosto/` (por fecha
  calendario) y `fases/fase5-*.md` (numeración secuencial) antes de esta
  estructura — descartadas: la primera no tiene precedente en el resto del
  repo (la cronología siempre se resuelve con actualizaciones fechadas
  dentro del archivo, no con carpetas por mes) y la segunda hubiera
  implicado que esta auditoría es el siguiente paso de la metodología
  original de 4 fases, cuando en realidad es una pasada dirigida e
  independiente sobre un tema puntual. Decisión de Octavio.- **01/10/2026** — `planes-implementados.md` creado y los planes cerrados
  movidos con `git mv` a `historico/planes/` (con su subcarpeta `frontend/`,
  para que los links entre plan e informe del mismo frente sigan
  funcionando): las pasadas 2 a 5 del frontend, SonarCloud, UI rota,
  feedback de UX, Fases 1-6, roadmap post-pasada 4, Etapa 2 de punta a
  punta, relevamiento post-avance, resolución diaria, feedback de Facundo y
  los fixes pre-reunión (este último nunca se había commiteado). Se
  archivaron en vez de borrarse porque varias decisiones los citan como
  justificación. Antes de mover cada uno se verificó que todo pendiente
  abierto figurara en un documento vivo. Bloque L del
  `historico/planes/plan-fixes-post-verificacion-01-10-2026.md`.
- **08/10/2026** — `auditoria/comparacion-herramientas/` (informe, scripts y
  resultados de la comparación con otras herramientas pedida por Carlos
  Catalini) y `auditoria/hallazgos/hallazgo-ut-planilla-causa-c.md`.
  `decisiones/` llega a `decision076.md` (075, exportación PDF; 076, rótulo del
  período de retorno).
- **19/10/2026** — plan de nivel de significancia configurable y fixes de
  resultados cerrado: el plan y su estado de ejecución pasan a
  `historico/planes/` (resumen en `planes-implementados.md` §18).
  `decisiones/` llega a `decision079.md` (078, α configurable; 079, Chow con
  todos los atípicos). Lo que quedó abierto está en `pendientes-tecnicos.md`
  y `auditoria/pendientes/pendientes-facundo.md`.
- **21/12/2026** — `autoria-y-aportes-evidencia/` creada: 65 archivos de evidencia y su índice, enlazados desde
  `autoria-y-aportes.md` y `autoria-y-aportes-anexo.md` (este último, agregado en el PR #163).
