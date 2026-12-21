# Estado del Sprint Actual

> **Movido el 02/10/2026** desde `.claude/rules/sprint.md`: todo lo que está bajo `.claude/rules/`
> se carga solo en cada sesión de Claude Code, y este registro (~100 KB) inflaba el contexto de todas.
> Los links relativos se ajustaron a la ubicación nueva; las menciones a `sprint.md` en documentos
> históricos y decisiones quedan como estaban.

## Sprint 1 — Etapa 1 completa

### Estrategia de ramas
Una rama por funcionalidad. Flujo de tres niveles: feature/xxx → staging → main.
Nunca merge directo de feature a main.

**Pendiente — documentar formalmente (20/07/2026):** protección de
ramas main/staging vía GitHub Ruleset ya configurada y activa
(bloquea push directo, exige PR). Falta: decisión completa con
alternativas evaluadas (Rulesets vs. Classic, reglas activadas/
descartadas con motivo) en `docs/decisiones/decision035.md` — no
escrita todavía. También pendiente: chequeo custom en `ci.yml` para
restringir que `main` sólo reciba PRs desde `staging` (ver discusión,
diferido por bajo riesgo con equipo de dos personas).

**Corrección 30/07/2026 (limpieza SonarCloud, D3):** esta sección decía "exige
PR + CI", dando a entender que ningún check puede estar en rojo al mergear.
Verificado contra el PR #17 real (`gh pr view 17 --json
mergeStateStatus,reviewDecision,statusCheckRollup`): con el check de
SonarCloud en `FAILURE`, `mergeStateStatus` es `UNSTABLE` (checks no
requeridos fallando) y no `BLOCKED` (que es lo que devuelve GitHub cuando un
check requerido falla) — el botón de merge sigue habilitado.
`reviewDecision` está vacío pese a haber una revisión pendiente solicitada:
tampoco la revisión es requerida. La parte verificable de la afirmación
original —que el Ruleset bloquea push directo y exige pasar por PR— se
sostiene; la parte de "exige CI" no se sostiene al menos para el check de
SonarCloud, y no se pudo confirmar el estado de los tres checks de `ci.yml`
como *required* porque este repo devuelve 404/lista vacía en los endpoints
de Ruleset/branch-protection de la API para un token sin permiso `admin`
(solo `push`/`maintain`) — pendiente de verificar con acceso admin real.
Ver [DECISIÓN 044](decisiones/decision044.md), sección "La
pregunta de gobernanza abierta".

### Orden de implementación
1. feature/db-models     — modelos SQLAlchemy + sesión  ✓ mergeado a staging
2. feature/schemas       — modelos Pydantic de request/response  ✓ mergeado a staging
3. feature/auth          — OAuth Google + JWT en HttpOnly Cookie  ✓ completado
   (mecanismo original planeado — descartado y reemplazado por usuario/contraseña,
   ver DECISIÓN 001 y docs/historico/oauth-descartado.md)
4. feature/core-etapa1   — motor estadístico Etapa 1 completo  ✓ completado
5. feature/api-etapa1    — endpoints de Etapa 1 + auth  ✓ completado
6. feature/services-sse  — orquestación stream SSE hasta resultado Etapa 1  ✓ completado

### Fuera de alcance en este sprint
- Etapa 2 (distribuciones, ranking EEA, eventos de diseño)
- ~~Frontend React + TypeScript~~ — alcance original de Sprint 1 (backend-only,
  Etapa 1). Contradicho desde el 28/07/2026: ver
  "feature/frontend-fases1-5 — COMPLETA" más abajo. Se deja tachado, no
  eliminado, por trazabilidad del alcance histórico real de este sprint.
- Exportación PDF
- Endpoint /export/
- Endpoint /analysis/design-events
- Endpoint /api/v1/validate/ (CU-03) — sprint posterior

### Completado
- Scaffolding inicial (feature/project-scaffolding — en GitHub, inactiva)
- feature/db-models — mergeado a staging
- feature/schemas — mergeado a staging
- feature/auth — mergeado a staging
- feature/core-etapa1 — mergeado a staging
- feature/api-etapa1 — mergeado a staging
- feature/services-sse — mergeado a staging
- feature/github-actions — CI pipeline con ruff + pytest  ✓ completado
- feature/frontend-fases1-5 — Fases 1-5 del frontend (Auth, Config+Stream,
  Resultados, Historial, Mocks Etapa 2)  ✓ completado — ver sección propia
  más abajo

### Archivos creados en feature/github-actions
- `.github/workflows/ci.yml` — jobs lint (ruff check + format --check) y test (pytest unit+integration, exit code 5 tolerado)

### feature/tests-unitarios — EN CURSO

#### Bugs corregidos como parte de esta rama
- independence.py — eliminado WarningItem con código
  TEST_WARNING_INDEPENDENCE (no existía en el catálogo)
- trend.py — corregido `resultado.h is False` por
  `not bool(resultado.h)` — Mann-Kendall reportaba tendencia
  en el 100% de las series por comparación de identidad
  con numpy.bool_
- pytest.ini — agregado pythonpath = . para resolución
  de imports en desarrollo local

#### Archivos completados
- tests/unit/core/conftest.py — fixtures: serie_facundo
  (40 valores reales 1980-2019, Anderson rechaza, pendiente
  validación con Excel de Facundo) y serie_corta_15
- tests/unit/core/test_contract.py — 14/14 tests pasando.
  Cubre 2 bloqueantes y 7 warnings del catálogo.
- tests/unit/core/test_independence.py — 8/8 tests pasando.
  Cubre jerarquía Anderson manda, propagación de TEST_WARNING_SMALL_SAMPLE,
  y caso borde de Wald con todos los valores iguales.
  Fix documentado: test protege contra reintroducción de
  TEST_WARNING_INDEPENDENCE (código inexistente en el catálogo).
- tests/unit/core/test_homogeneity.py — 6/6 tests pasando.
  Cubre jerarquía Cramer manda, los tres niveles de homogeneidad,
  presencia de n1 y n2 en Cramer, y partición custom con cálculo
  inline de valores esperados.
- pytest.ini — agregado filterwarnings para suprimir
  PytestCollectionWarning de TestResult (dataclass de producción
  con nombre que pytest intenta colectar como clase de test).
  Decisión documentada: suprimir es correcto, no tocar el dataclass.

#### Decisión de implementación — serie_facundo no produce nivel_confianza="validado"
El smoke test confirmó que serie_facundo tiene Anderson rechazando
(dependiente). No sirve como fixture base para tests que requieren
nivel_confianza="validado". Para test_pipeline.py caso 4, se construye
una serie inline con nota explicativa. Esta decisión aplica al resto
de los archivos pendientes.

- tests/unit/core/test_trend.py — 8/8 tests pasando.
  Cubre Mann-Kendall (n=7 no ejecutada, aprueba, rechaza),
  KS (aprueba, rechaza), y lógica OR de determinar_warnings_tendencia.
  Series de rechazo verificadas con smoke test antes de escribir.
  Documenta pendiente: valor crítico n=7 Tabla A.4 sin confirmar con Facundo.

- tests/unit/core/test_outliers.py — 7/7 tests pasando.
  Cubre las tres rutas del código: TEST_NOT_EXECUTED_ZEROS (cero en caudal),
  TEST_NOT_EXECUTED_CONDITION (cero o negativo en cualquier tipo),
  sin atípico, y con atípico. Tests separados verifican que
  warning_nivel es siempre "normal" y que valor_atipico es el
  valor original de la serie, no su logaritmo.
  Serie con atípico verificada con smoke test antes de escribir.

- tests/unit/core/test_pipeline.py — 8/8 tests pasando.
  Cubre pipeline bloqueante (serie corta, sin resolución temporal,
  strings sin suficientes numéricos), nivel_confianza="validado"
  con serie numpy seed=1 n=50 (seed=42 descartada — Anderson rechaza),
  nivel_confianza="con_warnings" con serie_facundo, Chow no_ejecutada
  sin detener el pipeline, filtrado de strings antes de pruebas,
  y presencia de n1/n2 en Cramer.

#### Estado final — feature/tests-unitarios COMPLETA (comportamiento)
51/51 tests pasando. Ruff limpio. Sin warnings en pytest.
Sin importaciones prohibidas en core/.
Tests de regresión matemática bloqueados — esperando series
reales de Facundo en formato digital.

### Archivos creados en feature/services-sse
- `metis/services/session_store.py` — dict en memoria de sesiones activas con asyncio.Event y timeout 300s
- `metis/services/analysis_service.py` — orquestación SSE: parseo → pipeline → pausa Chow → re-ejecución → persistencia
- `metis/core/types.py` — agregado campo `valor_atipico: float | None` a TestResult
- `metis/core/outliers.py` — calcular_chow llena valor_atipico con el valor original de la serie

### feature/core-etapa2 — EN CURSO

Motor de análisis de frecuencia: 13 distribuciones con métodos por distribución según tesis.
Pendientes de confirmación con Facundo: ME/MC en otras distribuciones, ceros en 5 distribuciones.
Ver .claude/rules/core-etapa2-implementation.md y .claude/rules/formulas-etapa2.md.

#### Fase 1 — Scaffold y tipos base ✓ COMPLETA

Archivos creados:
- metis/core/etapa2/__init__.py — exports públicos del subpaquete
- metis/core/etapa2/types.py — MetodoResult, DistResult, Etapa2Result, EventoDiseno,
  CONVERGENCIA=1e-7, STATUS_OK/NO_CONVERGE/NO_APLICABLE/DISABLED_ZEROS
- metis/core/etapa2/empirical.py — probabilidades_weibull (T=(n+1)/m, P=1-1/T — Tesis Cap. IV sec. IV.1)
- metis/core/etapa2/eea.py — calcular_eea (Ec. IV-263), es_high_eea (umbral 5% — decisión METIS)
- metis/core/etapa2/distributions/__init__.py — DISABLED_WITH_ZEROS y PENDING_ZEROS_CONFIRMATION como frozenset
- metis/core/etapa2/distributions/uniforme.py        — N_PAR=2, momentos/mv, IV-58 a IV-62
- metis/core/etapa2/distributions/normal.py          — N_PAR=2, momentos/mv/ml, IV-92 a IV-105
- metis/core/etapa2/distributions/gumbel.py          — N_PAR=2, momentos/mv/ml/me, IV-177 a IV-199
- metis/core/etapa2/distributions/gve.py             — N_PAR=3, momentos/mv/ml, IV-203 a IV-245
- metis/core/etapa2/distributions/lognormal2p.py     — N_PAR=2, momentos/mv, DISABLED_WITH_ZEROS, IV-107 a IV-109
- metis/core/etapa2/distributions/lognormal3p.py     — N_PAR=3, momentos/mv, PENDING_ZEROS, IV-111 a IV-120
- metis/core/etapa2/distributions/logpearson3.py     — N_PAR=3, momentos_directo/momentos_indirecto/mv, DISABLED_WITH_ZEROS, IV-247 a IV-260
- metis/core/etapa2/distributions/gamma2p.py         — N_PAR=2, momentos/mv/ml, DISABLED_WITH_ZEROS, IV-123 a IV-135
- metis/core/etapa2/distributions/gamma3p.py         — N_PAR=3, momentos/mv, PENDING_ZEROS, IV-137 a IV-144
- metis/core/etapa2/distributions/exponencial_beta.py    — N_PAR=1, momentos/mv, DISABLED_WITH_ZEROS, IV-65 a IV-67
- metis/core/etapa2/distributions/exponencial_x0_beta.py — N_PAR=2, momentos/mv, PENDING_ZEROS, IV-70 a IV-74
- metis/core/etapa2/distributions/gen_pareto.py      — N_PAR=3, momentos/mv/mc, PENDING_ZEROS, IV-145 a IV-156
- metis/core/etapa2/distributions/gen_exponencial.py — N_PAR=2, momentos/mv/ml, PENDING_ZEROS, IV-77 a IV-89

Patrón de stubs: ajustar() retorna STATUS_NO_APLICABLE (pipeline2.py puede ejecutarse de punta
a punta antes de implementar ninguna distribución); cuantil() levanta NotImplementedError.
Cada archivo incluye referencias a ecuaciones de la tesis como documentación ejecutable.

#### pipeline2.py — línea base del smoke test (Fase 1)
Smoke test con serie_facundo (n=40, sin ceros): 13 distribuciones, 30 llamadas
a ajustar(), todas retornan no_aplicable, 0 crashes, 0 warnings.
Con tiene_ceros=True: 4 distribuciones correctamente disabled_zeros
(exponencial_beta, lognormal2p, gamma2p, logpearson3).
A medida que avance Fase 2, el número de status=ok crecerá desde 0.

#### Fase 2 — EN CURSO

##### Distribuciones implementadas
- Normal — momentos, mv, ml — smoke test OK
- Gumbel — momentos, mv, ml, me — smoke test OK
  Bugs encontrados y corregidos: IV-179/IV-180 mal
  transcriptas en formulas-etapa2.md (sumas, no medias)
- Log-Normal 2p — momentos, mv — smoke test OK
  Refactor: _ut extraída a utils.py (compartida por
  Normal, Log-Normal 2p, 3p, Log-Pearson III)
- Log-Pearson III — momentos_directo, momentos_indirecto, mv — smoke test OK
  momentos_directo no_aplicable para serie_facundo (B=2.63, fuera del rango
  (3,6]) — comportamiento correcto según tesis. momentos_indirecto y mv
  convergen correctamente.
- GVE — momentos, mv, ml — smoke test OK
  momentos: converge. mv: no_converge (esperado según tesis).
  ml: no_aplicable — pendiente respuesta de Facundo sobre
  inconsistencia IV-238 vs IV-243/244 (ver docs/decisiones/decision029.md)

##### Errores corregidos en formulas-etapa2.md
- Gumbel MV IV-179/IV-180: eran medias, son sumas con n
- Log-Normal 3p IV-113: exponente incorrecto en g
- Log-Normal 3p IV-114: signo invertido en ẑ
- Log-Normal 3p IV-116: era σ̂²y, es σ̂y directamente
- Log-Pearson III IV-260: cuantil con WH correcto
- GVE — IV-203/204 signos invertidos y coeficiente g⁴ incorrecto,
  rangos de g incorrectos, IV-208/209/210-215 ausentes,
  IV-216-218 P/Q/R ausentes, IV-234 faltaba -ln(2)/ln(3),
  IV-237 signo, IV-239 fórmula incorrecta

- Log-Normal 3p — momentos, mv — smoke test OK
  Fórmulas IV-111 a IV-116 corregidas en formulas-etapa2.md.
  momentos y mv convergen. x0 negativo es válido (umbral
  muy por debajo del mínimo observado).

##### Fase 2 COMPLETA

#### Fase 3 — COMPLETA

##### Distribuciones implementadas
- Exponencial β — momentos, mv — smoke test OK
  momentos y MV coinciden (β=1/x̄). DISABLED_WITH_ZEROS=True.
  EEA alta (~95) para serie_facundo — esperado, ajuste pobre.

- Gamma 2p — momentos, mv, ml — smoke test OK
  momentos: alpha=22.81, beta=3.90, Q100=137.8, EEA=36.3
  mv: alpha=23.00, beta=3.86, Q100=137.6, EEA=36.2
  ml: polinomio IV-130 produce EEA alta (~118) para esta serie —
  el ranking lo deprioritiza automáticamente. DISABLED_WITH_ZEROS=True.
  NOTA nomenclatura: la tesis usa β̂ como forma en MV/ML (IV-126) y
  α̂ como forma en Momentos (IV-123). El módulo unifica: alpha=forma, beta=escala.

- Gamma 3p — momentos, mv — smoke test OK
  momentos: con g=0.19, β̂=110, x0=-1963, Q100=-1940, EEA=2114 —
  matemáticamente correcto según IV-137/138/139, ranking lo deprioritiza.
  La tesis no define umbral mínimo de g — solo guard g≈0 implementado.
  mv: beta=24.4, alpha=3.75, x0=-2.67, Q100=137.4, EEA=36.7 — converge.
  PENDING_ZEROS_CONFIRMATION=True.

#### Fase 4 — COMPLETA

##### Distribuciones implementadas
- Uniforme — momentos, mv — smoke test OK
  momentos: alpha=56.66, beta=121.14, Q100=120.50, EEA=37.40
  mv: alpha=54.10, beta=130.40, Q100=129.64, EEA=40.95

- Exponencial (x₀, β) — momentos, mv — smoke test OK
  momentos: x0=70.28, beta=18.62, Q100=156.01, EEA=34.52
  mv: x0=54.08, beta=0.89, Q100=58.19, EEA=39.97
  PENDING_ZEROS_CONFIRMATION=True.

- Generalizada Exponencial — momentos, mv, ml — smoke test OK
  momentos: alpha=79.34, lambda=0.0512, Q100=175.23, EEA=47.47
  mv: no_converge — sistema IV-80/IV-81 no converge para serie_facundo (comportamiento esperado)
  ml: alpha=0.81, lambda=0.009, Q100=488.72, EEA=115.90 (EEA alta, ranking deprioritiza)
  PENDING_ZEROS_CONFIRMATION=True.
  NOTA IV-77: la ecuación como escrita tiene -1/α = x̄/S sin solución válida.
  Se implementa CV-matching con momentos teóricos de la GE. Pendiente confirmar con Facundo.
  ~~NOTA IV-84: la tesis escribe "+ψ(1)" — se implementa "-ψ(1)" (forma correcta). Pendiente Facundo.~~
  **Corrección 09/09/2026 (DECISIÓN 069):** afirmación falsa en los dos sentidos —
  el código implementa "+ψ(1)" (no "-ψ(1)"), y "+ψ(1)" (con ψ(1) = -γ) ES la forma
  fiel a la tesis. El problema real de ML era otro: un desfasaje de índice en los
  momentos de probabilidad pesada — el código usaba la media donde IV-83 pide M̂(1)
  y M̂(1) donde pide M̂(2), y nunca calculaba M̂(2). Corregido; ML queda NO_APLICABLE
  (λ̂<0 siempre). Ver `docs/decisiones/decision069.md` y `formulas-etapa2.md` §4.

- Generalizada de Pareto — momentos, mv, mc, mpp — smoke test OK
  momentos: eps=0.553, mu=65.70, sigma=53.32, Q100=154.60, EEA=47.30
  mv: no_converge — esperado según tesis
  mc: eps=0.508, mu=66.97, sigma=49.99, Q100=155.94, EEA=46.88
  mpp: eps=5.362, mu=45.70, sigma=648.84, Q100=166.71, EEA=72.51
  PENDING_ZEROS_CONFIRMATION=True.

##### Bugs corregidos en Fase 4
1. gen_pareto MC — fsolve reportaba convergencia falsa (residual=0.007 en valor inicial
   ε=0.3). El root real estaba en ε≈0.51. Fix: scan + brentq sobre (-0.49, 50.0),
   iterando sobre todos los brackets para evitar raíz espuria cerca de ε=0
   (denom_b≈0 → B_hat→∞). Ver DECISIÓN 010 en docs/decisiones/decision010.md.
2. ValueError guard propagado a cuantil() en gen_exponencial y gen_pareto —
   p debe estar en (0,1). Propagación al resto de distribuciones pendiente (ver abajo).

##### Pendientes con Facundo — surgidos en Fase 4
- gen_pareto MPP: guard denominador IV-167 = 0 puede dispararse para ciertas series
  (I2*(n-1) - I1 = 0) → STATUS_NO_APLICABLE. Confirmar si hay restricción adicional en tesis.
- gen_pareto MC: confirmar rango válido de ε en la tesis (implementado -0.49 a 50.0
  con justificación teórica en límite inferior, conservador en superior).

#### Guard p ∈ (0,1) en cuantil() — ~~PENDIENTE PROPAGACIÓN~~
~~Propagado en: gen_exponencial, gen_pareto.~~
~~Pendiente en: uniforme, normal, gumbel, gve, lognormal2p, lognormal3p, logpearson3,
gamma2p, gamma3p, exponencial_beta, exponencial_x0_beta.~~
Los asserts se deshabilitan con python -O — usar siempre if/raise.

**Corrección 09/08/2026 (plan de implementación de Etapa 2, Bloque 0.3):** la
Fase 4.5 de abajo ya estaba hecha y nadie lo registró — verificado que el
guard `if not (0.0 < p < 1.0): raise ValueError(...)` está presente como
primera línea de `cuantil()` en las **13** distribuciones, no solo en las dos
que listaba esta entrada. Antes quedaba como afirmación en prosa,
desincronizable en silencio (y de hecho se desincronizó); ahora lo sostiene
`tests/unit/core/etapa2/test_cuantil_guard.py`, parametrizado sobre
`_DISTRIBUCIONES` de `pipeline_etapa2.py` (no una lista hardcodeada — una
distribución nueva entra al test sola). Verificado con
`pytest tests/unit/core/etapa2/test_cuantil_guard.py -v` — 52 casos en verde
(13 módulos × 4 valores de `p` inválidos: `0.0`, `1.0`, `-0.1`, `1.1`).

#### Fases siguientes
- ~~Fase 4.5: propagar guard p∈(0,1) a todas las cuantil() pendientes~~ —
  **COMPLETA, verificada y registrada 09/08/2026** (ver corrección arriba).
- Fase 5: pipeline2.py — orquestación exhaustiva
- Fase 6: tests de comportamiento

#### ACTUALIZACIÓN 15 de Julio de 2026 — cierre del primer análisis E2E del core estadístico

Se completó el primer análisis end-to-end del core estadístico (Etapa 1 +
Etapa 2 juntas), corriendo el flujo real y completo del pipeline
(`ejecutar_etapa1()` seguido de `ejecutar_etapa2()`, sin atajos) contra las
9 estaciones disponibles de la tesis de Facundo Ganancias Martínez, a modo
de pruebas de regresión contra sus resultados publicados. Documentado en
`.claude/rules/auditoria/` — `fases/fase1-unitarias.md` (fidelidad de
fórmula), `fases/fase2-cableado.md` (integración entre módulos),
`fases/fase3-testing.md` (integridad de la suite de tests), `fases/fase4-e2e.md`
(el análisis E2E en sí, estación por estación en
`regresion/regresion-e2e-coreEstadistico/est_0X-e2e.md`), con el informe de
consolidación en `regresion/regresion-e2e-coreEstadistico/consolidacion-e2e.md`
y las preguntas abiertas a escalar a Facundo en `pendientes-facundo.md`.

**No queda cerrado por completo** — hay pendientes reales sin resolver
(preguntas a Facundo con respuesta cerrada, necesidad del Excel original de
la tesis para varios casos, y un par de correcciones cosméticas ya
identificadas, como el conteo real de combinaciones distribución×método).
Pero **no queda ninguna parte del core estadístico sin analizar** — de acá
en más todo lo que falta es accionar sobre pendientes ya identificados y
redactados, no seguir auditando a ciegas. Dos bugs de código reales se
encontraron y corrigieron en el proceso (DECISIÓN023 en
`docs/decisiones/decision023.md`, DECISIÓN025 en
`docs/decisiones/decision025.md`), ambos verificados sin regresión
contra las 9 estaciones.

**Próximo paso: comenzar el desarrollo de autenticación** (continuación de
`feature/auth-refactor` — ver Parte 2 más abajo, ya no bloqueada: las
credenciales de Soporte IT de la UCC llegaron el 15/07/2026).

### feature/auth-refactor — mergeado a staging ✓

#### Decisión implementada
Autenticación usuario/contraseña + bcrypt + JWT HttpOnly Cookie con verificación de cuenta por mail @ucc.edu.ar.
Mecanismo SMTP: App Password via smtp.gmail.com:587 (Opción B — confirmada por IT).
Ver docs/decisiones/ — DECISIÓN 001, 002, 003, 004, 005.

#### División en dos partes
Parte 1 — COMPLETADA
Parte 2 — BLOQUEADA esperando IT (cuenta metis-noreply@ucc.edu.ar + App Password de 16 dígitos)

**ACTUALIZACIÓN 15 de Julio de 2026:** credenciales recibidas de Soporte IT
de la UCC — Parte 2 deja de estar bloqueada. Queda como próximo trabajo a
implementar (ver actualización en la sección de `feature/core-etapa2` más
arriba).

#### Paso 0 completado — Alembic configurado
- alembic/env.py — psycopg2 síncrono para migraciones,
  asyncpg sigue para la app. Base.metadata conectada.
- alembic/versions/001_baseline_schema.py — esquema inicial,
  generada manualmente, verificar con BD activa
- alembic/versions/002_add_password_hash_email_verified.py —
  agrega password_hash y email_verified a users,
  generada manualmente, verificar con BD activa
- Pendiente ejecutar: alembic stamp head (BD existente)
  o alembic upgrade head (BD vacía) cuando Docker esté activo

#### Parte 1 completada
- Paso 1: architecture.md actualizado (columnas password_hash y email_verified en tabla users)
- Paso 2: auth/google.py eliminado
- Paso 3: db/models/user.py — agregados password_hash (String 255) y email_verified (Boolean)
- Paso 4: schemas/auth.py — RegisterRequest, LoginRequest, VerifyRequest, UserMe extendido
- Paso 5: auth/email.py creado con mock SMTP (loggea token, pendiente aiosmtplib)
- Paso 6: auth/router.py reescrito — /register, /verify, /login, /logout, /me
- Paso 7: auth/__init__.py sin cambios (exports no cambian)
- Paso 8: .env.example actualizado — eliminadas vars Google OAuth, SMTP comentado
- requirements.txt — agregados bcrypt==4.1.3, psycopg2-binary==2.9.9, alembic==1.13.1

#### Smoke test de auth — COMPLETADO ✓

7 pasos ejecutados contra Docker local. Resultado: todos pasaron.

Bugs encontrados y corregidos durante el smoke test:
- auth/email.py: `logger.info()` → `print(flush=True)` — el root logger suprime
  INFO de loggers de aplicación; print garantiza visibilidad en Docker logs
- auth/router.py: `datetime.now(timezone.utc)` → `datetime.utcnow()` en la
  actualización de `last_login` — TIMESTAMP WITHOUT TIME ZONE no acepta
  datetime timezone-aware; el error era un 500 silencioso en POST /login
- docs/decisiones/, sprint.md: corregido el usuario psql en comandos de
  limpieza (`metis_user` → `metis`, que es el POSTGRES_USER real del .env)
- .env.example: reescrito con reglas explícitas de consistencia (ver DECISIÓN 008)

Pasos verificados:
1. POST /register → 201 + mensaje de verificación
2. Logs Docker → token MOCK SMTP visible con print()
2.5. POST /login antes de verificar → 403 AUTH_EMAIL_NOT_VERIFIED
3. POST /verify con token → 200
4. POST /login después de verificar → 200 + HttpOnly cookie
5. GET /me con cookie → 200 + email_verified: true
6. POST /logout → 200 + cookie eliminada (Max-Age=0)
7. GET /me sin cookie → 401

7. GET /me sin cookie → 401


#### Parte 2 — COMPLETADA ✓ (19 de Julio de 2026)

Mock de `auth/email.py` reemplazado por implementación real con
`aiosmtplib.send()` (App Password, smtp.gmail.com:587, start_tls=True).
`register` reordenado para mandar el mail antes de comitear el usuario
en base — evita usuarios huérfanos si el envío falla. `IntegrityError`
en registros concurrentes capturado y mapeado a
`AUTH_EMAIL_ALREADY_REGISTERED`. Excepciones logeadas con
`logger.exception()` — primer uso de `logging` en el repo.
Detalle completo de las decisiones de diseño (orden de operaciones,
alternativas de lock evaluadas y descartadas, precedente de mocking
para tests) en `docs/decisiones/decision032.md`.

- `requirements.txt` — agregado `aiosmtplib==5.1.2`
- `.env.example` — vars SMTP descomentadas y marcadas requeridas
- `tests/unit/auth/` — primeros tests del repo (10/10), primer uso de
  mocking (`unittest.mock` + `AsyncMock`) — precedente documentado en
  decision032.md
- `pytest.ini` — agregado `ignore::PendingDeprecationWarning:starlette.formparsers`
  (primer import de FastAPI en tests/unit/ expone una deprecation de
  Starlette/python-multipart). Bump que lo resuelve de raíz, diferido
  con condiciones explícitas de habilitación — ver decision033.md.
- `api-contracts.md` — sumado `500 AUTH_VERIFICATION_EMAIL_FAILED` al
  contrato de `register`, agregada sección `### Auth` al catálogo
  maestro de errores (no existía, sólo estaban documentados inline
  por endpoint)

