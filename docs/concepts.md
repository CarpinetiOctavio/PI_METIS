# METIS: shared concepts

The ideas the other documents refer to, each explained once. Linked project records are mostly in Spanish.

## 1. The engine and its two stages

METIS works on a series with one value per year, such as the year's highest river flow, given directly or built from monthly or daily data, and estimates how large an event to expect, on average, once every so many years.

**Stage 1 checks the data.** Eight statistical tests look at independence, homogeneity (do all the values share the same origin?), trend and outliers. A rejection is reported, in most cases as a warning, critical or normal, and the analysis goes on. Only three problems in the data stop it: fewer than 10 values, [dates out of order](decisiones/decision030.md), or a time step it doesn't recognize, such as weekly data.

**Stage 2 fits and ranks.** It fits twelve probability distributions, each with two to four estimation methods, measures how far each fit is from the data and ranks them from the smallest error. The expert chooses one, and METIS estimates the events from it. The thesis has a thirteenth distribution, [left out of v1](decisiones/decision074.md).

The engine uses no AI. It applies published equations ([Stage 1](../.claude/rules/core/formulas-etapa1.md), [Stage 2](../.claude/rules/core/formulas-etapa2.md)), and for each Stage 1 test METIS can show the calculation. It was designed for any natural variable that isn't symmetrical, but it has been compared with the thesis only on river flows.

## 2. The reference and which source prevails

