# METIS

METIS is a web application that helps an expert estimate, from past data, extreme events that may never have been recorded.

**Its engine is domain-agnostic.** It was designed for any natural variable that isn't symmetrical, such as rainfall, wind or river flow: [most values are moderate, and the few extreme ones are what matters](docs/octavio-carpineti/README.md#long-right-tail). From one value per year, it checks the data, fits [twelve probability distributions](docs/concepts.md#1-the-engine-and-its-two-stages) (curves that say how often to expect each value) and ranks them by how well they fit. The expert chooses one, and METIS estimates. It uses no AI, only published equations.

**Here it is applied to hydrology.** From a river's highest flow of each year, it estimates the flood expected, on average, once every hundred years: what a bridge has to withstand. That series can be built from monthly or daily records, [starting the year in any month](docs/decisiones/decision057.md). Most equations come from a thesis, [without the spreadsheet](docs/concepts.md#2-the-reference-and-which-source-prevails) used for its calculations.

[Designed for teaching and research](docs/autoria-y-aportes-evidencia/README.md#project-proposal), it began as the capstone project of two Information Systems Engineering students at the Universidad Católica de Córdoba (UCC), Argentina, within a civil engineering research project; hydrology was new to both. In eight months they took it from the first conversations with their advisors to a v1 [deployed on the university's intranet](docs/decisiones/decision083.md): a Python engine and API, a React interface, a PostgreSQL database, user accounts and a PDF report.

![What METIS does, in three steps, on real data from one river station, Vado de Río Seco. Step 1, check the data: 24 bars, the highest daily average flow of each year from 1938-39 to 1961-62; most are between 40 and 160 cubic meters per second and the highest is 458. Of eight tests, six pass and two do not; METIS warns and goes on. Step 2, fit and rank: twelve curves, ordered from the closest to the data to the farthest. METIS ranks them and the expert chooses one, here the first. Step 3, estimate: the four best curves start together and keep separating past 25 years, in a zone marked as having no data. For the hundred-year flood, the one expected, on average, once in one hundred years, the chosen curve gives 657 cubic meters per second; the four go from 513 to 681.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/figures/what-metis-does.svg)

*The four best curves start together and keep separating where there are no data. The one chosen ranks first with a single parameter, which [counts in its favor](docs/octavio-carpineti/README.md#parsimony). With it, the thesis gives the same result; [in other cases it doesn't](#how-it-was-checked). Flows are daily averages, not peaks.*

## Who did what

Both authors worked on METIS as research assistants at UCC. Kevin graduated by presenting v1; Octavio will graduate by presenting v2.

- **Octavio Carpineti, on v1 from March to 9 September 2026,** when he left on exchange: requirements (March–May); the initial infrastructure (May–July): repository, database and API structure, CI, a first version of the login, and arranging the server environment with the university's IT department; the statistical engine (May) and its audit against the thesis (June–July), with corrections until September.
- **Kevin Massholder, in this repository from 22 July to November 2026:** frontend and software quality (from July); later development of the requirements (August) and of the backend (from 31 July); and deployment (October–November). From 9 September, development was in his charge, up to v1. Earlier, from April to June, he built a separate prototype of the first stage.

**How AI was used.** Each author decided what to build in his part, directed the work and reviewed the results; Claude wrote all the code and helped write the requirements, documents and this page ([signed declaration](docs/autoria-y-aportes.md#part-7--use-of-ai)). In the audit, Octavio mediated between [two Claude sessions](docs/concepts.md#5-how-ai-was-used), one on the theory and one on the code: he sought each view separately, challenged both and decided every fix. Their agreement wasn't proof: [some errors](docs/octavio-carpineti/README.md#what-i-would-do-differently) got past him and both sessions.

Two documents go deeper:

- **[Shared document](docs/autoria-y-aportes.md):** who did what, before and in the repository, with evidence and [lines per author](docs/autoria-y-aportes.md#part-6--figures): in v1, most of the engine's come from Octavio's commits. Signed by both, it takes precedence.
- **[Octavio's part](docs/octavio-carpineti/README.md):** the only individual one so far. It develops what commits don't explain: [what he had to learn](docs/octavio-carpineti/README.md#a-new-domain) to build the engine, his first software for real use, and how he checked it without the original calculation.

## How it works

- **Stage 1 checks the data.** [Eight statistical tests](docs/concepts.md#1-the-engine-and-its-two-stages) look for problems, such as a trend or a value far from the rest. METIS can show each calculation, reports what they find and almost never stops.
- **Stage 2 fits, ranks and estimates.** It fits each distribution in two to four ways, measures how far each fit is from the data and puts the smallest error first.

Past the last recorded value, the data can't say which curve is right: [the expert decides](docs/octavio-carpineti/README.md#a-new-domain).

## How it was checked

Without the thesis's spreadsheet, METIS needed another way to be verifiable. Passing tests weren't enough: in May, most expected values in the distribution tests were the engine's own. Octavio insisted on an outside reference before going on. The thesis publishes results for nine river stations: METIS's results were compared with them, and differences were [traced back](docs/concepts.md#3-reverse-engineering-and-verification) and [classified by cause](docs/concepts.md#4-the-four-causes).

![Two paths start from the same data and the same equations, both published in the thesis. The path of the thesis goes through a spreadsheet that was never received and ends in the published results. The other path goes through METIS and ends in the METIS results. The two results are compared.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-1-two-paths.svg)

Of the 15 hundred-year floods that [can be compared](docs/auditoria/comparacion-herramientas/README.md), eight match to within 0.1% and seven differ 6% to [54%](docs/auditoria/regresion/regresion-e2e-coreEstadistico/est_03-e2e.md). The [probable cause](docs/auditoria/hallazgos/hallazgo-ut-planilla-causa-c.md), found by Kevin with Claude, is an error in the spreadsheet, which was not kept: repeating it reproduces the six checked to within 0.4%.

The checks also found errors in METIS. Octavio caught one: Student's t-test was receiving [a split meant for another test](docs/octavio-carpineti/README.md#the-parts-right-the-whole-wrong). Another got past him: a method used [one average where its equation calls for another](docs/octavio-carpineti/README.md#the-one-that-got-past-me). It was recorded as a question about the thesis until September, when a test by Claude on a known answer exposed it. Octavio corrected it with Claude, and METIS now reports that method as not applicable, because it gives an invalid parameter, as in the thesis. No ranking changed.

Kevin, with Claude Code, [compared METIS with R and SciPy](docs/auditoria/comparacion-herramientas/README.md) on five of the distributions. With the same formula, they match. Otherwise, the hundred-year flood differs by [up to 1.5%](docs/auditoria/comparacion-herramientas/resultados/comparacion_scipy_mle.csv), because METIS keeps the thesis's formulas.

## The product

v1 runs on the UCC intranet, so there is no public demo. Only the history and PDF report need an account (`@ucc.edu.ar`).

<img src="https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/figures/design-event.png" width="600" alt="Screenshot of the Evento de diseño (design event) panel in METIS, in Spanish, for the Vado de Río Seco series. The chosen distribution is exponencial_beta, fitted by moments. For a return period of 100 years, the design value shown is 656,62052, that is, 657 cubic meters per second. Below, the fit chart: 24 dots, one per year, and the fitted distribution, a straight line because the horizontal axis is logarithmic. The line passes close to the dots, the highest near 25 years, and continues to 100 years.">

*The same case in METIS, on a local instance: 657 m³/s.*

On every push to `staging` and `main`, [the CI](.github/workflows/ci.yml) runs the tests and [deploys everything from scratch](scripts/deploy-local.sh). Passing tests don't prove a result correct.

## Limits

- METIS gives a single value for each event, [without a confidence band](docs/calidad/trazabilidad.md).
- The engine has been compared with the thesis only on river flows and on [five of its eight tests](docs/concepts.md#2-the-reference-and-which-source-prevails), and the comparison [doesn't run automatically](docs/octavio-carpineti/README.md#what-i-would-do-differently).
- Some differences [still have no known cause](docs/auditoria/fases/fase1-unitarias.md#312-gve-general-de-valores-extremos).
- One method, the indirect one of log-Pearson III, follows an equation of the thesis that loses a sign: at seven of the nine stations it overestimates large floods, and at one it ranks first. [The correction is planned for v2](docs/decisiones/decision086.md), once the advisors confirm it.
- The thesis has a thirteenth distribution, [left out of v1](docs/decisiones/decision074.md) until its equations are checked against another source.
- The interface and most project records are in Spanish.

## What to read next

[Concepts](docs/concepts.md) explains each idea once. The [audit](docs/auditoria) and [decisions](docs/decisiones) are an archive to consult.