#### Smoke test de Auth Parte 2 — COMPLETADO ✓ (20 de Julio de 2026)

Camino A (envío exitoso) y Camino B (falla real de conexión) verificados
contra el relay SMTP real de la UCC — no mockeado. Detalle completo de
los bugs encontrados en `docs/decisiones/decision034.md`; verificación
con evidencia real registrada en la actualización de `decision032.md`.

Bugs encontrados y corregidos durante el smoke test:
- `.env`: línea `SMTP_HOST` con `#` sin espacio adelante — python-dotenv
  no lo trataba como comentario, el resto de la línea quedaba pegado al
  valor. Trampa nueva de la misma familia que DECISIÓN 008 — pendiente
  sumarla como regla nueva a esa decisión (ver Regla 6 más abajo).
- `SMTP_HOST=<HOST-RELAY-ALIAS>` (dato literal compartido por IT) no
  coincide con el CN real del certificado (`<HOST-RELAY>`) — mismo
  servidor (misma IP), nombre de host distinto. Corregido, y verificado
  como infraestructura legítima de la UCC (ver DECISIÓN 034).
- `email.py` usaba `SMTP_USER` (identidad de autenticación, `<USUARIO-RELAY>`, sin
  dominio) también como remitente del mensaje — el mail se aceptaba y
  encolaba sin error, pero se perdía silenciosamente río abajo (candidato:
  SPF/DMARC sin dominio para validar). Separado en `SMTP_FROM_ADDRESS`.
