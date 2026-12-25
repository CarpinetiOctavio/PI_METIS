# METIS

METIS is a web application that helps an expert estimate, from past data, extreme events that may never have been recorded.

**Its engine is domain-agnostic.** It was designed for any natural variable that isn't symmetrical, such as rainfall, wind or river flow: [most values are moderate, and the few extreme ones are what matters](docs/octavio-carpineti/README.md#long-right-tail). From one value per year, it checks the data, fits [twelve probability distributions](docs/concepts.md#1-the-engine-and-its-two-stages) (curves that say how often to expect each value) and ranks them by how well they fit. The expert chooses one, and METIS estimates. It uses no AI, only published equations.

**Here it is applied to hydrology.** From a river's highest flow of each year, it estimates the flood expected, on average, once every hundred years: what a bridge has to withstand. That yearly series can be built from monthly or daily records, and [the year can start in any month](docs/decisiones/decision057.md), because wet seasons vary by region. Most equations come from a thesis, [without the spreadsheet](docs/concepts.md#2-the-reference-and-which-source-prevails) used for its calculations.

[Designed for teaching and research](docs/autoria-y-aportes-evidencia/README.md#project-proposal), it began as the capstone project of two Information Systems Engineering students at the Universidad Católica de Córdoba (UCC), Argentina.

![What METIS does, in three steps, on real data from one river station, Vado de Río Seco. Step 1, check the data: 24 bars, the highest daily average flow of each year from 1938-39 to 1961-62; most are between 40 and 160 cubic meters per second and the highest is 458. Of eight tests, six pass and two do not; METIS warns and goes on. Step 2, fit and rank: twelve curves, ordered from the closest to the data to the farthest. METIS ranks them and the expert chooses one, here the first. Step 3, estimate: the four best curves start together and keep separating past 25 years, in a zone marked as having no data. For the hundred-year flood, the one expected, on average, once in one hundred years, the chosen curve gives 657 cubic meters per second; the four go from 513 to 681.](docs/figures/what-metis-does.svg)

*The four best curves start together and keep separating where there are no data. The one chosen ranks first with a single parameter, which [counts in its favor](docs/octavio-carpineti/README.md#parsimony). With it, the thesis gives the same result; [in other cases it doesn't](#how-it-was-checked). Flows are daily averages, not peaks.*

## Who did what

- **Octavio Carpineti, March to 9 September 2026,** when he left on exchange: requirements (March–May); the initial infrastructure (May–July): repository structure, CI, a first version of the login, and arranging the server environment with the university's IT department; the statistical engine (May) and its audit against the thesis (June–July), with corrections until September.
- **Kevin Massholder, in this repository from 22 July to November 2026:** frontend and software quality (from July); later development of the requirements (August) and of the backend (from 31 July); and deployment (October–November). From 9 September, development was in his charge, up to v1. Earlier, from April to June, he built a separate prototype of the first stage.

Two documents go deeper:

- **[Shared document](docs/autoria-y-aportes.md):** who did what, with evidence, signed by both. On authorship, it takes precedence.
- **[Octavio's part](docs/octavio-carpineti/README.md):** [what he had to learn](docs/octavio-carpineti/README.md#a-new-domain) to build the engine, since hydrology was new to him, and how he checked the results without the original calculation.

## How it works

- **Stage 1 checks the data.** [Eight statistical tests](docs/concepts.md#1-the-engine-and-its-two-stages) look for problems, such as a trend or a value far from the rest. METIS can show each calculation, reports what they find and almost never stops.
- **Stage 2 fits, ranks and estimates.** It fits each distribution in two to four ways, measures how far each fit is from the data and puts the smallest error first.

Past the last recorded value, the data can't say which curve is right. [That is the expert's call](docs/octavio-carpineti/README.md#a-new-domain).

## How it was checked

Without the thesis's spreadsheet, METIS needed another way to be verifiable. The thesis publishes results for nine river stations: METIS's results were compared with them, and differences were [traced back](docs/concepts.md#3-reverse-engineering-and-verification) and [classified by cause](docs/concepts.md#4-the-four-causes).

![Two paths start from the same data and the same equations, both published in the thesis. The path of the thesis goes through a spreadsheet that was never received and ends in the published results. The other path goes through METIS and ends in the METIS results. The two results are compared.](docs/octavio-carpineti/figure-1-two-paths.svg)

*Same data and equations, two paths: only the results can be compared.*

Not everything matches. At [one station](docs/auditoria/regresion/regresion-e2e-coreEstadistico/est_03-e2e.md), the hundred-year flood differs by 54%. The [probable cause](docs/auditoria/hallazgos/hallazgo-ut-planilla-causa-c.md), found by Kevin with Claude, is an error in the spreadsheet. It is a reconstruction: the spreadsheet was not kept. The checks also found errors in METIS: one, [a wrong average](docs/octavio-carpineti/README.md#the-one-that-got-past-me), stayed until September.

Kevin, with Claude Code, also [compared METIS with R and SciPy](docs/auditoria/comparacion-herramientas/README.md) on five of the distributions. With the same formula, they match. Otherwise, the hundred-year flood differs by [up to 1.5%](docs/auditoria/comparacion-herramientas/resultados/comparacion_scipy_mle.csv), because METIS keeps the thesis's formulas.

## The product

Kevin [deployed v1 on the UCC intranet](docs/decisiones/decision083.md), so there is no public demo. Running an analysis needs no account; the history and the PDF report need a `@ucc.edu.ar` one.

<img src="docs/figures/design-event.png" width="600" alt="Screenshot of the Evento de diseño (design event) panel in METIS, in Spanish, for the Vado de Río Seco series. The chosen distribution is exponencial_beta, fitted by moments. For a return period of 100 years, the design value shown is 656,62052, that is, 657 cubic meters per second. Below, the fit chart: 24 dots, one per year, and the fitted distribution, a straight line because the horizontal axis is logarithmic. The line passes close to the dots, the highest near 25 years, and continues to 100 years.">

*The same case in METIS, on a local instance: 657 m³/s for a hundred years. The axis scale makes the curve straight.*

On every push to `staging` and `main`, [the CI](.github/workflows/ci.yml) runs the tests and [deploys everything from scratch](scripts/deploy-local.sh) in a temporary environment. Passing tests don't prove that a result is correct.

## Limits

- METIS gives a single value for each event, [without a confidence band](docs/calidad/trazabilidad.md): that was left out of v1's scope.
- The engine has been compared with the thesis only on river flows, and the comparison [doesn't run automatically](docs/octavio-carpineti/README.md#what-i-would-do-differently).
- Some differences [still have no known cause](docs/auditoria/fases/fase1-unitarias.md#312-gve-general-de-valores-extremos).
- The thesis has a thirteenth distribution, [left out of v1](docs/decisiones/decision074.md) until its equations are checked against another source.
- The interface and most project records are in Spanish.

## What to read next

1. [Octavio's part](docs/octavio-carpineti/README.md), in five cases.
2. [Concepts](docs/concepts.md): each idea, explained once.
3. [Shared document](docs/autoria-y-aportes.md).

The [audit](docs/auditoria) and the [decisions](docs/decisiones) are an archive to consult. AI was used to build and check METIS, as the [signed declaration](docs/autoria-y-aportes.md#part-7--use-of-ai) details.
