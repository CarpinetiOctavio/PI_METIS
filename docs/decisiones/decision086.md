# DECISIÓN 086: tres ecuaciones de GVE se corrigen y Log-Pearson III indirecto queda como limitación de la v1

**Fecha:** 27 de diciembre de 2026
**Estado:** Aplicada (backend) en GVE. Log-Pearson III: sin cambios, espera a los directores y queda para la v2.
**Decide:** Octavio.
**Origen:** una simulación de Claude Code no recuperó los parámetros en GVE por Momentos. Claude Chat encontró la
causa en IV-205, y después IV-203. Claude Code, en una consulta que no incluía ese diagnóstico, llegó a las dos y
encontró además IV-229 y Log-Pearson III. Chat reprodujo las cuatro.

### Problema

El código copia bien las cuatro ecuaciones (tesis, pp. 78, 80 y 82, sobre la página rasterizada). Lo que falla es lo
impreso: no cumple la distribución que la propia tesis define en IV-201 e IV-246. Comparar con la tesis no alcanzaba
para verlo; lo mostró probar cada método con datos de parámetros conocidos.

| Ecuación | Impreso | Qué pasa | En METIS desde ahora |
|---|---|---|---|
| IV-205, GVE Momentos | Â = x̄ + B̂·E[y] | Solo vale si β̂ > 0. Si β̂ < 0, ν̂ queda corrido en 2·B̂·E[y] | x̄ − B̂·E[y] si β̂ < 0 |
| IV-203, GVE Momentos | − 0,023314·g³ | En g = 1,1396, donde β es 0, da −0,067 | + 0,023314·g³ |
| IV-229, GVE MV | − 0,411923·β̂ | El paso de la iteración es malo: cuanto mayor es β̂, menos converge | + 0,411923·β̂ |
| IV-255/256, Log-Pearson III indirecto | α̂ = Sy/√β̂, con β̂ = 4/gy² | El cuadrado pierde el signo de gy. Si gy < 0, la cola queda del lado contrario | Igual que lo impreso |

### Por qué GVE se corrige ahora

- **Sale de la propia distribución.** Con IV-205 corregida, la media de la curva ajustada es la de la serie. En est_06
  era 43.807 contra 44,18.
- **IV-203 tiene además respaldo publicado.** Raynal (2013), *Moment estimators of the GEV distribution for the minima*,
  Applied Water Science 3, 13-18, da el mismo polinomio con + en g³. Se vio en el extracto de un buscador, no en el
  artículo completo, y sus coeficientes difieren apenas (0,024414 en g³). También imprime "−" en g⁵, como la tesis: ese
  signo no se toca, aunque con "+" se ajustaría mejor para g < −2. Entre −2 y 1,14 el error de β baja de 0,39 a 0,022.
- **IV-229 no cambia ninguna solución.** La solución la fijan IV-219 a IV-221; IV-229 solo define el paso. Los otros
  cinco polinomios (IV-225 a IV-230) aproximan la inversa de la información de Fisher, y este, solo con "+".
- **No se pierde ninguna coincidencia con la tesis en las ocho estaciones que METIS analiza.** Lo publicado para GVE por
  Momentos no sale ni de lo impreso ni de lo corregido, salvo el β de est_02, que usa IV-204 y no cambia.

### Por qué Log-Pearson III no se cambia

La tesis publica α > 0 en las siete estaciones con gy < 0 (todas menos est_02 y est_06), y elige ese modelo en est_03 y
est_04. METIS reproduce lo que la tesis hace. Corregirlo es apartarse de ella y mover primeros puestos: en est_03 la
crecida de cien años bajaría de 646 a unos 294 y el modelo, del 1.º al 8.º puesto; en est_05, de 1269 a unos 254 y
subiría del 12.º al 1.º. Es una decisión de los directores: la pregunta está al final de
[`pendientes-facundo.md`](../auditoria/pendientes/pendientes-facundo.md) y el trabajo, en
[`pendientes-tecnicos.md`](../pendientes-tecnicos.md).

**Limitación reconocida de la v1:** con gy < 0, Log-Pearson III por el método indirecto exagera los eventos extremos, y
puede salir primero en el ranking.

### Efecto en las nueve estaciones

GVE por Momentos, crecida de cien años antes → después: est_01 494,7 → 485,2; est_02 2745,2 → 508,9; est_03 858,4 →
345,7; est_04 375,2 → 92,1; est_05 874,3 → 202,5; est_06 43.894 → 131,6; est_07 4427,8 → 138,8; est_08 12.640 → 424,6;
est_09 40,6 → 41,2.

En el ranking solo cambia est_06: GVE pasa del 9.º al 8.º puesto y entra por Momentos. Ningún primer puesto cambia. Por
MV, las ocho que convergían dan lo mismo y est_09 (n = 7, bajo el mínimo de METIS) ahora converge; la tesis la da como
no convergente.

### Pruebas

`tests/unit/core/etapa2/distributions/test_gve.py`: los tres métodos recuperan β y la crecida de cien años (2 %) con
nueve valores de β, contra `scipy.stats.genextreme`; y Momentos conserva la media y el desvío de la serie. Con el código
anterior fallan 9 de esos 31 casos. `test_gve_momentos_parametros_serie_facundo` fijaba como esperados los valores del
propio motor: ahora tiene los de un cálculo hecho fuera de él.

### Qué no se verificó

- La fuente que usó la tesis. No se afirma dónde está el error de copia, ni que sea de la tesis.
- IV-204 se aparta de la relación exacta con asimetrías muy altas (0,017 en g = 5; 0,27 en g = 8). No se toca.
- Las dos sesiones son del mismo modelo. Lo que las respalda es la deducción y `scipy`, no que coincidan.

### Registros anteriores

No se reescriben. Las fichas de las estaciones, la consolidación de la fase 4 y `metis_parametros.csv` muestran los
valores de GVE por Momentos previos a esta decisión. Donde dicen "β degenerado" o "sin bugs de fórmula", se leen con esta.

### Relación con otras decisiones

- **DECISIÓN 014** — GVE MV: el ν enorme que atribuye a una asimetría grande venía de IV-205.
- **DECISIONES 068 y 069** — mismo tipo de caso: una ecuación impresa que no reproduce lo que define.