- `tests/unit/auth/`: tras la separación de `SMTP_FROM_ADDRESS`, 3/4
  tests de `test_email.py` quedaron rotos sin que se corriera la suite
  para detectarlo — corregido, 12/12 en verde.

Pasos verificados (Camino A, contra `legajo@ucc.edu.ar` — mismo usuario
de prueba que Parte 1):
1. `POST /register` → 201, mail real recibido
2. Token real extraído del mail
3. `POST /verify` con token real → 200
4. `POST /login` → 200 + cookie HttpOnly
5. `GET /me` → 200, `email_verified: true`
6. Limpieza — `DELETE` aplicado, verificado con `SELECT`

#### Pendiente — verificación dentro de la red UCC (bloqueado, sin acceso a infraestructura real)

Todo lo verificado en el smoke test de arriba corrió desde red doméstica,
nunca desde un host dentro de la intranet de la UCC. Pendientes reales,
no urgentes hasta que haya acceso al servidor real (`<IP-SERVIDOR>`) —
ver DECISIÓN 034 para el detalle de qué se verificó desde afuera:

1. Alcanzabilidad de `<HOST-RELAY>:587` desde el servidor real de
   la UCC — no verificado. Reglas de firewall interno pueden comportarse
   distinto para tráfico interno vs. externo.
2. Resolución DNS interna — verificado solo contra DNS público (resolvió
   a `<IP-PUBLICA-RELAY-1>` y `<IP-PUBLICA-RELAY-2>`). Si la UCC usa DNS split-horizon,
   un host interno podría resolver distinto.
3. Coincidencia de certificado/hostname desde adentro — casi seguro el
   mismo servidor físico, pero no verificado directamente, sólo inferido.
4. Deploy real de METIS en la infraestructura de la UCC en sí — todo el
   stack corrió en Docker local hasta ahora. Pendiente para cuando
   arranque el despliegue real (no urgente todavía según milestones
   actuales — M4/M5 siguen lejos).

Ninguno de los cuatro bloquea el cierre de Auth Parte 2 tal como está
definida — son verificaciones de infraestructura, no de la
implementación de auth en sí.

### feature/frontend-fases1-5 — COMPLETA

Implementación de Fases 1 a 5 del frontend (28-29/07/2026), sobre el scaffold de
Fase 0 (`docs/historico/2026-07-22-frontend-fase0-scaffold.md`, ya
mergeado — movido desde `docs/superpowers/plans/` el 09/08/2026, ver
`docs/historico/README.md`). Plan completo y decisión por decisión en
`docs/frontend/frontend-implementation-plan.md` §10; resumen navegable en
`docs/historico/planes/frontend/informe-implementacion-frontend-fase1-6.md`.

**Nota de nomenclatura:** este proyecto ya usaba "Fase 1...Fase 6" para el
desarrollo de Core Etapa 2 (ver más arriba, `feature/core-etapa2`). El frontend
reutiliza los mismos números para una secuencia distinta. Toda mención nueva
dice explícitamente "Fase N del frontend" para no confundir ambas — las
entradas de esta sección son todas del frontend salvo que se aclare lo
contrario.

#### Fase 1 — Auth end-to-end
Archivos clave: `src/auth/AuthProvider.tsx`, `src/auth/guards.tsx`,
`src/api/auth.ts`, `src/api/client.ts` (agregó `ApiError`/`requestJson`),
`src/routes/entry/EntryPage.tsx`, `src/routes/auth-verify/AuthVerifyPage.tsx`.
Login/registro/anónimo en una sola pantalla, guards `RequireAuth`/
`RedirectIfAuthed`, flag de sesión anónima persistido en `localStorage`
(FE-7). Verificado contra Docker: login/logout/me reales; registro→verify
bloqueado por falta de SMTP real en desarrollo (FE-6, límite conocido, no un
bug de esta fase).

#### Fase 2 — Config + stream de Etapa 1
Archivos clave: `src/routes/config/ConfigPage.tsx`, `src/api/sse.ts` (hook
`useAnalysisStream`, SSE-sobre-fetch — DECISIÓN 040), `src/routes/stream/StreamPage.tsx`.
Timeline agrupado en 4 pasos (FE-11), modal de atípico de Chow real, router
state para pasar el form completo a `/stream` (FE-9). Verificado con CSV
sintético de 40 años contra el backend real, con un atípico forzado —
**dos bugs reales encontrados y corregidos** en `useAnalysisStream`
(`complete` pisando una `fase="error"` previa; `result_etapa1` sin desenvolver
el payload crudo del evento), ambos con test de regresión en `sse.test.ts`.
Detalle completo en `frontend-implementation-plan.md` §10, pendiente P5.

#### Fase 3 — Resultados de Etapa 1
Archivo clave: `src/routes/results/Etapa1ResultView.tsx` (componente
presentacional puro, reutilizado en Fase 4). Tres modos de presentación sobre
el mismo `Etapa1Result`: docencia+paso_a_paso (`<details>` colapsados, FE-15),
docencia+experto (tarjetas siempre abiertas), anónimo (fuerza experto, UX-D).
Sin sustitución de fórmulas (FE-14 — esa pieza es del PDF de exportación, no
de esta pantalla) ni gráficos (FE-16 — `Etapa1Result` no expone la serie
cruda). Verificado con datos reales en los tres modos.

#### Fase 4 — Historial
Archivos clave: `src/routes/history/HistoryPage.tsx`,
`src/routes/history/HistoryDetailPage.tsx`. Paginación 100% client-side,
tamaño de página 10 (FE-18 — sin volumen real que lo justifique todavía).
`HistoryDetailPage` lee `modo` de `AnalysisDetail.modo` persistido, no de
router state (ruta bookmarkeable). Verificado: lista y detalle reales
coinciden exactamente con lo visto en vivo en Fase 2/3.

#### Fase 5 — Mocks de Etapa 2
Archivos clave: `src/routes/ranking/RankingPage.tsx`,
`src/routes/design-events/DesignEventsPage.tsx`, `src/mocks/`. MSW intercepta
solo `POST /analysis/design-events` (tiene contrato REST documentado); el
ranking no tiene endpoint REST real (solo evento SSE nunca emitido) y
`RankingPage` importa el mock directo, sin red de por medio — DECISIÓN 042.
`PendingBadge` visible en ambas pantallas. Verificado manualmente en el
navegador de dev (única fase que no depende de backend real, por diseño).

#### Fase 6 — Pulido y accesibilidad — COMPLETA salvo D11
Bloque D (`docs/historico/planes/frontend/plan-mejora-frontend-pasada2.md`) y M3
(`docs/historico/planes/frontend/plan-mejora-frontend-pasada3.md`) cerraron las correcciones
puntuales de código y accesibilidad. Con `inert` ya aplicado al contenedor
de fondo (D10), el foco no podía escaparse del diálogo — el grueso del
focus trap ya estaba resuelto de hecho. M3 cerró lo que faltaba en
`StreamPage.tsx`, modal de atípico:
- **Auto-foco al abrir** — al contenedor del diálogo (`tabIndex={-1}`), no
  a ninguno de los dos botones. Foco en un botón sesgaría al usuario hacia
  esa decisión ante un Enter apurado; ninguna de las dos es un "cancelar"
  por defecto.
- **Escape no cierra el modal ni descarta la decisión** — decisión de
  producto, no de accesibilidad: el backend está bloqueado esperando
  (`session_store`, hasta 300s) y "rechazar"/"aceptar" son las únicas dos
  decisiones válidas, cada una con su propio código de auditoría
  (`TEST_OUTLIER_REJECTED_BY_USER`/`TEST_OUTLIER_ACCEPTED_BY_USER`) — un
  Escape accidental no puede convertirse silenciosamente en ninguna de las
  dos. Escape solo devuelve el foco al contenedor del diálogo.
- **Restaura el foco** al elemento que lo tenía cuando el modal se cierra.

Las tres con test de regresión (`StreamPage.test.tsx`). Único pendiente real
de Fase 6: `docs/decisiones/decision043.md` — DECISIÓN 043 (contraste WCAG
del tema Instrumento) — identidad visual fijada, pendiente de decisión de
Kevin/Octavio, no de implementación.

#### Verificación E2E fuera de las 6 fases nominales (backlog P4-P7)
~~Corrida contra `docker-compose up backend postgres` real, no mockeada. Login →
`200` + cookie, `GET /me` → `200`, logout → `200` + cookie borrada
verificada. Config→stream con CSV sintético de 40 años y atípico forzado,
resultados en los tres modos, historial con 6 análisis reales — todo
verificado punta a punta.~~ Único tramo genuinamente bloqueado: registro→verify,
por falta de SMTP real en desarrollo (no resoluble desde este backlog). Usuario
de prueba y sus análisis borrados de Postgres al cerrar la verificación — no
queda dato de prueba en la BD.