The reference is a 2010 thesis ([full citation](octavio-carpineti/README.md#where-the-detail-is)). It publishes the equations and, for nine gauging stations, the series (each year's highest daily average flow, not the peak) and the results, but not the calculation.

**Which spreadsheet.** Several appear in the records, and they are not the same:

- **The thesis spreadsheet**, used for its calculations. It was requested twice and [never received](autoria-y-aportes.md#part-2--reading-guide). When the README and Octavio's part say "the spreadsheet", they mean this one.
- **Received from one of the advisors, from other calculations.** One has the series that [the engine's tests](../backend/tests/unit/core/conftest.py) use; others, from another station, informed [two](decisiones/decision016.md) [decisions](decisiones/decision017.md).
- **Transcriptions**, by Octavio, of [the series and results the thesis publishes](autoria-y-aportes-evidencia/README.md#transcription-of-the-hydrometric-information).
- **An example of the Stage 2 outputs**, by Octavio [with Claude](autoria-y-aportes.md#theoretical-understanding--0804--16042026), made before the engine.
- **A sheet with native formulas**, by Kevin with Claude Code, for [the comparison with other tools](auditoria/comparacion-herramientas/README.md). There, "Planilla" means the published values, not the file.

The comparison has three limits:

- The thesis covers five of the eight Stage 1 tests. The trend and outlier tests come from other published sources, so they have no published station results to compare with.
- One station has 7 values, below the minimum of 10, so METIS stops. Its calculations were [verified outside the normal flow](auditoria/regresion/regresion-e2e-coreEstadistico/est_09-e2e.md).
- For one method, the three-parameter Gamma by probability-weighted moments, the thesis publishes results but [not the equations](auditoria/fases/fase1-unitarias.md). METIS leaves it out instead of inventing them.

When equations and results didn't match, there was no single rule. For skewness, METIS follows [the equation](decisiones/decision013.md), although the published values match another version of it. For the degrees of freedom of one homogeneity test, it follows [the results](decisiones/decision011.md), which the written equation doesn't give. Between written sources, the thesis came before the other spreadsheets received.

## 3. Reverse engineering and verification

Reverse engineering is working out how a result was reached without having the calculation. The thesis spreadsheet was never received, so a difference above the tolerance (section 4) was traced back from the published numbers. The order varied, and not every case needed all of these steps:

- **Find where it starts.** Compare in order, [from the data to the results](auditoria/regresion/README.md): data, parameters, fit error, estimated events.
- **Rule out an error in METIS.** It can be in the transcription of an equation, in [how the parts connect](auditoria/fases/fase2-cableado.md) or in the numerical search.
- **Isolate the cause.** Run METIS with [the parameters of the thesis](auditoria/regresion/regresion-e2e-coreEstadistico/est_03-e2e.md). If the difference stays, it doesn't come from them.
- **Question the reference too.** A published value can be the wrong one: in [one case](auditoria/pendientes/pendientes-facundo.md), one of the advisors confirmed it.
- **Propose how the number was calculated**, and test the proposal on other stations.
- **If nothing reproduces it, record it as open** and ask the advisors.

**An example.** One homogeneity test uses the last 30% of the series, and the thesis doesn't say how to round. With 24 years, 7.2 becomes 7 whether you round down or to the nearest. With 36 years, 10.8 separates the two rules: rounding down gives −0.159 and rounding to the nearest gives −0.237, the published value. Rounding to the nearest reproduces seven of the eight stations that can be compared. In the other one, with 39 years, 11.7 should give 12, but only 13 reproduces the published value. The exception was recorded. In October one of the advisors answered that the choice makes no difference and to keep rounding down. Kevin decided to [keep METIS's rule](decisiones/decision011.md), because it reproduces published values that rounding down doesn't.

A match is evidence, not proof: it shows one way to reach the number, not that it was reached that way.

## 4. The four causes

A, B and C say where a difference from the thesis comes from. D marks how much it matters, and a fifth label covers what none of them explains. A difference counts when it exceeds [the tolerance](auditoria/regresion/README.md): 1% for parameters, fit error and estimated events.

- **A. The parameters already arrive different**, because of how skewness is calculated (section 2). A smaller error here is a consequence of the arithmetic, not a better fit.
- **B. The method tries and corrects, and reached another solution.** It applies only to methods that work that way, when no known cause explains the difference.
- **C. Same parameters, different result, no known cause.**
- **D. One of the above, so large that it changes the order the expert sees.** It is not another origin: it [measures the consequence](auditoria/fases/fase2-cableado.md).
- **Acknowledged, no known cause.** Different parameters in a method that doesn't try and correct, not explained by any version of the skewness. It happens, for example, with [two methods of one distribution](auditoria/fases/fase1-unitarias.md).

**How they changed.** In [the first version](https://github.com/CarpinetiOctavio/PI_METIS/blob/b0b91960a9bfdee481b40de856772e8c8f9622e6/.claude/rules/regression/README.md?plain=1#L106-L115), of 18 June, B said that METIS had found a better solution, and C, that the thesis had used a different approximation. Neither was proven. In [the version of 18 July](https://github.com/CarpinetiOctavio/PI_METIS/blob/5e9edaf6a51a5cfe4a9f87d027b83f8c5eada394/docs/auditoria/regresion/README.md?plain=1#L168-L193), B says a different solution and C, unknown origin. D was added that month.

**How they ended.** In October, B was explained by how the thesis looked for those solutions: [with a solver or by hand](auditoria/pendientes/pendientes-facundo.md). For C, Kevin, with Claude, found that the published events of the six models checked are reproduced to within 0.4% if the spreadsheet used a probability F where the equation asks for 1 − F. It is [a reconstruction](auditoria/hallazgos/hallazgo-ut-planilla-causa-c.md): the spreadsheet was not kept.

## 5. How AI was used

AI is not in the engine; it was used to build and verify it. Who used what is in [the signed declaration](autoria-y-aportes.md#part-7--use-of-ai).

In Phases 2 to 4 of [the audit](auditoria/fases), verification had two routes. Claude Chat recalculated from the equations of the thesis, without access to the repository. Claude Code ran the real engine. The rule was to accept a finding only when both agreed; the records note exceptions. Octavio tried to get each one's position before sharing the other's, so that neither would bias the other. Agreement was the minimum, not the decision: he challenged both, and no fix was applied without his approval.

The limit is that both are from the same model family, so they can share an error. It happened: neither stopped [a wrong average](decisiones/decision069.md) that stayed in the engine until September. The difference was visible at all nine stations, but it was recorded as a question about the thesis. By Octavio's account, [what showed that the error was in METIS](octavio-carpineti/README.md#the-one-that-got-past-me) was another kind of test: data with known parameters, which the method had to recover. The correction brought one of the two parameters to within 0.5% of the thesis; the other still differs. The method still doesn't recover the known values, and METIS reports it as not applicable. That is why agreement between the two routes is not enough.
