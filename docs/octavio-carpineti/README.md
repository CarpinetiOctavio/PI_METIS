# How I checked METIS without the original calculation

Octavio Carpineti's part of the project

How do you know a result is right when you don't have the original calculation? My answer: when something doesn't match, find out whether the error is mine, the reference's or unknowable, and write it down.

METIS estimates extreme events, such as the flood that happens, on average, once every hundred years. Designed for hydrology classes and research, it is my first software for real users; one of my advisors already uses it and [has asked for changes](../decisiones/decision076.md). My teammate Kevin deployed it. Hydrology was new to me, and I started from a thesis, not a system.

The [shared document](../autoria-y-aportes.md) establishes who did what, with its evidence, and takes precedence. This one comes from it and develops my part: how I reasoned it, in five cases. The same question, in another project: [Data Warehouse](https://github.com/CarpinetiOctavio/stress-dw). Linked project records are mostly in Spanish.

## Concepts

**[The engine.](../concepts.md#1-the-engine-and-its-two-stages)** It has two stages. The first checks whether the data meet the conditions for analysis and warns about what it finds. The second fits probability distributions and ranks them by how close they come to the data. It uses no AI, only mathematical and statistical equations, and it can show the calculation behind each test.

**[The reference.](../concepts.md#2-the-reference-and-which-source-prevails)** The thesis publishes the equations and the results for nine gauging stations, not the calculation. When the two didn't match, there was no single rule: sometimes I followed the equation, sometimes the result.

**[Reverse engineering and verification.](../concepts.md#3-reverse-engineering-and-verification)** Reverse engineering is working out how a result was reached without having the calculation: the thesis spreadsheet was never received. METIS was built from the equations; this was to verify it. Faced with a difference, I first had to rule out my own error, then try to work out, from the published numbers, how they had been calculated. If I couldn't, I wrote that down.

**[How I used AI.](../concepts.md#5-how-ai-was-used)** Through [two routes](../autoria-y-aportes.md#part-7--use-of-ai): Claude Chat recalculated separately; Claude Code wrote the code and ran the real engine. Both are from the same model family, so their agreement was not enough.

**How I reviewed the code.** I followed each calculation through the functions and checked that each one received the right parameter. For the equations I used our transcription of the thesis, checked beforehand with Claude. As the engine grew, I could no longer trace all of it, so I relied on the results. That had a cost: a mistake in the transcription could get past my review. Comparing with the thesis's results exposed [two](../decisiones/decision014.md) [such mistakes](../decisiones/decision015.md).

![Two paths start from the same data and the same equations, both published in the thesis. The path of the thesis goes through a spreadsheet that was never received and ends in the published results. The other path goes through METIS and ends in the METIS results. The two results are compared.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-1-two-paths.svg)

## A new domain

I study information systems engineering; hydrology was completely new to me. In April, on my own initiative and with Claude, I wrote [a document](../autoria-y-aportes-evidencia/README.md#theoretical-understanding) to understand the thesis and speak my advisors' language.

<a name="long-right-tail"></a>What made it click was [the long right tail](../autoria-y-aportes-evidencia/entendimiento-teorico-v3_2026-04-12.pdf). People's heights are symmetrical: far above the average is as rare as far below. A river's yearly maximum isn't: it can't go below zero, but has no clear ceiling. Most years are moderate; the few extreme ones are what a bridge has to withstand. Many classical methods assume a normal distribution, which is symmetrical, so they fall short exactly there. In [one series](../auditoria/regresion/regresion-pipeline/est_02_vado_rio_seco_rioBarrancas-pipeline.md), the highest daily average in 24 years was 458 m³/s; a normal distribution expects that less than once in 500.

![Two curves side by side. Left, people's heights, an illustrative curve: symmetrical around 175 centimeters, so 165 and 185 are equally rare. Right, the highest daily average flow of each year in a river, 24 real years at Vado de Río Seco, one dot per year: most years are between 40 and 160 cubic meters per second, a few are above 240 and the highest is 458. The curve, one of the four METIS ranks highest, starts at zero, peaks early and stretches to the right in a long tail. Past 458 there are no data, and that is where design events live: the hundred-year event is between 513 and 681, depending on which of the four is chosen.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-5-long-right-tail.svg)

That explained the engine to me. Where there are data, the curves stay closer together; past the last point, they keep separating. In that series, METIS's four best-ranked distributions put the hundred-year event between 513 and 681. The data can't settle which is right, so the expert decides.

<a name="parsimony"></a>The other click was parsimony. One of my advisors showed it to me with two points and four curves. A good fit isn't enough, because the answer is needed where there are no data: a curve with more parameters can follow the points closely, noise included, and go anywhere past the last one. Data science calls it [overfitting](https://github.com/CarpinetiOctavio/stress-dw/blob/main/docs/concept-transfers/overfitting.md).

![Four curves pass exactly through the same two points: a straight line, with 2 parameters, a quadratic, with 3, a cubic, with 4, and a degree 5 polynomial, with 6. All four have zero error on the data. Past the last point, where there are no data, they separate, and at the right edge, the more parameters, the further from the straight line.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-6-same-two-points.svg)

The thesis's error measure, which METIS uses, [charges for each extra parameter](../../backend/metis/core/etapa2/eea.py#L22). In the river series, the curve ranked first has only one. I later applied [the same idea](https://github.com/CarpinetiOctavio/stress-dw/blob/main/docs/concept-transfers/parsimony.md) where there are no curves: to a rule in my Data Warehouse that grew with every gap it closed.

Neither idea is only about hydrology: the domain changes, the mathematics doesn't. In April, [the project proposal](../autoria-y-aportes-evidencia/README.md#project-proposal) described domain-agnostic software. So far I have compared it only on river flows.

## Asking

Three tests check whether the data in a series share the same origin, and one of my advisors had already defined the main one. Still open was what to do if it rejected the series and the others passed it. I brought [the query](../autoria-y-aportes-evidencia/tn-reunion-21-04.pdf) with the effect of each answer already written. I wanted a hierarchy covering every edge case I could foresee. Today it is [a rule in the code](../../backend/metis/core/etapa1/homogeneity.py#L256-L266): if the main test rejects, the warning is critical; if the others do, it is normal. I built the structure; he set the weight. Over the months, my queries went from open-ended to closed-ended and, when possible, to Yes or No.

## No longer comparing the engine with itself

**My mistake.** In May I had Claude write tests with a series from one of my advisors. Most expected values were the engine's own results, and I let them stay.

In July, [17 of those tests](../auditoria/fases/fase3-testing.md) were failing. In 16 the test was wrong: 13 still used the skewness formula the engine had in May, corrected in June. The other was left unresolved: it pointed to a wrongly transcribed equation in the engine. I [corrected it in September](../decisiones/decision068.md), but the method still doesn't recover the parameter, and that distribution was left out of v1.

I had noticed earlier: for most distributions I had the series, but no results to compare with. In June Claude gave the go-ahead to commit, and I insisted on comparing with the thesis first. I [compared](../auditoria/regresion) the first station in June and all nine in July, and [the four causes below](#classifying-each-difference) came out of that. It was needed: in one method, [the test expected](../auditoria/fases/fase3-testing.md) a hundred-year value of 188; with the thesis's equation, it is 95. [The comparison exposed it](../decisiones/decision015.md). [Gemini had miscopied values](../autoria-y-aportes.md#part-7--use-of-ai) from the tables, so I verified them one by one.

**What I learned.** That the engine returns a result only proves that it can return one, not that it is correct.

## The parts right, the whole wrong

**My mistake.** I gave Student's t-test, which compares the two halves of a series, a split meant for another test: the function was right, what it received was not.

In [a 24-year series](../auditoria/fases/fase2-cableado.md), halves gave −1.76 and the series passed, as in the thesis; 14 years against 7 gave −3.24, and it failed. In June I had recorded this test as matching the thesis: the function had been checked on its own, not inside the full run.

I detected it by understanding which split each test needs, not by comparing. I corrected it and reviewed how the parts connected.

**What I learned.** Verifying each part does not verify the whole.

![The same 24-year series of yearly maximum flow, split two ways. Top: the split the test needs, 12 years and 12 years, with means of 104 and 182 cubic meters per second. The test gives minus 1.76 and passes, as in the thesis. Bottom: the split the code passed, 14 years against 7, with 3 years unused and means of 96 and 244. The test gives minus 3.24 and fails.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-2-one-series-two-splits.svg)

## Classifying each difference

I ruled out transcription errors, checked that the engine followed the thesis's steps and made the value of each variable visible, to know whether the difference appeared before or after the calculation. That gave [four causes](../concepts.md#4-the-four-causes).

A: the parameters already arrive different, because of how skewness is calculated. B: the method tries and corrects, and reached another solution. C: same parameters, different result, no known cause. D: one of the above, large enough to change the order the expert sees. Whatever fit none was recorded as acknowledged, with no known cause.

C had to be the last option. More than once the AI concluded that the thesis was wrong and I asked it to prove it. One of those times, [what changed was METIS](../decisiones/decision011.md).

At [one station](../auditoria/regresion/regresion-e2e-coreEstadistico/est_03-e2e.md), the hundred-year event differed by 54%. With the thesis's parameters it only dropped to 51%: almost all of it was C. In July I [closed it without choosing](../auditoria/regresion/regresion-e2e-coreEstadistico/consolidacion-e2e.md) between an error in METIS and one in the spreadsheet. In October Kevin, with Claude, [found the explanation](../auditoria/hallazgos/hallazgo-ut-planilla-causa-c.md): an error in the spreadsheet. It is a reconstruction: the spreadsheet was not kept.

![A decision tree for a difference from the thesis. Is it an error in METIS? If yes, fix METIS. If no: do the parameters match? If yes, cause C, no known cause. If no: does skewness explain it? If yes, cause A, the parameters arrive different. If no: does the method try and correct? If yes, cause B, it reached another solution. If no, it is acknowledged, with no known cause. Cause D is marked apart, over C, A and B: any of them, so large that it changes the order the expert sees.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-3-four-causes.svg)

## The one that got past me

**My mistake.** In one method, the code used one average where the equation calls for another. One parameter was between 18% and 71% below the thesis's at all nine stations. I [recorded it](../auditoria/fases/fase1-unitarias.md) as a question about the thesis: the easy excuse. Both Claude sessions had passed it, and I gave that too much weight.

In September, Claude Chat tested the method on data with known parameters, and it didn't recover them. I corrected the averages and stopped using an equation that, as printed, does not give the thesis's values. The difference dropped below 0.5%. But that was not enough: the method still doesn't recover known parameters. METIS returns "not applicable": its second parameter comes out negative, as in the thesis (though with a different value), which makes [the distribution invalid](../decisiones/decision069.md). The ranking of distributions did not change.

**What I learned.** Checking my own work first was already my rule, and it wasn't enough. Today, before saying the reference is wrong, I try to knock down my own hypothesis: I test my calculation on a case whose result I already know, and look for what else could explain the difference. The same goes for AI: two sessions agreeing isn't proof. In my next project, I [fixed the criteria before seeing the results](https://github.com/CarpinetiOctavio/stress-dw/blob/main/docs/explainers/how-it-was-evaluated.md) and tested their wording on fresh sessions, against an answer key.

![One parameter at nine stations. Before the correction it was between 18% and 71% below the value in the thesis: station 1, 0.299 against 0.79, station 2, 0.343 against 0.80, station 3, 0.246 against 0.84, station 4, 0.322 against 0.80, station 5, 0.238 against 0.82, station 6, 0.402 against 0.78, station 7, 0.443 against 0.76, station 8, 0.433 against 0.76, station 9, 0.581 against 0.71. After the correction it is within 0.5% of the thesis at all nine.](https://cdn.jsdelivr.net/gh/CarpinetiOctavio/PI_METIS@95fc77b04380849927799298e5dc7d8e7cd9bd8a/docs/octavio-carpineti/figure-4-nine-stations.svg)

## What I would do differently

I would automate the comparison with the nine stations: it is documented, but doesn't run automatically on every change. I kept those tests waiting for the original spreadsheet, when the published results, transcribed by July, were enough. A version based on them is planned for v2. I would also test every estimation method on data with known parameters from the start. That kind of test exposed the wrong average in September and, in December, four equations that, as printed, fail in part of their range. [Three are corrected and one is a known limit of v1](../decisiones/decision086.md). I would make smaller commits: [the one on 18 July](https://github.com/CarpinetiOctavio/PI_METIS/commit/5e9edaf6a51a5cfe4a9f87d027b83f8c5eada394) touched 138 files and bundled a month of work.

## Where the detail is

[Concepts](../concepts.md), [audit by phase and by station](../auditoria), [decisions](../decisiones) and, for authorship, the [shared document](../autoria-y-aportes.md). What has no link is my word; part of it comes from chats with Claude that are not public.

The thesis: Facundo Matías Ganancias Martínez, *Evaluación de Metodologías de Regionalización Hidrológica: Aplicación a los Caudales Máximos de Cuencas Representativas de la Región Sur-Oeste de la Provincia de Córdoba*, 2010.