**Corrección 31/07/2026 (`fix/frontend-ui-integracion`, informe de diagnóstico
de UI rota):** el párrafo de arriba tachado quedó invalidado el mismo día que
se escribió — el commit `c27d6ac` (más abajo, "Bugs corregidos como parte de
esta rama") cambió el ciclo de vida de `StreamPage` horas después de esta
verificación, e introdujo F1 (`docs/historico/planes/frontend/informe-diagnostico-ui-rota.md`):
bajo `<StrictMode>` (el modo real de desarrollo), el stream se abortaba a sí
mismo al montar y nunca avanzaba. Dos PRs se mergearon a `staging` con CI
verde y 98 tests en verde sin que nadie volviera a abrir el navegador después
de ese commit. La verificación "Config→stream... verificado punta a punta"
citada arriba corresponde a un estado del código anterior a `c27d6ac`, no al
que terminó mergeado. F1 fue diagnosticado y corregido en
`fix/frontend-ui-integracion` — ver ese informe y
`docs/historico/planes/frontend/plan-arreglo-ui-rota.md` para el detalle completo y el resto de
los once defectos encontrados en la misma pasada (F2-F12).

#### Bugs corregidos como parte de esta rama
- `useAnalysisStream`: `complete` pisaba una `fase="error"` previa con
  `"done"` — corregido, `complete` ya no sobreescribe una fase de error.
- `useAnalysisStream`: `result_etapa1` nunca llegaba a `state.result` porque
  `onmessage` no desenvolvía ese evento en particular — corregido.

#### Decisiones asociadas
D1-D20 del plan original, migradas a `docs/decisiones/` según criterio
explícito — ver DECISIÓN 039 (criterio de promoción y tabla de equivalencia
completa), DECISIÓN 040 (SSE sobre fetch), DECISIÓN 041 (sin TanStack Query,
patrón único de test), DECISIÓN 042 (alcance de mocks de Etapa 2). El resto
(D2, D6-D18) quedan como notas `FE-NN` en `frontend-implementation-plan.md` §10.

#### Pendiente
- Fase 6 (pulido, accesibilidad) — ver Bloque D del plan de mejora.
- Tres hallazgos de backend encontrados durante esta implementación pero no
  escalados en su momento — registrados recién en la pasada de mejora
  posterior: DECISIÓN 036 (partición de Cramer personalizada inalcanzable),
  DECISIÓN 037 (`etapas` descartado, `AnalysisRequest` sin cablear),
  DECISIÓN 038 (códigos de error fuera del catálogo).

---

### fix/frontend-ui-integracion — Bloques 0-3 completos

Rama de arreglo abierta tras el hallazgo de que la app estaba rota en uso
real pese a dos PRs mergeados con CI verde (ver la corrección de 31/07/2026
más arriba). Punto de entrada completo:
`docs/historico/planes/frontend/informe-diagnostico-ui-rota.md` (diagnóstico, doce defectos
F1-F12) y `docs/historico/planes/frontend/plan-arreglo-ui-rota.md` (plan priorizado en 4
bloques). Sale de `staging` (no de `fix/frontend-pasada2`, que ya estaba
mergeado a `staging` vía PR #18 al momento de abrir esta rama).

**Bloque 0 — reproducir antes de arreglar:** `StreamPage.lifecycle.test.tsx`
escrito en rojo contra el código real, confirmando F1. Confirmación manual en
navegador (Network tab: `POST /analysis/stream` en `net::ERR_ABORTED`) y
contraprueba diferencial (sacar `<StrictMode>` temporalmente, ver que el
stream avanza, revertir de inmediato).

**Bloque 1 — bloqueantes (P0):**
- 1.3(a): `scripts/seed-dev-user.sh` + `clean-dev-user.sh` — automatiza el
  INSERT bcrypt que este archivo ya documentaba en prosa, vía `docker compose
  exec` (no nombres de contenedor hardcodeados).
- 1.1+1.2 (F1): `StreamPage.tsx` pasa a un solo efecto con limpieza
  colocada — la guarda `startedRef` de dos efectos separados es lo que
  rompía bajo el doble montaje de StrictMode. `sse.ts::onclose` ahora mueve
  la fase a `error` con código nuevo `STREAM_CLOSED_EARLY` si el servidor
  cierra sin `complete`.
- 1.4 (F3): `AuthProvider.refetch()` distingue 401 legítimo de un fallo real
  (red caída, CORS, 500); `login()` ahora puede lanzar y lo hace con
  `SESSION_NOT_ESTABLISHED` si `/me` no confirma la sesión tras un login
  200.

**Capa 2 de testing (4.1+4.2):** `src/test/renderPage.tsx` — toda página se
renderiza bajo `StrictMode` desde ahora (regla, no algo que recordar por
archivo). `StreamPage.integration.test.tsx` — componente y hook reales, solo
la red interceptada en el borde (mock de `fetchEventSource`, no MSW — ver
nota inline sobre por qué, coherente con DECISIÓN 041). `routes.navigation.test.tsx` —
grafo de navegación sobre el array `routes` real, no rutas de mentira.

**Bloque 2 — navegación (F4-F8):** `TopBar` con links reales según sesión
(`enterAnonymously`/`exitAnonymously` en `AuthProvider`), "Cerrar
sesión"/"Salir" navegan a `/` en vez de dejar al usuario en la misma
pantalla. Botón "Continuar a Etapa 2" en `ResultsPage` (con `PendingBadge`).
Guard nuevo `RequireSession` (auth o anónimo) en `/config`, `/stream`,
`/results`, `/ranking`, `/design-events`. Timeline de `StreamPage` reemplaza
`disabled` nativo por `aria-disabled` + pill "esperando resultados" — un
paso sin resultados todavía y uno roto se veían idénticos antes.

**Bloque 3 — infraestructura (F9-F12):** `frontend/Dockerfile` (multi-stage,
nginx sirviendo el build estático) — verificado end-to-end por primera vez
en la historia del proyecto: `docker-compose up -d` levanta los cuatro
servicios, `http://localhost/` responde 200, `/ping` proxea al backend real,
`/config` sirve la SPA vía `try_files` fallback, login real funciona same-origin
a través de nginx. Default de CORS en `main.py` corregido de `:3000` a
`:5173` (F10 — el resto de "unificar FRONTEND_ORIGIN/FRONTEND_URL" resultó
innecesario: `.env`/`.env.example` ya las documentaban como dos variables
intencionalmente separadas, con valores ya correctos). `nginx.conf` proxea
`/ping` (F11). `.catch()` agregado al `postDesignEvents(...)` de
`DesignEventsPage` (F12).

**Pendiente de esta rama:** Bloque 4.3 (E2E con Playwright) y 1.3(b)
(escotilla SMTP en desarrollo) — ambos requieren escribir una DECISIÓN nueva
primero (046 y 045 respectivamente [corrección 05/08/2026, H1 del roadmap
post-pasada4: 045 la tomó "Fondos animados en Canvas 2D" — la escotilla SMTP
queda reasignada a **049**, ver `docs/decisiones/README.md`]) antes de
implementarse; no se avanzó sobre ninguno de los dos. `testing.md` y
`architecture.md` actualizados en consecuencia (ver sus propias notas de
corrección).

---

### feature/frontend-pasada5 — COMPLETA (06-09/08/2026)

Cuarta pasada de mejora del frontend, sobre la identidad visual "Instrumento"
cerrada en la pasada 4. Plan completo en
`docs/historico/planes/frontend/plan-mejora-frontend-pasada5.md`, cierre en
[`docs/historico/planes/frontend/informe-resultados-pasada5.md`](historico/planes/frontend/informe-resultados-pasada5.md)
— punto de entrada para retomar el estado exacto de verificación bloque por
bloque. Cuatro PRs apilados (Bloque A+B #37, Bloque C+D #38, Bloque E #39,
Bloque F #40), los cuatro mergeados a `staging`: paridad del tema claro
(token `--glow`), tercer fondo animado migrado a Canvas 2D (`three` sale del
proyecto — DECISIÓN 051), elevación de cards, `TopBar` como cluster de
vidrio, dropzone real + panel de muestra de columnas en `ConfigPage`
(`ColumnPreviewPanel`), y blur del scrim en el modal de atípico.

---

### fix/frontend-feedback-facundo — PR abierto (#88, 15/09/2026), sin mergear

Cinco de los seis hallazgos de
`docs/historico/planes/frontend/plan-fixes-feedback-facundo-02-09-2026.md` (feedback de
Facundo en uso real, 02/09/2026). Tres commits en la rama:

- **F1+F2+F4** (`363db68`) — texto cortado en las tablas de métodos de
  `Etapa2RankingView` (grilla más flexible + contenedor con `overflow-x`
  propio) y resalte del período de retorno elegido en el gráfico de eventos
  de diseño (marcador más grande, token `--acc-hi`, `aria-pressed`).
- **F3** (`4390dd0`) — fórmulas de Etapa 1 en modo paso a paso con KaTeX en
  vez de texto monoespaciado — revierte parcialmente la sección "HTML
  plano, no KaTeX" de DECISIÓN 064 (`katex@0.16.22`, `BlockMath.tsx`,
  `import()` dinámico — +1,58 kB gzip en el bundle inicial, addendum de
  costo en `decision064.md`).
- **F5(b)** (`2552748`) — la card de `ConfigPage` se alinea contra el
  divisor del panel de columnas (`justify-self`) en vez de centrarse sola.

**F5(a) — panel flotante, implementado y descartado, no se mergea.** Se
construyó el pedido completo de Facundo (cuarto modo de `PanelDock`,
arrastre por mouse/teclado, clamp contra el viewport, y una segunda vuelta
con colisión contra la card para que no quedara forzado a vivir siempre
debajo de ella) y se probó en uso real: la hitbox de colisión resultaba más
grande que la forma visual de la card, sin sumar lo suficiente para
justificar seguir puliéndolo. Revertido por completo a HEAD —
`useColumnPanelDock.ts`, `ConfigPage.tsx`, `ColumnPreviewPanel.tsx/css`,
`tokens.instrumento.css` — sin rastro de `"floating"` en código ni tests.
**`decision063.md` no lleva addendum:** el flotante nunca llegó a
commitearse, así que la decisión original ("panel acoplado, no ventana
flotante") sigue siendo exactamente lo que el código hace. Cierre
documentado en `plan-fixes-feedback-facundo-02-09-2026.md`, sección F5.

Verificado: `npx tsc -b`, `npm run lint`, `npm test` (351 passed),
`npm run build` — todos en verde, sin warning de chunk grande. **Pendiente
antes de mergear:** correr el flujo completo en el navegador (Definition of
Done del propio plan) — no verificado en esta sesión, checklist sin tildar
en el PR.

---

## Plan de implementación de Etapa 2 de punta a punta — EN CURSO

Ver `docs/historico/planes/plan-etapa2-implementacion.md` (se borra cuando los siete PRs
cierren) para el detalle completo. Progreso real, PR por PR:

- **PR 1 — Bloque 0 (higiene de documentación).** Mergeado (#42, 09/08/2026).
  `docs/superpowers/` reubicado a `docs/historico/`, `.superpowers/` de la
  raíz eliminado, guard p∈(0,1) registrado como test real
  (`tests/unit/core/etapa2/test_cuantil_guard.py`, ver corrección más arriba
  en este archivo), `docs/pendientes-tecnicos.md` creado.
- **PR 2 — Bloque A0 (decisiones 052-055).** Mergeado (#43, 09/08/2026).
  Contrato SSE de Etapa 2 con pausa, `session_store` con TTL, `etapas` de
  punta a punta (cierra DECISIÓN 037), por qué `full_pipeline.py` no se usa
  desde `services/`.
- **PR 3 — Bloque A1-A3 (contrato SSE, session_store, etapas).** Mergeado
  (#44, 09/08/2026).
  `session_store.py` reescrito a `SessionState` con TTL y barrido perezoso
  (interfaz pública sin cambios, Chow no se tocó). Endpoint nuevo
  `POST /analysis/distribution-decision` (404 `SESSION_NOT_FOUND`, 400
  `DIST_SELECTION_INVALID`), reemplaza a `design-events` en
  `api-contracts.md`. `etapas` parseado y validado en el borde (400
  `CONTRACT_ETAPAS_INVALID`), `stream_etapa1()` renombrado a
  `stream_analysis()` — con alias de import en `api/v1/analysis.py` porque
  la ruta FastAPI ya se llama igual (`stream_analysis`), sin el alias el
  segundo `def` pisa el nombre importado y la ruta terminaría
  llamándose a sí misma. `AnalysisRequest`/`CramerParticionCustom` borrados
  de `schemas/analysis.py` (código muerto, ninguna ruta los importaba).
  Frontend: `AnalysisStreamForm` manda `etapas` (default `"1"`, sin selector
  de alcance todavía — eso es Bloque B4). **Lo que este PR no hace:** la
  orquestación real de Etapa 2 (llamar `ejecutar_etapa2()`, emitir
  `result_etapa2_ranking`, pausar de verdad) — con `etapas=1,2` el stream
  corre exactamente igual que con `etapas=1`. Eso es el Bloque A5
  ("orquestación"), deliberadamente en el próximo PR junto con A4 (eventos
  de diseño) y A6 (persistencia real, tests de integración). Verificado:
  `pytest -m unit` 237 passed, 1 skipped; `ruff check`/`format --check
  metis/` limpio; `check-error-catalog.sh` sincronizado con los tres códigos
  nuevos.
- **PR 4 — Bloque A4-A6 (eventos de diseño, orquestación real,
  persistencia, tests).** EN CURSO. `core/etapa2/design_events.py` nuevo
  — `calcular_eventos_diseno(modulo, parametros, periodos_retorno)`,
  F = 1 - 1/T, un período que falla no tumba el resto (`valor: null` para
  ese evento). `EventoDiseno.valor` ensanchado de `float` a `float | None`
  en consecuencia. `_serializar_etapa2()` (hermana de `_serializar_etapa1()`,
  grilla completa sin aplanar a top-3) y orquestación real en
  `stream_analysis()`: con `etapas=[1,2]` y `nivel_confianza != "rechazado"`
  corre `ejecutar_etapa2()`, guarda `serie`/`tiene_ceros`/`etapa2` en la
  sesión, emite `result_etapa2_ranking`, pausa, resuelve con
  `distribution-decision`, calcula eventos y emite `result_etapa2_eventos`
  → `complete`. Detalle técnico no obvio: el mismo `asyncio.Event` de
  `SessionState` se reutiliza para las dos pausas posibles (Chow y
  distribución) — se limpia con `.clear()` antes de la segunda espera, sin
  eso la segunda pausa no esperaría de verdad si Chow ya se resolvió antes
  en el mismo stream (ver `.claude/rules/core/statistical-pipeline.md`).
  `_persistir()` ahora recibe `etapas` y `etapa2_result` reales — ya no
  hardcodea `etapas=["1"]`. `full_pipeline.py` recibió la nota de docstring
  que DECISIÓN 055 prometía y que no se había escrito. Primer test de
  `tests/integration/` (`test_etapa2_stream_distribution_decision.py`,
  CU-02 sin BD). Verificado: `pytest -m "unit or integration"` 250 passed,
  1 skipped; `ruff`/`check-error-catalog.sh` limpios; smoke test manual
  real vía HTTP (`httpx.AsyncClient` contra el backend en Docker) para
  CU-02 y CU-01 — este último confirmado con `psql`:
  `analyses.etapas={1,2}`, `analysis_results.etapa2` con las 13
  distribuciones, `decisiones` con la clave `distribucion`.
- **PR 5 — Bloque B (frontend real de Etapa 2).** Mergeado (#46, 09/08/2026). Decisión de
  arquitectura previa (Kevin, antes de arrancar): la pausa de Etapa 2 se
  resuelve DENTRO de `StreamPage`, mismo patrón que el modal de Chow pero
  inline (sin backdrop/focus-trap — la grilla de 13 distribuciones no cabe
  en un diálogo de confirmación chico). `/ranking` y `/design-events` como
  rutas separadas se retiraron. `useAnalysisStream` gana la fase
  `waiting_distribution` y `resolveDistribution()`. Componentes nuevos
  `Etapa2RankingView`/`Etapa2EventosView` (`routes/results/`), reusados en
  modo interactivo (`StreamPage`) y de solo lectura (`ResultsPage`,
  `HistoryDetailPage`). Cascada de remociones porque cada una perdía su
  único propósito: `src/mocks/` completo (MSW, `PendingBadge`, los dos
  `.mock.ts`), la dependencia `msw` de `package.json`, el botón "Continuar
  a Etapa 2" de `ResultsPage`. Simplificación deliberada de este bloque:
  sin selector editable de períodos de retorno todavía — se manda siempre
  el default de `api-contracts.md`. `ConfigPage` gana el selector de
  alcance (`etapas`) que faltaba. DECISIÓN 042 marcada superada con
  addendum. Los cuatro códigos `DIST_*` que esperaban en
  `scripts/error-catalog-allowlist.txt` a que Etapa 2 fuera real ya tienen
  traducción — allowlist vacío por primera vez, lo que expuso un bug real
  en `check-error-catalog.sh` (`set -e` sobre un `grep` sin matches
  abortaba el script entero antes de correr ningún chequeo), corregido en
  el mismo commit. Verificado: `npm run lint && npm test && npm run build`
  — 185 tests en verde; smoke test manual real en navegador contra el
  backend en Docker (anónimo, `etapas=1,2`): ranking real de 13
  distribuciones, "Elegir" → `POST /analysis/distribution-decision` real
  (200), evento de diseño con valor calculado real — confirmado además por
  fuera del navegador (test de integración de A6 y un smoke test HTTP
  directo) que el stream completa correctamente hasta `complete`.

- **PR 6 — Bloque C (gráficos interactivos).** Mergeado (#47, 11/08/2026). DECISIÓN 056:
  `d3-scale`+`d3-shape` con SVG propio (no Recharts, no canvas) — mismo
  criterio que DECISIÓN 045/051 (código propio y chico, defendible ante el
  tribunal, antes que una dependencia grande). Componente de bajo nivel
  `frontend/src/charts/InteractiveChart.tsx` (zoom por rueda y por selección
  de rectángulo, tooltip con `(T, valor)` exacto al hover, navegación por
  teclado entre marcadores con flechas/Home/End, reset), reusado por los dos
  gráficos del bloque: `Etapa2AjusteChart` (puntos empíricos vs. curva de la
  distribución elegida) y `Etapa2EventosChart` (curva continua + marcadores
  en los períodos de retorno pedidos), ambos montados dentro de
  `Etapa2EventosView`. Eje X siempre logarítmico (T) — es el único uso que
  tienen estos dos gráficos.

  **Cambio de contrato para que el gráfico de ajuste tuviera de dónde sacar
  los datos** (C2 del plan advertía justo este riesgo): `Etapa2Result` gana
  `puntos_empiricos` (`core/etapa2/types.py::PuntoEmpirico`, poblado en
  `ejecutar_etapa2()` con la misma `probabilidades_weibull()` que ya usaba el
  cálculo de EEA) — persistido, viaja en `result_etapa2_ranking` y en
  `analysis_results.etapa2`. `result_etapa2_eventos` gana `curva_ajuste` — un
  muestreo denso de 60 puntos (no los T discretos que pidió el usuario),
  calculado con la misma `calcular_eventos_diseno()` de A4, sin lógica nueva
  en `core/`. `curva_ajuste` NO se persiste (depende de la
  distribución+método elegidos, es parte del evento transitorio) — los dos
  gráficos solo están disponibles en la sesión interactiva
  (`StreamPage`→`ResultsPage` vía router state), no en `HistoryDetailPage`.

  **El toggle calendario/hidrológico que la maqueta original ponía por
  tarjeta (bug D5 de la pasada 2) no se trasladó** — cerrado por eliminación
  del control, no por corrección: el criterio de año decide qué valor cae en
  qué año (una regla de agregación aguas arriba de Etapa 1, Bloque F, sin
  implementar), no una opción de dibujo aguas abajo. Ya estaba fuera desde
  que el Bloque B borró `RankingPage`/`DesignEventsPage`; este bloque solo lo
  deja documentado como decisión, no como pendiente.

  **Bug real encontrado y corregido durante la verificación en navegador (no
  en los tests, que corren en jsdom sin `preventDefault` real):** React
  registra `onWheel` como listener passive por default — `preventDefault()`
  dentro del handler fallaba en silencio y el wheel-zoom no bloqueaba el
  scroll de la página por debajo. Se reemplazó por un listener nativo
  (`svg.addEventListener("wheel", handler, { passive: false })`) vía
  `useEffect`, único cambio de `InteractiveChart.tsx` motivado por esto.

  Verificado: `pytest -m "unit or integration"` en verde (dos tests de
  integración nuevos para `puntos_empiricos`/`curva_ajuste`), `ruff`
  limpio; `npm run lint && npm test && npm run build` en verde (196 tests,
  incluidos 8 de `InteractiveChart` sobre SVG real con
  `getBoundingClientRect` mockeado, sin snapshots); aumento de bundle medido
  antes/después con `git stash` — +13.15 kB gzip (bajo el techo de 15 kB de
  DECISIÓN 056). Smoke test manual real en navegador de dev contra el
  backend en Docker: ranking + gráfico de ajuste con 40 puntos empíricos
  reales, gráfico de eventos con 8 marcadores reales, zoom por rueda,
  zoom por selección de rectángulo (confirmado por el rango de los ticks del
  eje X antes/después), reset, tooltip y navegación por teclado (flechas,
  Home, End) verificados contra el DOM real, no solo por captura de pantalla
  (el entorno de esta sesión no compone frames para `screenshot`, mismo
  límite ya documentado en el cierre del Bloque B).

  **Encontrado durante la verificación, no un bug de este bloque:** el
  proceso de `uvicorn` del contenedor `pi_metis-backend-1` no corre con
  `--reload` — `docker cp` actualiza los archivos en el contenedor pero el
  proceso ya arrancado sigue sirviendo el código que tenía en memoria hasta
  un restart explícito (`docker restart`). `pytest`/`ruff` corren siempre
  como procesos nuevos vía `docker exec` y no lo sufren; solo lo sufre
  verificar contra el servidor HTTP ya corriendo. Anotado en
  `docs/pendientes-tecnicos.md` para no repetir el diagnóstico la próxima
  vez.

- **Bloque D retirado del plan (Kevin, 09/08/2026).** Los tests de regresión
  matemática contra la tesis los lleva Octavio por su lado — la sección §6
  del plan queda como insumo para él, no como tarea de este frente. Sin PR
  propio en la numeración de abajo.

- **Bloque F rediseñado (Kevin, 09/08/2026), antes de arrancar PR 7.** El año
  hidrológico deja de ser una dicotomía calendario/hidrológico con un
  toggle — pasa a ser un solo parámetro `mes_inicio_anio ∈ [1..12]`,
  configurable, donde el año calendario es simplemente el caso
  `mes_inicio_anio = 1`. Se agrega la regla de recorte de años parciales en
  los extremos (se descartan, nunca se completan ni interpolan —
  `constraints.md` ya lo prohibía) y el tratamiento del hueco interior. Ver
  `docs/historico/planes/plan-etapa2-implementacion.md` §7 (F3-F6) para el detalle completo —
  DECISIÓN 057 lo va a formalizar cuando el Bloque F3-F4 esté escrito.

- **PR 7 — Bloque F2 (los tres bugs de contrato temporal).** Mergeado (#48, 12/08/2026).
  Independiente de A-C, sin bloqueo externo. **F2.2** —
  `contract.py::_espaciado_regular()` comparaba deltas exactos en días
  (`len(set(diffs)) == 1`); con `resolucion_temporal == "mensual"` ahora
  compara por ordinal de mes (`DatetimeIndex.to_period("M").asi8`, secuencial
  por construcción), insensible a que un mes tenga 28, 30 o 31 días. Al
  investigar se encontró un segundo bug de la misma familia, no listado
  originalmente: con timestamps de texto (una columna de fecha subida por
  CSV, sin `parse_dates` en `pd.read_csv`), restar dos strings levantaba
  `TypeError`, capturado por un `except` que devolvía "regular" sin avisar
  nunca — el chequeo se saltaba en silencio para cualquier serie con fechas
  de texto, irregular o no. El fix nuevo (reusa
  `parser.py::parsear_timestamps()`, renombrada de `_parsear_timestamps` para
  poder compartirla entre los dos módulos de `core/validacion/`) cubre ambos
  casos con la misma rama. **F2.3** — `parser.py::_inferir_resolucion()`
  usaba `(ts[-1]-ts[0])/(n-1)` (equivalente al promedio de los deltas
  consecutivos); un solo hueco largo en una serie mayormente mensual puede
  arrastrar ese promedio por encima del umbral de "anual" (300 días) aunque
  el espaciado real y dominante siga siendo mensual. Reemplazado por la moda
  de los deltas, que no se deja arrastrar por un outlier. **F2.1 no se cierra
  en este PR** — `_inferir_resolucion()` ya calculaba "mensual" antes de este
  PR, el bug real es que nada llama a una función de agregación cuando lo
  hace; esa función (`core/validacion/aggregation.py::agregar_a_maximos_anuales()`)
  todavía no existe, la escribe el Bloque F4 (PR 8). Documentado así en
  `docs/pendientes-tecnicos.md` en vez de fabricar un cierre parcial.
  Verificado: `pytest -m "unit or integration"` — 257 passed, 1 skipped (+3
  tests nuevos sobre los 254 del cierre de Bloque C); `ruff check`/`format
  --check` limpios; `check-error-catalog.sh` verde (sin códigos nuevos en
  este bloque).

- **PR 8 — Bloque F3-F4 (mes configurable, agregación y recorte, backend).**
  Mergeado (#49, 12/08/2026). Cierra F2.1. Módulo nuevo `core/validacion/aggregation.py` —
  función pura `agregar_a_maximos_anuales(serie, timestamps, mes_inicio)`,
  sin conocimiento de HTTP ni BD. Etiqueta cada mes con el año-período al que
  pertenece (`mes >= mes_inicio → año actual, si no → año-1`), agrupa,
  descarta los períodos incompletos (extremos con
  `CONTRACT_PARTIAL_YEARS_TRIMMED`, huecos interiores con
  `CONTRACT_INCOMPLETE_YEARS_DISCARDED` — motivo distinto porque significan
  cosas distintas) y devuelve el máximo de cada período completo. Llamada
  dentro de `ejecutar_etapa1()` (`core/pipeline/pipeline_etapa1.py`), paso 0,
  antes de `validar_contrato()` — nunca en `services/`, tal como fija
  DECISIÓN 057.

  **`mes_inicio_anio` de punta a punta:** `POST /analysis/stream` (`Form`,
  default 7, validado `[1..12]` → 400 `CONTRACT_MES_INICIO_INVALID`),
  `stream_analysis()`, `ejecutar_etapa1()`, persistido en
  `analyses.configuracion` junto a `cramer_particion`. Frontend:
  `AnalysisStreamForm` manda el campo (default 7, sin selector real todavía
  — eso es F5) siguiendo el mismo patrón que `etapas` en el Bloque A.

  **El bug real que apareció al cablear esto, no anticipado por el plan:**
  con la agregación adentro de `ejecutar_etapa1()`, el índice que reporta
  Chow pasa a referirse a la serie *agregada* cuando la entrada era mensual
  — `services/analysis_service.py::_mapear_indice_a_serie_original()`
  operaba directo sobre `serie_original` (la serie mensual cruda); mapear un
  índice de la serie anual contra la mensual habría borrado un dato mensual
  sin relación con el atípico real al rechazar un atípico. Se agregan
  `serie_efectiva`/`timestamps_efectivos` a `Etapa1Result` — la serie
  realmente analizada (igual a la entrada si no hubo agregación, la agregada
  si la hubo) — y `services/` usa esos campos, no `serie_original`, para el
  mapeo de índice y para Etapa 2. `analyses.serie` (persistencia) sigue
  siendo la serie cruda subida, sin cambios — es auditoría de lo que se
  subió, no de lo que se analizó. Cubierto por
  `tests/integration/test_stream_agregacion_mensual.py` — el segundo test de
  ese archivo falla de inmediato (índice apuntando a un dato mensual
  arbitrario, no al atípico real) si se revierte el fix.

  `full_pipeline.py::ejecutar_pipeline_completo()` recibió el mismo fix por
  la misma razón (usaba `filtrar_numericos(serie)` sobre la serie cruda para
  Etapa 2 en vez de `etapa1.serie_efectiva`) — no lo usa `services/`
  (DECISIÓN 055) pero sí los tests de regresión de Octavio, y habría quedado
  con el mismo bug latente para entrada mensual.

  Tres códigos de error nuevos (`CONTRACT_MES_INICIO_INVALID`,
  `CONTRACT_PARTIAL_YEARS_TRIMMED`, `CONTRACT_INCOMPLETE_YEARS_DISCARDED`) en
  `api-contracts.md` y `errors.es.ts` en el mismo commit — DECISIÓN 038.
  `constraints.md` corregido: la sección "año hidrológico" pasa de describir
  julio-junio como constante del sistema a describir `mes_inicio_anio` como
  el parámetro real, con julio como default de la región centro.

  Verificado: `pytest -m "unit or integration"` — 272 passed, 1 skipped (+15
  sobre el cierre del Bloque F2: 9 de `aggregation.py`, 4 de wiring en
  `ejecutar_etapa1()`, 2 de integración con Chow); `ruff`/`check-error-catalog.sh`
  limpios; `npm run lint && npm test && npm run build` en verde (196 tests,
  sin cambios de conteo — F5 todavía no agrega UI real). Smoke test manual
  real vía HTTP contra el backend en Docker: el mismo archivo mensual de 15
  años analizado con `mes_inicio_anio=1` da n=15 sin recorte; con
  `mes_inicio_anio=7` da n=14 con `CONTRACT_PARTIAL_YEARS_TRIMMED`
  ("1999 (6/12 meses), 2014 (6/12 meses) — período efectivo 2000–2013").
  CU-01 con `mes_inicio_anio=9`: `analyses.configuracion` confirmado con
  `psql` — `{"mes_inicio_anio": 9, "cramer_particion": "default"}`. Usuario
  y análisis de prueba borrados al cerrar la verificación.

- **PR 9 — Bloque F5 (selector de mes y período efectivo, frontend).** EN
  CURSO. Cierra el Bloque F completo (F2-F5) — sin cambios de backend, ese
  trabajo ya estaba cerrado por el PR 8. `frontend/src/i18n/mesInicioAnio.ts`
  nuevo — `etiquetaSelectorMes()`/`notaCriterioAnio()` compartidas entre
  `ConfigPage` (texto del `<option>`) y `Etapa1ResultView` (nota de
  resultados), para que ambos digan exactamente lo mismo.

  **Selector en `ConfigPage`.** Doce opciones (`DOCE_MESES`), default 7
  (julio, igual que el default del backend), siempre incluido en
  `AnalysisStreamForm.mes_inicio_anio` — el backend ya lo ignora cuando la
  resolución es anual (PR 8), así que el frontend no necesita replicar esa
  lógica. Habilitado/deshabilitado según la columna X elegida: `esAnioPuro()`
  (distinta de `pareceFechaOAnio()`, deliberadamente laxa y usada solo para
  la preselección heurística) exige que las 4 muestras sean año puro
  (`/^\d{4}$/`) antes de deshabilitar — con fecha completa, o sin preview
  todavía (inputs de texto de respaldo), el selector queda habilitado por
  default.

  **Nota de "criterio de año" en resultados.** `Etapa1ResultView` gana el
  prop opcional `mesInicioAnio` — sin él, la nota simplemente no se
  renderiza. Solo viaja en la sesión interactiva (`ConfigPage` → `StreamPage`
  → `ResultsPage` vía router state, mismo mecanismo que ya usaba `modo`) —
  no llega a `HistoryDetailPage`, mismo límite ya aceptado para
  `curva_ajuste` en el Bloque C: `analyses.configuracion` no viaja en la
  respuesta de `GET /history/{id}` y exponerlo ahí es un cambio de contrato
  de backend fuera del alcance de este PR (la fila de la tabla de PRs del
  plan lo marca explícitamente "(frontend)"). El warning de recorte
  (`CONTRACT_PARTIAL_YEARS_TRIMMED`) no necesitó ningún cambio — ya viajaba
  con el período efectivo en su propio `descripcion`
  (`_warnings_de_agregacion()`, PR 8) y `Etapa1ResultView` ya renderizaba
  `warning.descripcion` tal cual en el banner genérico de warnings.

  Verificado: `npx tsc -b`, `npm run lint`, `npm test` (201 tests, +5 sobre
  el cierre del PR 8: 3 de `ConfigPage.test.tsx` sobre el selector
  habilitado/deshabilitado/envío del mes elegido, 2 de `ResultsPage.test.tsx`
  sobre la nota presente/ausente), `npm run build` — todos verdes. Backend
  sin cambios — `pytest -m "unit or integration"` sigue en 272 passed, 1
  skipped, re-verificado tras un restart de los contenedores Docker durante
  esta sesión. Smoke test manual en el navegador de dev contra el backend
  real: las 12 opciones del selector con el rótulo exacto esperado
  ("Julio — el año va de julio a junio", etc.), default en julio confirmado
  contra el DOM real.

---

## Plan de cierre de pendientes no-test — CERRADO (12/08/2026)

Cinco PRs, `docs/plan-cierre-pendientes-no-test.md` (borrado tras este
cierre — lo que sobrevive son las decisiones, las correcciones a
`.claude/rules/` y la fila tachada de `docs/pendientes-tecnicos.md`, mismo
criterio que el plan de Etapa 2). Orden pensado para que cada PR fuera
mergeable solo; PR3-PR5 terminaron apilados uno sobre el otro (cada uno
dependía de verdad del contrato/código del anterior, no solo
conceptualmente), con la base retargeteada a `staging` en cuanto el PR de
abajo mergeaba.

- **PR 1 — Hot reload del backend** (`fix/backend-hot-reload`, [#51](https://github.com/CarpinetiOctavio/PI_METIS/pull/51)).
  `docker-compose.yml`, servicio `backend`: `command: uvicorn ... --reload`
  + `volumes: ["./backend:/app"]` — cierra la fila de `pendientes-tecnicos.md`
  sobre `docker cp`/`docker restart` como paso manual obligatorio.
  `architecture.md` actualizado con el YAML nuevo y el caveat de que este
  mismo compose aproxima el despliegue de la UCC (dev-only, se separaría a
  un `docker-compose.override.yml` si aparece un compose de producción
  real — anotado como fila nueva en `pendientes-tecnicos.md`, sin cerrar).
  Verificado editando `metis/main.py` en el host sin `docker cp` ni
  `docker restart`: `WatchFiles detected changes... Reloading` en los logs
  y el cambio reflejado en `curl` de inmediato. `pytest -m "unit or
  integration"` 272 passed, 1 skipped, sin regresión.

- **PR 2 — DECISIÓN 058** (`docs/decision058`, [#52](https://github.com/CarpinetiOctavio/PI_METIS/pull/52)).
  Solo documentación, antes de tocar código — mismo patrón que el Bloque A0
  del plan de Etapa 2. Fija la partición completa de qué serie se expone
  dónde (`analyses.{serie,timestamps,configuracion}` = entrada auditada,
  `analysis_results.etapa1.datos` = resultado), acota la regla de "dos
  versiones" de `constraints.md` (aplica a serie temporal y boxplot
  mensual, no a Chow ni a los dos gráficos de Etapa 2), fija que la
  versión calendario se calcula en `core/` y nunca en TypeScript, decide
  no hacer backfill de análisis viejos, y calcula el tope de payload
  (~59 KB en el peor caso realista — recalculado a ~63 KB en el PR 4 tras
  la corrección de `serie_calendario`, ver abajo). Reescribe la fila FE-16
  de `pendientes-tecnicos.md` con el diagnóstico real (verificado contra
  el código: tres huecos de serialización/persistencia, no "`Etapa1Result`
  no expone la serie cruda" — eso ya lo había resuelto DECISIÓN 057).

- **PR 3 — Backend: contrato, persistencia y migración**
  (`feature/serie-en-contrato-etapa1`, [#53](https://github.com/CarpinetiOctavio/PI_METIS/pull/53)).
  `Etapa1Result` gana `serie_original`/`timestamps_originales`/
  `resolucion_original` (capturados en `ejecutar_etapa1()` antes de la
  agregación). `_serializar_etapa1()` gana el bloque `datos` completo y un
  segundo argumento `mes_inicio_anio` (no el `ParsedData` completo —
  alternativa evaluada y descartada, `_persistir()` también la llama).
  `test_result_dict()` expone `indice_atipico`. Migración `005` —
  `analyses.timestamps`, JSONB nullable sin backfill. `get_analysis_by_id()`
  devuelve `serie`/`timestamps`/`configuracion`, cerrando el hueco que el
  PR 9 del plan de Etapa 2 había dejado anotado (`mes_inicio_anio` ya se
  persistía, pero el endpoint no lo devolvía). **Bug real encontrado al
  cablear esto:** la segunda ejecución de `ejecutar_etapa1()` (tras
  rechazar un atípico) corre sobre la serie ya agregada y pierde el origen
  mensual real — se copian `serie_original`/`timestamps_originales`/
  `resolucion_original` desde la primera ejecución antes de serializar el
  resultado final, cubierto por un test de integración nuevo. Verificado:
  `pytest -m "unit or integration"` 277 passed, 1 skipped (+5 sobre la
  línea base); smoke test manual real vía `httpx` contra el backend en
  Docker (CU-01) con `psql` confirmando `analyses.timestamps` con 144
  elementos ISO-8601 reales.

- **PR 4 — Frontend: serie temporal y gráfico de Chow**
  (`feature/graficos-etapa1`, [#54](https://github.com/CarpinetiOctavio/PI_METIS/pull/54)).
  **Bug real encontrado al construir el consumidor, corregido antes de
  seguir:** `serie_calendario` (DECISIÓN 058) se había documentado como
  `list[float]` suelto, del mismo largo que `serie_efectiva` — falso, la
  agregación calendario recorta sus propios extremos de forma
  independiente y puede tener más o menos puntos (confirmado con un test
  real: 12 años calendario dan 11 puntos con `mes_inicio_anio=7` pero 12
  con `mes_inicio=1`). Pasa a `{serie, timestamps}`. `InteractiveChart`
  gana `xScale?: "log" | "linear"` — el propio docstring del componente ya
  pedía esto. Dominio/zoom/distancia de hover se bifurcan por escala: una
  razón multiplicativa no sirve para años cercanos entre sí (ej.
  2000-2010, razón ~1.005, muy por debajo del guard log de 1.05 — con el
  guard viejo aplicado sin querer a un eje lineal, ningún zoom por
  selección habría sido posible sobre un rango de años real). Componentes
  nuevos `Etapa1SerieTemporalChart` (con toggle configurado/calendario,
  solo con carga mensual) y `Etapa1ChowChart` (sin toggle — apartamiento
  parcial documentado de la regla de dos versiones, Chow corrió sobre
  `serie_efectiva` y su atípico no tiene sentido en la agregación
  calendario). Verificado: `npm test` 212 passed (+11), delta de bundle
  +0.83 kB gzip; smoke test manual en el navegador de dev contra el
  backend real (CU-02): los dos gráficos con 11 puntos reales cada uno
  (recorte real: 1999 y 2011 parciales, período efectivo 2000-2010),
  toggle "Calendario" cambiando a 12 puntos y mostrando la nota de "vista
  comparativa" — confirma en vivo el mismo número que predijo el test
  unitario del PR 3.

- **PR 5 — Frontend: boxplot mensual e historial** (`feature/boxplot-mensual`,
  [#55](https://github.com/CarpinetiOctavio/PI_METIS/pull/55)). Componente
  propio `charts/BoxPlot.tsx` (no forzado dentro de `InteractiveChart` —
  geometría distinta, sin zoom que tenga sentido sobre 12 meses fijos).
  `charts/quartiles.ts::calcularCuartiles()` — bisagras de Tukey (mediana
  exclusiva), convención documentada explícitamente (no "la que usa la
  librería"), con el caso degenerado `n=1` encontrado escribiendo el test
  (las dos mitades quedan vacías, `mediana([])` da `NaN` sin guard).
  `Etapa1BoxplotMensualChart` — doce cajas sobre `datos.serie_original` +
  `timestamps_originales`, toggle configurado/calendario que reordena el
  eje sin recalcular datos (a diferencia del de la serie temporal).
  `HistoryDetailPage` pasa `mesInicioAnio` a `Etapa1ResultView` y muestra
  un banner de estado vacío explícito para análisis persistidos antes de
  la migración `005` (`timestamps === null` como señal exacta, sin
  backfill). Verificado: `npm test` 227 passed (+15), delta de bundle
  +1.3 kB gzip; smoke test manual en el navegador de dev contra el backend
  real (CU-01, usuario de prueba verificado y borrado al cerrar): login,
  historial listando el análisis persistido, detalle con los tres
  gráficos reales — boxplot con 12 cajas reales, orden "Jul..Jun" por
  default y "Ene..Dic" al togglear "Calendario" (confirmado con
  `aria-pressed`); estado vacío verificado con un registro sintético
  (`timestamps=NULL` vía `psql`, clonado y borrado después) confirmando
  que el banner aparece.

**Cierre:** fila FE-16 de `pendientes-tecnicos.md` tachada con fecha y qué
la cerró (ver esa entrada); fila del caveat de compose de producción
(anotada en el PR 1) queda abierta, no urgente. `docs/plan-cierre-pendientes-no-test.md`
borrado en el mismo commit que esta sección.

---

## Plan de resolución diaria — EN CURSO (desde 28/08/2026)

`docs/historico/planes/plan-resolucion-diaria.md` (revisión 2) — acepta
`resolucion_temporal == "diaria"` como formato de entrada y lo agrega a
máximos anuales por el **camino A**, igual que mensual (DECISIÓN 057). Sale
del [informe de viabilidad](historico/planes/informe-viabilidad-resoluciones-temporales.md),
que descartó el camino B (analizar valores sub-anuales sin agregar) por
riesgo académico. Bloques `R1`–`R6`. Decisiones:
[065](decisiones/decision065.md) (el "sí" al camino A para
diaria — directo diaria→anual, cobertura asimétrica extremos/interior,
payload como agregación mensual, `== 1` en la inferencia) y
[066](decisiones/decision066.md) (el "no" al camino B —
defendible por sí solo, no depende de que el resto se implemente).

- **PR 1 — R1.1 (`parser.py`).** Mergeado ([#77](https://github.com/CarpinetiOctavio/PI_METIS/pull/77)).
  `_inferir_resolucion()` gana `moda_dias == 1 -> "diaria"`. `== 1` a
  propósito: semanal/quincenal y sub-diario (truncado por `.days`) quedan
  en `None`.
- **PR 2 — R2+R3 (`aggregation.py`, pipeline, payload).** Mergeado ([#78](https://github.com/CarpinetiOctavio/PI_METIS/pull/78)).
  `agregar_a_maximos_anuales(..., resolucion, cobertura_minima_interior)`
  con defaults que reproducen el camino mensual bit a bit; `_esperados()`
  genérico (bisiestos vía `pd.date_range`); clave de agrupación con día en
  modo diario (trampa: asigna, no maximiza); regla asimétrica de cobertura
  + `CONTRACT_INCOMPLETE_YEARS_ACCEPTED` (nuevo, no se emite con el umbral
  provisorio `1.0`); `agregar_a_maximos_mensuales()` para el payload
  (opción 2 — la serie diaria cruda no llega al frontend); campo nuevo
  `datos.resolucion_serie_original`; `_calcular_serie_calendario()` con
  `resolucion=` explícito (fix R3.4). `PeriodoDescartado`: `meses_*` ->
  `unidades_*`. Helpers de integración extraídos a
  `tests/integration/_sse_helpers.py` (dedup SonarCloud).
- **PR 3 — R4 (frontend).** Mergeado ([#79](https://github.com/CarpinetiOctavio/PI_METIS/pull/79)).
  `api/types.ts`: `resolucion_original` gana `"diaria"`, campo nuevo
  `resolucion_serie_original`. `Etapa1BoxplotMensualChart` /
  `Etapa1SerieTemporalChart`: guard sobre `resolucion_serie_original`,
  toggle habilitado para diaria, y **rótulos** distintos según el archivo
  era mensual o diario ("máximos mensuales agregados desde datos diarios"
  vs. "valores mensuales del registro").
- **PR 4 — R6 (decisiones + docs).** EN CURSO. `decision065.md`,
  `decision066.md`, y actualización de `constraints.md` /
  `statistical-pipeline.md` / `api-contracts.md` / `pendientes-facundo.md`
  (R0.1–R0.3) / `sprint.md` / `CLAUDE.md`.

**Preguntas abiertas a Facundo** (`pendientes-facundo.md`, sección
"Agregación temporal"): **R0.1** (umbral de cobertura del año interior —
posición provisoria `1.0` estricto), **R0.2** (media diaria vs. pico
instantáneo — **bloquea la exposición en la UI**, no la implementación),
**R0.3** (directo vs. encadenado — implementado directo).

- **PR 5 — fix de F1 + cierre de la revisión.** `fix/agregacion-colision-timestamp-duplicado`.
  [DECISIÓN 067](decisiones/decision067.md): `_acumular_maximo()` compartido por
  `agregar_a_maximos_anuales()` y `agregar_a_maximos_mensuales()` — ante colisión de clave
  (timestamp duplicado, warning no bloqueante) se conserva el **máximo**, no la última fila del
  archivo. Antes, un duplicado posterior de menor valor borraba el pico real del año sin ningún
  rastro. Bug preexistente de DECISIÓN 057, también para carga mensual. Cierra además F3 (test
  de `n < 10` con carga diaria) y F4 (precisión epistémica de la asimetría de cobertura, addendum
  a DECISIÓN 065).

**DoD cerrado (28/08/2026, verificado en `docs/historico/planes/revision-resolucion-diaria.md`):**

- **Las 9 series de regresión dan salida byte a byte idéntica** al baseline — comparado con
  `git worktree` sobre volcado de Etapa 1 completa + Etapa 2 con todas las combinaciones
  distribución/método/status/EEA (14.156 bytes, `cmp` limpio). Verificado dos veces: contra
  `45ca826` (antes del plan) y contra `origin/staging` (antes del fix de F1).
- **Smoke test con `docs/series prueba/serie_diaria_40anios.csv`:** 39 años, recorte correcto de
  1979 y 2019. Confirma el manejo de bisiestos cruzando el borde de año — con `mes_inicio_anio=7`
  el período 1979 espera 366 días por febrero de **1980**, no de 1979.
- **Tamaño real del evento SSE diario: 35,5 KB** (bloque `datos` ~31 KB) — 18× menos que los
  637 KB de la serie diaria cruda, y por debajo del peor caso mensual que DECISIÓN 058
  dimensionó en ~59 KB. La opción 2 de R3.3 funcionó como se proyectó.

**Revisión de código independiente:** `docs/historico/planes/revision-resolucion-diaria.md` — cinco hallazgos,
cuatro cerrados, uno de housekeeping (`git worktree prune` desde Windows). Registra además que
R1.2 del plan partía de una premisa equivocada, y que la implementación hizo bien en no seguirla
(ver `docs/pendientes-tecnicos.md`, `_espaciado_regular()` inerte para toda serie agregada).

**Queda pendiente de trazabilidad:** el PR 2.5 (`variable_diaria`) no dejó decisión numerada ni
addendum a DECISIÓN 065 — conviene cerrarlo antes de la defensa.

---

## Auditoría dirigida de restricciones de dominio — Etapa 2 (EN CURSO, desde 13/08/2026)

Continuación de la misma racha de "atacar pendientes acumulados" que
cerró el plan de arriba (12/08/2026) — pero de otra naturaleza: no es un
plan de features con PRs, es una auditoría dirigida a preguntas de
dominio abiertas en Etapa 2, listadas desde hace semanas en
`docs/auditoria/pendientes/pendientes-facundo.md` sin que nadie las
empujara activamente. Llevada por Octavio en paralelo con dos
asistentes — una sesión de auditoría dedicada ("Chat") y Claude Code
sobre este repo — con cross-verificación obligatoria: ningún hallazgo
entra a los documentos de auditoría sin que la otra parte lo revise
contra el código real o el texto de la tesis, no contra lo que la
primera parte reportó de palabra.

**Estructura nueva:** `docs/auditoria/hallazgos/` (13/08/2026) —
auditorías dirigidas a un tema puntual, posteriores al cierre de las
cuatro fases originales de `auditoria/fases/` y explícitamente no
numeradas como continuación de esa secuencia ("fase 5"), porque no lo
son. Un archivo por tema, no por fecha; cada entrada adentro sí va
fechada. Primer archivo: `restricciones-dominio-etapa2.md`. Ver
`docs/README.md` para el criterio completo de por qué esta carpeta y no
otra.

### Resuelto como decisión de implementación de METIS — no requirió a Facundo

- **DECISIÓN 060** (`docs/decisiones/decision060.md`, 17/08/2026) —
  guard de dominio `x0`/`µ` ≥ `min(serie)` en Exponencial x0-β y
  Generalizada de Pareto, método Momentos (mismo guard que ya tenían
  Gamma 3p y Log-Normal 3p). Verificado contra las 9 estaciones reales
  de la tesis: 6 de 9 violaban en Exponencial x0-β, 3 de 9 en Gen.
  Pareto, sin que nada lo detectara antes — devolvían `STATUS_OK` con un
  ajuste que viola el soporte que la propia fórmula declara (IV-68/69,
  IV-145/146).
- **DECISIÓN 061** (`docs/decisiones/decision061.md`, 17/08/2026) — de
  las 5 distribuciones marcadas
  `PENDING_ZEROS_CONFIRMATION=True`, 3 bloqueaban cero en la serie sin
  ninguna base matemática (verificado método por método: de 9
  combinaciones distribución/método, solo 1 —Generalizada
  Exponencial/MV— tiene una necesidad real de bloquear, `log(1-e^-λx)`
  indefinido en x=0). Default cambiado a "calcular igual y advertir"
  (`DIST_ZEROS_TOLERATED`, mismo mecanismo que `DIST_HIGH_EEA`) donde la
  fórmula lo permite — **resuelve el default de implementación
  mientras se espera confirmación, no la pregunta de dominio en sí**,
  que sigue abierta.
- **Repaso de numeración de estación cerrado** en `pendientes-facundo.md`
  — la NOTA 10/07/2026 dudaba de rotulado cruzado en 4 secciones (mismo
  tipo de error ya confirmado una vez en la tabla de GVE Momentos).
  Verificado a mano por Octavio contra la ficha real de la tesis en dos
  rondas (13/08 y 17/08/2026): las 4 secciones (Gen. Exp Momentos-L,
  Gamma 3p x0>min, LP3 Método Directo, Log-Normal 2p) quedan confirmadas
  sin ningún cruce entre estaciones.

**Consecuencia verificada de DECISIÓN 060, documentada, no oculta:**
cambia resultados que `docs/auditoria/regresion/regresion-e2e-coreEstadistico/`
ya tenía marcados `PASS` — 6 estaciones para Exponencial x0-β Momentos,
3 para Gen. Pareto Momentos (con efecto real en el puesto del ranking de
esa estación: mejora en est_08, empeora en est_04 y est_07). Notas
fechadas 17/08/2026 agregadas en cada `est_0X-e2e.md` afectado y en
`regresion/README.md` — las capas `regresion-unitaria/` y
`regresion-pipeline/` tienen las mismas cifras ahora obsoletas sin nota
propia, señalado en `regresion/README.md` en vez de repetido 12 veces.

### Pendientes que sí o sí deben escalarse a Facundo — no se resuelven por cuenta propia

Detalle completo de cada una en `pendientes-facundo.md`:

- **Gen. Exponencial, Momentos-L — λ negativo en las 9 de 9 estaciones**
  de la tesis. Derivación matemática propia (verificada) muestra que
  λ<0 no da una distribución válida para ningún x>0, pero la tesis no
  lo declara como restricción explícita en IV-83/84 — falta que Facundo
  confirme si es intencional.
- **Comportamiento ante ceros — la pregunta de fondo.** DECISIÓN 061
  fija el default mientras se espera, pero no contesta si un cero tiene
  sentido físico para Gamma 3p, Log-Normal 3p, Exponencial x0-β, Gen.
  Pareto o Gen. Exponencial. Sigue completamente abierta.
- **LP3 Método Directo** — la tesis reporta parámetros y EEA para B
  fuera de (3,6] en 3 estaciones (est_03, est_07, est_08); METIS aplica
  la restricción de IV-249 y la tesis no. Sin resolver.
- **Log-Normal 2p** — el criterio de `NO_APLICABLE` de la tesis no es
  universal entre estaciones (est_06 rompe el patrón que sí siguen
  est_03/est_04). Sin resolver.
- **Gamma 3p + MPP** — fórmula ausente del Capítulo IV pese a que la
  Tabla IV-1 la lista como aplicable. Hipótesis sin confirmar en
  `fase1-unitarias.md` (Greenwood et al. 1979 exige forma invertible,
  Gamma no lo es) — no alcanza para implementar sin que Facundo lo
  confirme o aporte otra fuente.
- **Discrepancias de EEA sin explicación (Causa C)** — varias
  combinaciones distribución/método donde METIS reconstruye a mano el
  EEA de la tesis a partir de los propios parámetros de Facundo y no
  coincide. Sin acceso al Excel real, no hay forma de saber por qué
  desde este lado.

**Estado: EN CURSO.** Quedan hallazgos de `hallazgos/` y preguntas de
`pendientes-facundo.md` sin cerrar — la auditoría sigue activa en
paralelo con la sesión dedicada ("Chat"). No confundir con "cerrado":
a diferencia del plan de arriba, este bloque no tiene un punto de
cierre único, es un frente continuo mientras haya preguntas de dominio
abiertas en Etapa 2.

---

## Plan de fixes post-verificación — 01/10/2026, CERRADO

`docs/historico/planes/plan-fixes-post-verificacion-01-10-2026.md` (archivado; resumen en `docs/planes-implementados.md` §16). Seis PRs desde `staging`; desde este plan el backend del feedback
de directores lo hacen Kevin y Claude (Octavio sin tiempo, sigue como reviewer). Estado: PR 0 (#96, limpieza de
planes), PR 1 (#97, UI: grilla por década, nota de tipo de variable, cards sin ajuste), PR 2 (#98, Pareto pendiente de
validación, DECISIÓN 074), PR 3 (#99, `disabled_negatives`, DECISIÓN 073) y PR 4 (#100, `desglose` de Anderson y Chow,
addendum a la 064) mergeados. PR 5 (#101, `POST /analysis/simulate-exclusion`, DECISIÓN 071, sin el flag
`VITE_SIMULATE_EXCLUSION`) mergeado el 01/10, con verificación en el navegador de Kevin. Queda fuera: bloque B (DECISIÓN 072 reservada), el reemplazo por la
media y el botón de simulación en `HistoryDetailPage`. Pendientes por persona en
`docs/checklist-pendientes-feedback-directores.md`.

---

## Exportación PDF, rótulo de T y comparación con otras herramientas — 06 a 08/10/2026

- **06/10, PR #107:** exportación PDF de CU-01 (DECISIÓN 075). `GET /export/{id}` y
  `POST /export/{id}/simulacion`; botón en `ResultsPage` y `HistoryDetailPage`.
- **08/10, `fix/rotulo-periodo-retorno`:** observación de Carlos Catalini, "los cálculos están bien pero el
  texto de los eventos de diseño siempre dice años". Verificado que T está en años para carga anual, mensual y
  diaria (DECISIÓN 066); el rótulo pasa a derivarse de la serie (DECISIÓN 076): eje, valor de diseño y una nota
  que explica la agregación, en la app y en el PDF. `pytest tests/unit/reportes`: 23 passed; `vitest`: 497
  passed en la rama (499 con el parche de `Etapa2Explorador` aplicado encima), lint y build limpios; verificado en el navegador
  con una serie mensual (CU-02) y en el PDF con las tres resoluciones.
- **08/10, `docs/comparacion-herramientas-y-pdf`:** comparación pedida por Carlos
  (`docs/auditoria/comparacion-herramientas/README.md`). Hallazgo principal: la Causa C de la fase 4 es un
  error de la planilla (U_T con F en lugar de 1 − F), documentado en
  `docs/auditoria/hallazgos/hallazgo-ut-planilla-causa-c.md` y escalado a Facundo. Documentación del proyecto
  actualizada por la exportación PDF.

---

## Plan de significancia y fixes de resultados — 18 y 19/10/2026, CERRADO

`docs/historico/planes/plan-significancia-y-fixes-18-10-2026.md` (archivado; resumen en
`docs/planes-implementados.md` §18). Cuatro PRs al `staging` del fork `Kevinmass/PI_METIS`, mergeados el 19/10:
#5 (A, exploración con la simulación de exclusión), #6 (B, α elegible 1/5/10 %, DECISIÓN 078), #7 (C, Chow con
todos los atípicos y una decisión por punto, DECISIÓN 079) y #8 (D, Chow no ejecutada explica por qué, revisión de
la 073). Verificado por Kevin en el navegador el 19/10. Defecto encontrado en la verificación: D-11 (#130, PDF con
α fijo en el subtítulo), corregido en #6. Al cierre: backend 920 tests de unidad e integración, frontend 532, E2E 7.
Llevado al repo original en el #132.

## Plan de revisión manual — 21/10/2026, CERRADO

`docs/historico/planes/plan-revision-manual-21-10-2026.md` (archivado; resumen en `docs/planes-implementados.md` §19).
Un PR al repo original, **#142**, un commit por bloque, mergeado a `staging` el 22/10 con los nueve checks de CI en
verde (cobertura del código nuevo 91 % backend y 97 % frontend, duplicación 0,53 %). Defectos D-12 a D-19 (#134 a
#141) cerrados con su test. DECISIÓN 080 (exclusiones guardadas, migración `006`). Recorrido en el navegador de Kevin
el 21/10 (capturas fuera del repo). Al cierre: backend 947 tests de unidad e integración, frontend 569, smoke 15.
**Correr `alembic upgrade head`** en cada entorno, incluido el servidor de la UCC.

## Plan de respuestas de Facundo — 22/10/2026, EN PR

`docs/plan-respuestas-facundo-22-10-2026.md`. Rama `feature/respuestas-facundo-22-10`, un commit por bloque: A (aviso
de longitud con la redacción de Facundo), B (`variable_diaria = "acumulado"`, revisión de la DECISIÓN 065), C
(cobertura mínima de los años interiores elegible, **DECISIÓN 081**, código `CONTRACT_COBERTURA_INVALID`) y D
(respuestas registradas en `pendientes-facundo.md`, revisión de la DECISIÓN 011, versión 2 en `pendientes-tecnicos.md`).
Sin migraciones: la cobertura vive en `analyses.configuracion`. Verificado el 22/10 con un recorrido de Playwright
contra el despliegue de `scripts/deploy-local.sh` (capturas fuera del repo): serie de 24 datos, diaria de 40 años como
"acumulado", mensual con un año interior incompleto a 100 % y 90 %, historial y PDF, y 49 % rechazado en la interfaz
y en el servidor. Al cierre: backend 983 tests de unidad e integración, frontend 588, smoke 15; duplicación 0,52 %.
Quedan para la reunión con Facundo: U_T, signos de la Generalizada de Pareto, t de Student con n impar y colas de
Mann-Kendall.
---

## Decisiones pendientes — no implementar hasta confirmar

- ~~**Partición de Cramer personalizada** — inalcanzable hoy por el endpoint
  `POST /api/v1/analysis/stream`: `cramer_particion` llega siempre como `str`
  vía `multipart/form-data`, y `calcular_cramer` indexa `particion["n1_pct"]`
  asumiendo `dict` en cualquier valor distinto de `"default"` → `TypeError`
  no manejado. El botón "Personalizada" de `ConfigPage.tsx` está `disabled`
  en consecuencia. Tres opciones evaluadas sin decisión cerrada — ver
  `docs/decisiones/decision036.md` — DECISIÓN 036. No implementar ninguna
  sin decidir entre las tres opciones primero.~~ **CERRADO 18/08/2026 por
  DECISIÓN 036** (Bloque H1 del plan post-avance, opción 1): `cramer_particion`
  distinto de `"default"` se parsea como JSON y se valida
  (`CramerParticionCustom`, recreado) antes de llegar a `services/` — JSON
  malformado, fuera de rango, o `n1_pct ≤ n2_pct` → 400
  `CONTRACT_CRAMER_PARTICION_INVALID`. `calcular_cramer()` no cambió su
  firma — el bug siempre fue que la rama `else` nunca recibía el `dict` que
  ya sabía indexar. Botón "Personalizada" habilitado en `ConfigPage.tsx`.

- ~~**`etapas` se recibe y se descarta en `POST /analysis/stream`** —
  `api/v1/analysis.py` declara `etapas: str = Form("1")` pero nunca lo pasa
  a `stream_etapa1()`; el frontend tampoco lo envía.
  `schemas/analysis.py::AnalysisRequest` (el modelo tipado que representaría
  el contrato completo) no lo importa ninguna ruta — código muerto. Inocuo
  mientras Etapa 2 esté mockeada en el frontend; **prioridad para M2/M3**,
  cuando Etapa 2 se exponga de verdad y el backend necesite saber si el
  usuario pidió `[1]` o `[1, 2]`. Ver `docs/decisiones/decision037.md` —
  DECISIÓN 037.~~ **CERRADO 09/08/2026 por DECISIÓN 054** (Bloque A1-A3 del
  plan de implementación de Etapa 2): `etapas` se parsea a `list[int]` en el
  borde del endpoint (`"1"`/`"1,2"`, cualquier otro valor → 400
  `CONTRACT_ETAPAS_INVALID`), `stream_etapa1()` se renombró a
  `stream_analysis()`, `AnalysisRequest` se borró, el frontend ya lo manda.
  Lo que sigue sin existir es la orquestación real de Etapa 2 (llamar
  `ejecutar_etapa2()`, emitir `result_etapa2_ranking`) — con `etapas=1,2` el
  stream hoy corre igual que con `etapas=1`. Eso es el Bloque A5, todavía no
  implementado.

- **Contraste WCAG AA de `tokens.instrumento.css`** — pendiente heredado de
  Fase 6 del frontend, hallazgos y propuesta calculada movidos a
  `docs/decisiones/decision043.md` — DECISIÓN 043 (M1, pasada 3 de mejora).
  Estado: PENDIENTE DE DECISIÓN — Kevin/Octavio.

---

## Entorno de desarrollo — datos de prueba

### Usuario de prueba para smoke tests de auth

Creado durante el smoke test de feature/auth-refactor en staging local.
No usar este mail en producción ni en entornos compartidos.

```
email:    legajo@ucc.edu.ar
password: <clave-de-prueba>
nombre:   Octavio
```

**Por qué documentarlo:** los tokens de verificación quedan en
`_pending_tokens` (memoria del proceso) y el usuario queda en la BD hasta
limpieza explícita. Sin esta documentación, un segundo smoke test fallaría
con `AUTH_EMAIL_ALREADY_REGISTERED` sin que quede claro por qué.

**Cómo obtener el token de verificación (mock SMTP) — DESACTUALIZADO, ver nota 28/07/2026 abajo:**
Con el backend corriendo, después de POST /register:
```bash
docker-compose logs backend | grep "MOCK SMTP" | tail -1
```
El token aparece en la URL: `.../auth/verify?token=<TOKEN>`

**ACTUALIZACIÓN 28/07/2026 (desde la Fase 1 del frontend, Auth):** este
procedimiento ya no funciona. `print("MOCK SMTP...")` pertenecía al mock de
`auth/email.py` de la Parte 1, reemplazado por completo en la Parte 2
(19/07/2026, envío real con `aiosmtplib`) — hoy no hay ningún log de token.
Peor aún: sin `SMTP_HOST/USER/PASSWORD` configurados, `send_verification_email()`
lanza `RuntimeError` **antes** de que el token se guarde en `_pending_tokens`, y
como el mail se manda antes de comitear el usuario (DECISIÓN 032, evita
huérfanos), `POST /register` **no crea ningún usuario ni token** — no hay nada
que rescatar de los logs. Sin credenciales SMTP reales, el flujo
registro→verify no se puede probar localmente en absoluto (ni con este
procedimiento ni con ningún otro atajo actual); solo queda cobertura de tests
con `fetch` mockeado. Ver `docs/frontend/frontend-implementation-plan.md` §10, Decisión
D6, para el detalle completo y por qué se decidió no tocar el backend para
reintroducir un log dev-only.

**Cómo limpiar el usuario después del smoke test:**
El usuario de psql que acepta el contenedor es el definido por
`POSTGRES_USER` en el `.env` (actualmente `metis`) — no `metis_user`
genérico. Verificar el valor con `docker inspect pi-postgres-1 | grep
POSTGRES_USER` antes de correr:
```bash
docker exec pi-postgres-1 bash -c \
  "psql -U metis -d metis -c \"DELETE FROM users WHERE email = 'legajo@ucc.edu.ar';\""
```
Verificar que no quedó:
```bash
docker exec pi-postgres-1 bash -c \
  "psql -U metis -d metis -c \"SELECT email FROM users;\""
```

**Cookie de sesión durante el smoke test:**
Se guarda en `/tmp/metis_smoke_cookies.txt` — archivo temporal, no commitear.
Se destruye al hacer POST /logout o al borrar el archivo.

**ACTUALIZACIÓN 29/07/2026 — insertar un usuario verificado sin pasar por
/register (sigue sin haber SMTP real):** confirmado que sin SMTP,
`POST /register` falla por completo (ver nota de arriba) — no hay forma de
crear NINGÚN usuario verificado vía la API todavía. Para probar
login/logout/me/historial del lado del frontend (verificación E2E del backlog
P4-P7, fuera de las 6 fases nominales del frontend — ver
"feature/frontend-fases1-5 — COMPLETA" más abajo, contra
`docker-compose up backend postgres`), se insertó un usuario ya
verificado directo en Postgres, generando el hash bcrypt con el propio
Python del contenedor backend (evita instalar `bcrypt` en el host):
```bash
docker exec pi_metis-backend-1 python3 -c \
  "import bcrypt; print(bcrypt.hashpw(b'una-password', bcrypt.gensalt()).decode())"

docker exec pi_metis-postgres-1 psql -U metis_user -d metis -c "
INSERT INTO users (id, email, nombre, password_hash, email_verified, created_at)
VALUES (gen_random_uuid(), 'legajo@ucc.edu.ar', 'Nombre', '<hash de arriba>', true, now());
"
```
Notar `pi_metis-backend-1`/`pi_metis-postgres-1` (guión bajo, prefijo del
nombre de carpeta real `PI_METIS`) — no `pi-postgres-1` con guión medio como
en las notas anteriores de este archivo; el prefijo del contenedor lo decide
Docker Compose a partir del nombre del directorio, no es fijo entre sesiones.
Verificar con `docker ps` antes de asumir cualquiera de los dos.
Limpieza al cerrar, incluyendo los análisis que haya generado el usuario
(`analysis_results` se limpia solo por `ON DELETE CASCADE`):
```bash
docker exec pi_metis-postgres-1 psql -U metis_user -d metis -c \
  "DELETE FROM analyses WHERE user_id = (SELECT id FROM users WHERE email = 'legajo@ucc.edu.ar');"
docker exec pi_metis-postgres-1 psql -U metis_user -d metis -c \
  "DELETE FROM users WHERE email = 'legajo@ucc.edu.ar';"
```

### Otros emails de prueba usados — Auth Parte 2 (SMTP real, 19-20/07/2026)

`2200999@ucc.edu.ar` — legajo inventado para el primer intento de
POST /register del smoke test de Camino A, antes de aclarar que hacía
falta una casilla real para confirmar entrega. Quedó huérfano en `users`
(201 sin verificar) porque el smoke test recién detectó el error un paso
después. Limpiado el 20/07/2026 con el mismo procedimiento de arriba.
No reusar — no es una casilla real.

### Regla general para datos de prueba

- Nunca commitear datos de prueba (usuarios, tokens, cookies) al repositorio
- Siempre limpiar la BD de staging local después de smoke tests manuales
- Si se necesita un fixture de BD persistente, documentarlo aquí con el
  script SQL de creación y el procedimiento de limpieza
- Preferir emails con formato de legajo (7 dígitos + @ucc.edu.ar) para
  pruebas — son inválidos en producción real y fáciles de identificar

---

## Milestones del proyecto

M1 — SSE operativo en staging
     CI verde, ruff limpio, pipeline emite eventos reales,
     tests unitarios core pasando

### M1 — Estado actual: EN CURSO

Criterios completados al 15 de Mayo de 2026:
- CI verde ✓
- ruff limpio ✓
- Pipeline emite eventos reales ✓
- Tests unitarios comportamiento 51/51 ✓
- Auth refactorizada y verificada end-to-end ✓

Criterios pendientes — bloqueados por factores externos:
- Tests de regresión matemática: esperando series reales
  de Facundo en formato digital. NOTA 15/07/2026: distinto del análisis
  E2E manual/documentado ya cerrado en `.claude/rules/auditoria/` (que usó
  series transcriptas del PDF de la tesis, no un fixture digital nativo de
  Facundo) — ese análisis no satisface este criterio de M1 tal como está
  redactado, sigue pendiente el archivo digital real si se quiere una
  suite automatizada en `tests/regression/`.
- Auth Parte 2 (SMTP real): esperando credenciales IT
  (cuenta metis-noreply@ucc.edu.ar + App Password). **RESUELTO 15/07/2026
  — credenciales recibidas de Soporte IT de la UCC desde 10/06/2026.**
- Verificación end-to-end del pipeline con CSV real:
  pendiente hasta tener frontend o cliente HTTP configurado

**ACTUALIZACIÓN 19 de Julio de 2026:** Auth Parte 2 (SMTP real)
completada — implementación, tests (10/10 en tests/unit/auth/) y
documentación (decision032.md, decision033.md) cerrados. De los tres
criterios pendientes listados arriba, éste queda resuelto por
completo — no sólo credenciales recibidas, como marcaba la nota del
15/07. Quedan 2 criterios pendientes para cerrar M1: tests de
regresión matemática y verificación E2E con CSV real.

**ACTUALIZACIÓN 29 de Julio de 2026:** Verificación end-to-end del pipeline
con CSV real — **CERRADA.** El backlog P4-P7 de
`docs/frontend/frontend-implementation-plan.md` §10 (pendiente P5) corrió un CSV
sintético de 40 años contra el backend real (`docker-compose up backend
postgres`, no mockeado), con un valor forzado a 6-7x el resto para disparar
Chow: los 4 grupos de pruebas de Etapa 1 llegaron y se resolvieron
correctamente, el atípico pausó el stream con el modal real, y
`resolveOutlier("rechazar")` desbloqueó la `iteracion:2` con el reemplazo
correcto de resultados (sin duplicar). Dos bugs reales de `useAnalysisStream`
aparecieron recién en esta verificación — ver
"feature/frontend-fases1-5 — COMPLETA" más abajo para el detalle. De los tres
criterios pendientes originales de M1, quedan **2**: tests de regresión
matemática (bloqueado externamente, esperando series de Facundo) y el tramo
registro→verify de Auth (bloqueado por falta de SMTP real en desarrollo — no
es un criterio de M1 en sí, pero es el único hueco real que queda en la
superficie de auth verificada).

**ACTUALIZACIÓN 29 de Julio de 2026 (pasada 3):** `pytest -m unit` corrido por
primera vez de punta a punta contra un entorno real — vía Docker
(`docker-compose up -d backend postgres`, `docker exec pi_metis-backend-1
pytest -m unit -v`), no contra el Python del host (que no tiene las
dependencias instaladas, ni `venv` en el repo — ver `CLAUDE.md`, sección de
comandos, actualizada con el procedimiento). **131 passed, 1 skipped.**
`ruff check`/`ruff format --check` también verificados dentro del
contenedor, ambos limpios. Esto no cierra el criterio de "tests de regresión
matemática" (sigue bloqueado esperando las series digitales de Facundo — son
tests distintos, en `tests/regression/`), pero confirma que la suite
`unit` existente corre reproduciblemente, cosa que nunca se había verificado
de punta a punta en este repo antes de esta pasada.

M1 no se cierra hasta que los criterios pendientes estén resueltos.
El desarrollo continúa hacia M2 en paralelo.

M2 — Etapa 2 operativa en staging
     M1 completo + distribuciones ajustando correctamente,
     tests de regresión matemática pasando contra tesis Facundo

M3 — API completa en staging
     M2 completo + todos los endpoints respondiendo,
     tests de integración pasando

M4 — CU-01 funcional en staging
     M3 completo + frontend React integrado,
     flujo completo de punta a punta verificado manualmente

M5 — CU-01 stable — primer merge a main
     M4 completo + tests e2e de CU-01 pasando,
     sin issues abiertos críticos

M6 — CU-02 stable en main
     M5 completo + flujo anónimo verificado

M7 — CU-03 stable en main
     M6 completo + integración con sistema de Carlos validada

M8 — V1.0
     M7 completo + tests de regresión todos verdes,
     desplegado en servidores UCC, documentación entregada

---

## Scope post-M5 — pruebas adicionales confirmadas por Carlos

Pruebas a incorporar en Etapa 1 después de M5:
- Independencia: Durbin-Watson, Ljung-Box
- Homogeneidad: Mann-Whitney, Mood
- Tendencia: Spearman
- Atípicos: Kn

Cada una entra en su módulo correspondiente en core/.
El output de Etapa1Result se extiende — afecta schemas/ y frontend.
Implementar como feature/pruebas-adicionales post-M5.