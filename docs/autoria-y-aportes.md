# METIS — Authorship and Contributions

## Part 1 — What this document is

This document records who made each piece of the METIS project, and on what evidence. It covers the work of Octavio Carpineti and Kevin Massholder in all project steps, from elicitation to later development, and both of them sign it (see Sign-off).

Each member presents his own capstone presentation documents (the Informe de Proyecto Integrador, IPI, and the defense); they are outside the scope of this document, except for the authorship of the IPI of v1 (see Part 8).

On authorship, this document is authoritative. It does not elaborate on the work: for each piece it gives only the reasoning needed to understand the roles.

METIS repository cut-off: `6612a0a` (staging, 17/11/2026). The repository of the Stage 1 prototype, `Kevinmass/METIS`, is cited by its tip, `1d31f63`.

Why it is needed: the git history records who made each commit, not the prior work that made it possible (elicitation, requirements, queries to the advisors, verification), and part of the work of both of them took place outside this repository.

## Part 2 — Reading guide

Each piece states who made it, with the minimum reasoning to understand each role. Below it, a field line gives the evidence (if the line does not include it), the base, the level and, if the piece is in the gray area, the link to its entry in the evidence annex. The detailed account of the work is in Octavio Carpineti's personal document. The level (REPO, DOC or DECL; see Attribution method note) states what the piece rests on; what appears in parentheses indicates which part rests on that level: for example, "DECL (AI)" is the declaration of the use of AI.

The pieces follow the order in which some made others possible: elicitation → requirements → architecture and infrastructure → engine → audit → escalation → later development. Each piece goes in the step that corresponds to its nature and, within each step, by its start date, with the two authors interleaved. A piece's range may extend into the time of later steps. Escalation and later development overlap from 22/07. The Theoretical Understanding is the bridge between elicitation and the Stage 2 requirements: the Requirements Manual v2.0 (29/04/2026) cites it as a source for the Stage 2 pipeline (RF-GEN-P-08) and for the "No converge" and "No aplicable" cases (RF-GEN-P-09). Phases 1 to 4 of the audit were not sequential: Phase 3 arose within Phase 2, and Phase 4 is block 8 of Phase 2, redefined on 14/07.

Dates are in DD/MM/YYYY format; those without a year are from 2026.

The spreadsheet with which Facundo Ganancias did the thesis calculations was never received; it was requested on 31/03 and on 29/06 (WhatsApp messages, cited and not published). The verification was done by reverse engineering against the text of the thesis. The thesis numbers 15 equations in chapter III (III-1 to III-15, Stage 1) and 263 in chapter IV (IV-1 to IV-263, Stage 2), with continuous numbering that includes proof steps (Octavio's count on the thesis PDF; DOC). As of 09/09/2026 (`f9b4d9c`), `formulas-etapa1.md`, `formulas-etapa2.md`, `docs/auditoria/` and `docs/decisiones/` reference 13 identifiers from chapter III and 244 from chapter IV, and all of them first appear in Octavio's commits; the only identifier that first appears in a commit by Kevin is III-10, and only in `6612a0a` (REPO). The count is by pattern: it does not distinguish equation from table (IV-1, IV-4), it undercounts abbreviated forms and ranges, and it excludes chapter VIII, whose 4 identifiers almost always follow "Figura". The bibliography used in addition to the thesis, which each piece names in its base, was also a source; its equations are not counted.

The `backend/tests/regression/` directory was created in `bdfe89d` (04/05/2026) for the "Tests de regresión contra el Excel de Facundo", which "dependen de que Facundo entregue series reales en formato digital" (`backend/tests/README.md:25-27`, same text in `f9b4d9c` and in `6612a0a`). At both cut-offs it contains only an empty `__init__.py`. These tests were Octavio Carpineti's task, conditional on receiving the spreadsheet with which Facundo Ganancias did the thesis calculations, which was never received; the joint work plan of 03/09/2026 records that condition (see Working agreement). On 22/10/2026 Facundo answered that he no longer keeps the thesis spreadsheets (recorded by Kevin Massholder in `pendientes-facundo.md`, `1914cec`): the condition can no longer be met, so these tests are not a pending task. The regression against the thesis was done as documented verification (see Regression with tolerances).

The Spanish names and quotations are those of the originals; the text uses the English name, except for repository paths and for quoted titles and source quotations, which it keeps as in the original.

| Original | English | Where it appears |
|---|---|---|
| Entendimiento Teórico | Theoretical Understanding | Reading guide; Theoretical Understanding |
| Manual de Requerimientos | Requirements Manual | Reading guide; Theoretical Understanding; Stage 1 statistical test hierarchy; Requirements document; Temporal aggregation to annual maxima |
| Consolidado | Consolidated Questions | Working agreement; DECISIONS 011–031; `pendientes-facundo.md`; Consolidated Questions v3 |
| planilla de outputs de Etapa 2 | Stage 2 outputs spreadsheet | Theoretical Understanding |
| Anteproyecto | Project Proposal | Attribution method note; Scope delimitation; Project Proposal; Cover pages with both names |
| Informe de Proyecto Integrador (IPI) | Capstone Project Report (IPI) | What this document is; IPI of v1 |
| "METIS - Informe Final de Grado" | "METIS - Final Degree Report" | IPI of v1 |
| Bloque A: Presentación, Diagnóstico y Objetivos; Bloque B: Marco Teórico | Block A: Presentation, Diagnosis and Objectives; Block B: Theoretical Framework | IPI of v1 |
| Ingeniería de Software V1.0, V2.0 | Software Engineering V1.0, V2.0 | DECISION 070; Requirements document |
| Arquitectura | Architecture | Architecture v1.0 and v2.0; Cover pages with both names |
| plan SMTP | SMTP plan | Authentication up to 09/09; Use of AI |
| "No converge" | "Does not converge" | Reading guide; Theoretical Understanding |
| "No aplicable" | "Not applicable" | Reading guide; Theoretical Understanding |
| "Figura" | "Figure" | Reading guide |
| "Tests de regresión contra el Excel de Facundo" | "Regression tests against Facundo's Excel" | Reading guide |
| "dependen de que Facundo entregue series reales en formato digital" | "depend on Facundo delivering real series in digital format" | Reading guide |
| "TN - Reuniones al 13/04" | "TN - Meetings up to 13/04" (TN: Toma de Notas, note-taking) | Elicitation with the advisors; Elicitation with Carlos from the prototype; DECISION 070 |
| "TN - Reunion 21/04" | "TN - Meeting 21/04" (TN: Toma de Notas, note-taking) | Elicitation with the advisors |
| "Procesos Hidrológicos y Modelos Probabilísticos" | "Hydrological Processes and Probabilistic Models" | Theoretical Understanding; as "the same appendix": Requirements document, Statistical engine, Phase 1 — fidelity to the thesis |
| "Lluvias de Diseño" | "Design Rainfall" | Theoretical Understanding |
| "Excel de outputs Etapa 2 — revisado por Facundo como orientación" | "Stage 2 outputs Excel — reviewed by Facundo as guidance" | Theoretical Understanding |
| "Contexto Autenticacion" | "Authentication Context" | Authentication up to 09/09 |
| "Serie (Sheet 1)" | "Series (Sheet 1)" | Transcription of the hydrometric information |
| "Respuestas del 22/10/2026" | "Responses of 22/10/2026" | Consolidated Questions v3 |
| "staging y main" | "staging and main" | Ruleset "staging y main" |
| `formulas-etapa1.md`, `formulas-etapa2.md` | Stage 1 formulas, Stage 2 formulas | Reading guide; Statistical engine |
| `docs/auditoria/` | audit | Reading guide |
| `docs/decisiones/` | DECISIONS log | Reading guide; DECISIONS 011–031; Ruleset "staging y main"; Intranet deployment; Figures |
| `regresion-pipeline/`, `regresion-unitaria/` | pipeline regression, unit regression | Transcription of the hydrometric information |
| `docs/auditoria/regresion/` | regression | Regression with tolerances; A/B/C/D cause framework; Phase 4 — end-to-end regression; Figures |
| `docs/auditoria/fases/` | phases | Phase 1 — fidelity to the thesis; Phase 2 — wiring and integration; Phase 3 — integrity of the Stage 2 test suite; Phase 4 — end-to-end regression |
| `fase1-unitarias.md` | phase 1, unit | Phase 1 — fidelity to the thesis; Figures |
| `fase2-cableado.md` | phase 2, wiring | Phase 2 — wiring and integration; Figures |
| `fase3-testing.md` | phase 3, testing | Phase 3 — integrity of the Stage 2 test suite; Figures |
| `fase4-e2e-coreEstadistico.md` | phase 4, end-to-end, statistical engine | Phase 4 — end-to-end regression; Figures |
| `regresion-e2e-coreEstadistico/` | end-to-end regression, statistical engine | Phase 4 — end-to-end regression |
| `pendientes-facundo.md` | log of queries to the advisors | Reading guide; `pendientes-facundo.md`; Consolidated Questions v3; Temporal aggregation to annual maxima; Comparison with other tools; Figures |
| `docs/auditoria/hallazgos/` | findings | Targeted audit of Stage 2 domain constraints; Figures |
| `restricciones-dominio-etapa2.md` | Stage 2 domain constraints | Targeted audit of Stage 2 domain constraints; Figures |
| `hallazgo-timestamps-desalineados.md` | finding: misaligned timestamps | Frontend and integration |
| `auditoria-formulas-latex.md` | audit of the (LaTeX) formulas | Explanation of the Stage 1 statistical tests |
| `hallazgo-gen-pareto-convenciones.md` | finding: Generalized Pareto conventions | Generalized Pareto in v1 |
| `docs/auditoria/comparacion-herramientas/` | comparison with other tools | Comparison with other tools |
| `hallazgo-ut-planilla-causa-c.md` | finding: U_T of the spreadsheet, cause C | Comparison with other tools |
| `consolidacion-e2e.md` | end-to-end consolidation | Comparison with other tools |
| `core/etapa1/` | Stage 1 code | Explanation of the Stage 1 statistical tests; Figures |
| `core/etapa2/` | Stage 2 code | Figures |

## Part 3 — Attribution method note

Levels. REPO: the piece rests on a commit or on a file:line; the commit is enough. DOC: a dated document outside the repository shows it; the document is enough. DECL: it rests only on the declaration of one of the signatories; it carries the other's sign-off, not to verify what is declared, but because it is a claim with no document behind it. A DECL is Octavio's unless the level gives Kevin as the declarant.

Roles. Each piece separates what each person did (detected, formulated, decided, recorded, implemented), including continuity: created by one person, with later development by another. A piece with split roles is not divided. The authorship of a commit is that of its author. Whoever formulates a question does not confirm the answer, and whoever provides the grounds for a decision does not make it.

Base. Each piece states the base on which it was built: an outside input, such as the thesis, SAMHIA in Kevin's prototype, an advisor's criterion or an IT document. A document by the same author is not a base. The rule is the same for both.

Granularity. How much the work is divided into pieces depends on how much git fails to show. Where git shows authorship well, the piece is coarse: one line and one link. Where git is silent or confusing (work prior to the repository, a transcription without a file of its own, a single commit that records work done earlier, such as `5e9edaf`), the piece is finer. The rule is the same for both, and it also separates Kevin's roles that git does not show: the elicitation with Carlos, the prototype in another repository, obtaining answers in person.

Joint. It is used only where both took part (Project Proposal; Scope delimitation). It is not the fallback when the evidence is weak: there, what applies is a DECL with the other's sign-off, or claiming less.

Gray area. A piece is in the gray area if its authorship is split among people or rests on a DECL that involves another person; each one links to its entry in the annex. Claude is not a person: the separation between what a member reasoned or decided and what the AI implemented does not create a gray area, because it is use of AI, established from the start. Continuity after a piece's range, if git shows it, does not split its authorship; outside git, each version belongs to whoever made it. The AI declaration is cross-cutting (see Use of AI).

Use of AI. In each line, the separation between what Octavio reasoned or decided and what the AI implemented is Octavio's declaration (DECL). Kevin declares his use of AI in Part 7.

Evidence outside the repository. It is cited by name and date, with the marker [link pending] until it has a link. Emails and WhatsApp messages are cited and not published.

## Part 4 — Division of work over time

### Working agreement — 22/07/2026 → 09/09/2026

The official division of work gave the backend and the core to Octavio Carpineti and the frontend to Kevin Massholder. Octavio worked in the repository until his departure for the exchange (09/09/2026). Kevin began implementing on 22/07/2026, when Octavio deemed the audit of the statistical engine closed (closure recorded on 18/07, `5e9edaf`), and worked on the backend from 31/07 (see Frontend and integration). Kevin's review of open items (02/09/2026) and Octavio's own were combined into a joint work plan (03/09/2026). It assigned Octavio backend work, the authentication work that did not depend on the UCC network, the IV-153 formula and the follow-up with the advisors; proposed assigning him backend tests and CI adjustments, including the regression tests against the thesis, conditional on receiving Facundo Ganancias's spreadsheet (see Reading guide); and assigned Kevin the frontend, governance and infrastructure. Before leaving, Octavio corrected IV-153 (`51bef0a`, 04/09/2026; DECISION 068). From 09/09, with Octavio on exchange, Kevin carried out other tasks of Octavio's batch: PDF export (`54b5d0b`), the fix of DECISION 038 (`a51a9a2`), the production-like configuration for CI and local deployment (`53dbb9c`), the development SMTP server (`54dd5f6`) and the removal of the CI tolerance for exit code 5 (`ae82d0f`). He also sent and followed up the Consolidated Questions v3, and completed backend reviews he had first passed to Octavio. From then on, development was in his charge, including the implementation of the advisors' answers to the Consolidated Questions v3.

Base: —. Level: REPO + DOC + DECL (official division and reviews: Kevin; end of the audit and joint plan: Octavio). Annex: [Working agreement](autoria-y-aportes-anexo.md#working-agreement).

## Part 5 — Pieces

### Elicitation

#### Elicitation with the advisors — 09/03 → 24/04/2026

Octavio Carpineti initiated the contact, formulated the queries, coordinated the meetings with Facundo Ganancias and recorded the answers; Kevin Massholder was present on 14/04. The questions of 26/03 to Carlos Catalini and Santiago Vietto and the formal queries of 21/04, whose answers Octavio noted down, were made with Claude. Without AI: "TN - Reuniones al 13/04" in full.

Evidence: "TN - Reuniones al 13/04" and "TN - Reunion 21/04" [link](autoria-y-aportes-evidencia/README.md#elicitation-with-the-advisors). Base: Carlos Catalini (projects, papers, division into blocks); Facundo Ganancias (content of the answers); Kevin Massholder (email of 25/03 and joint meeting of 27/03). Level: DOC + DECL (Facundo's presence on 27/03 and Kevin's on 14/04; AI). Annex: [Elicitation with the advisors](autoria-y-aportes-anexo.md#elicitation-with-the-advisors).

#### Theoretical Understanding — 08/04 → 16/04/2026

Theoretical Understanding (v1: 08/04; v3: 12/04 → 16/04) and Stage 2 outputs spreadsheet (12/04): Octavio Carpineti, with Claude, on his own, without being asked. Origin: understanding the thesis in order to know what to ask the advisors, and how. The Requirements Manual v2.0 (29/04/2026) cites the Theoretical Understanding as a source for the Stage 2 pipeline (RF-GEN-P-08) and for the "No converge" and "No aplicable" cases (RF-GEN-P-09), and cites the spreadsheet as "Excel de outputs Etapa 2 — revisado por Facundo como orientación" (RF-GEN-O-08 to O-10).

Evidence: .docx of v3 with editor history, all versions by Octavio (screenshot), and PDF of 12/04 [link](autoria-y-aportes-evidencia/README.md#theoretical-understanding). Base: Facundo Ganancias's thesis; appendix "Procesos Hidrológicos y Modelos Probabilísticos" (Caamaño Nelli and Colladon), in "Lluvias de Diseño", provided by Carlos Catalini; Carlos's request of 13/04 (Chow with a chart), in the final version. Level: DOC + DECL (on his own, and the origin; AI; the spreadsheet as the Manual's outputs Excel).

#### Stage 1 prototype, with its CI/CD — 10/04 → 02/06/2026

Stage 1 prototype: Kevin Massholder, on the `main` branch of `Kevinmass/METIS` (`979e007` → `1d31f63`). Kevin's prototype had its own pipeline, made by Kevin, in `Kevinmass/METIS`.

Evidence of the CI: `.github/workflows/ci.yml` (`a96ae6e`, 10/04/2026). Base: `SAMHIA_EST_v16.R`, sent by Carlos Catalini by email on 06/04/2026 in response to a request from Octavio Carpineti of 03/04, and incorporated into Kevin's repository on 15/04/2026 (`9271f9e`). Level: REPO + DOC.

#### Elicitation with Carlos from the prototype — 13/04 → 30/04/2026

Kevin Massholder obtained Carlos Catalini's requests of 13/04 (hydrological year versus calendar year; interval input), gave notice of the raster, and requested the real dataset (20/04) and the sources of the SAMHIA statistical tests that are not in the thesis (30/04). Octavio Carpineti recorded the requests of 13/04 in his notes.

Evidence: emails of 20/04 and 30/04 (cited, not published); "TN - Reuniones al 13/04" [link](autoria-y-aportes-evidencia/README.md#elicitation-with-carlos-from-the-prototype). Base: Carlos Catalini. Level: DOC + DECL (origin of the requests of 13/04). Annex: [Elicitation with Carlos from the prototype](autoria-y-aportes-anexo.md#elicitation-with-carlos-from-the-prototype).

#### DECISION 070 — 14/04/2026

5% criterion for the EEA (error estándar de ajuste, standard error of fit; thesis equation IV-263), put forward by Facundo Ganancias at the meeting of 14/04/2026, coordinated and recorded by Octavio Carpineti.

Evidence: live notes of 14/04 in the Software Engineering V1.0 draft (version of 14/04, 19:19), transferred to "TN - Reuniones al 13/04", section of 14/04, on 15/04 (version of 13:31) [link](autoria-y-aportes-evidencia/README.md#decision-070). Base: —. Level: DOC. Annex: [DECISION 070](autoria-y-aportes-anexo.md#decision-070).

### Requirements

#### Stage 1 statistical test hierarchy — 07/04 → 10/05/2026

Stage 1 statistical test hierarchy: built by Octavio Carpineti from edge cases ("what happens if the statistical tests do not agree?"), formulated as queries with stated options and impact (questionnaire of 21/04/2026). The weights (Cramer and Anderson as the main statistical tests, and their rejection as a critical warning) were defined by Facundo Ganancias (meetings of 07/04 and 21/04/2026). Recorded in the Requirements Manual v2.0, of 29/04/2026 (RF-GEN-P-03 and RF-GEN-P-06), and versioned in `constraints.md` (`6d2df20`, 05/05/2026) and `statistical-pipeline.md` (`8eb8ed3`, 10/05/2026); implemented in the verdict logic (`db67490`, 05/05/2026). The queries of 21/04 were formulated with Claude, and the implementation (`db67490`), with Claude Code.

Base: Facundo Ganancias's criteria (07/04, 21/04). Level: DOC + REPO + DECL. Annex: [Stage 1 statistical test hierarchy](autoria-y-aportes-anexo.md#stage-1-statistical-test-hierarchy).

#### Scope delimitation — 13/04 → 16/04/2026

**Scope delimitation.** Faced with requests that went beyond the statistical software (raster and interval data input), Octavio Carpineti and Kevin Massholder decided to narrow the project. They put it forward to Facundo Ganancias at the meeting of 14/04/2026, coordinated and recorded by Octavio, and Facundo indicated that preparing series from raw data belongs to another thesis. The decision was set down in section 3.4 of the Project Proposal of 16/04.

Evidence: notes of 14/04 and the 11:25 Project Proposal PDF versus the 17:35 one [link](autoria-y-aportes-evidencia/README.md#scope-delimitation). Base: Facundo Ganancias (grounds: "another thesis"); Carlos Catalini (origin of the requests). Level: DOC + DECL (joint decision). Annex: [Scope delimitation](autoria-y-aportes-anexo.md#scope-delimitation).

#### Requirements document — 14/04 → 29/04/2026

Requirements document: drafts of Software Engineering V1.0 (14/04) and V2.0 (15/04), Requirements Manual v1.0 (25/04) and v2.0 (29/04); Octavio Carpineti, with Claude. The live notes of 14/04 in the V1.0 draft are Octavio's. Later development by Kevin Massholder: v3.0 and v4.0 (see Temporal aggregation to annual maxima).

Evidence: Requirements Manual (native Doc, revisions by Octavio only) and the v2.0 PDF of 29/04 [link](autoria-y-aportes-evidencia/README.md#requirements-document). Base: the one each RF states: Facundo Ganancias (14/04), Carlos Catalini (13/04), Kevin's prototype validated by Carlos, thesis, the same appendix. Level: DOC + DECL (AI).

#### Project Proposal — 16/04 and 01/05/2026

Project Proposal: joint (Octavio Carpineti and Kevin Massholder), with AI; versions of 16/04 and 01/05. The domain-agnostic approach was written by Octavio Carpineti. The ClickUp Gantt chart linked in its section 4, a plan that does not record the actual course of the work, was made by Kevin Massholder.

Evidence: Kevin's .docx and PDF with SHA-256, and the editor history of the .docx [link](autoria-y-aportes-evidencia/README.md#project-proposal). Base: the course template. Level: DOC + DECL (joint; Gantt chart). Annex: [Project Proposal](autoria-y-aportes-anexo.md#project-proposal).

### Architecture and infrastructure

#### Architecture v1.0 and v2.0 — 01/05; 02/06 → 18/06/2026

Architecture v1.0 (01/05) and v2.0 (02/06 → 18/06): Octavio Carpineti, with Claude. Later development by Kevin Massholder: v3.0 (13/08) and v4.0 (02/10).

Evidence: native Docs of v1.0 and v2.0, revisions by Octavio only [link](autoria-y-aportes-evidencia/README.md#architecture-v10-and-v20). Base: —. Level: DOC + DECL (AI); v3.0 and v4.0: DECL.

#### PI_METIS scaffolding — 04/05 → 15/05/2026

PI_METIS scaffolding: scaffolding with compose, Dockerfile and nginx; DB and Alembic; schemas; initial structure of `api/` and `services/`; `CLAUDE.md` and `.claude/` rules; `frontend/README.md`. Created by Octavio Carpineti; the code, with Claude. Later development by Kevin Massholder in `api/` and `services/` (see Frontend and integration).

Evidence: `bdfe89d` (04/05/2026) and `8eb8ed3` (10/05/2026). Base: —. Level: REPO + DECL (AI).

#### Authentication up to 09/09 — 05/05 → 20/07/2026

Authentication up to 09/09: login, email sending and implementation. For the login, Octavio Carpineti put the matter forward to IT and consulted it (DECISION 001). For email sending, he surveyed, put forward the alternatives and recommended OAuth2; IT decided on App Password, and Octavio recorded the decision (DECISION 004), configured and tested the actual sending (19/07) and implemented the corrections (DECISIONS 032 to 034, 20/07). Octavio implemented a first version with Google OAuth, redone with username and password (DECISIONS 001 and 002). With Claude, "Contexto Autenticacion" and the code were made; with Gemini, the SMTP plan attached to the email of 11/05. Kevin Massholder added an addendum to DECISION 034 (`a9b6436`, 02/11/2026). Later development by Kevin: see Authentication: later development.

Evidence: `8eb8ed3` (`decision001.md:21-29`) and `cb4e99f` (`decision004.md:32-33`). Base: IT (decision on SMTP with App Password; credentials). Level: DOC + REPO + DECL (AI: Claude); the SMTP plan with Gemini: DOC (internal PDF metadata).

#### PI_METIS CI — 06/05/2026

CI of the METIS repository: Octavio (`6d97a47`, 06/05/2026). The code, with Claude. Later development by Kevin Massholder: see Quality.

Base: —. Level: REPO + DECL (AI).

#### Intranet environment — 11/05 → 10/06/2026

Intranet environment: container server, SMTP and domain user. Octavio Carpineti arranged it and received the credentials. Later deployment by Kevin Massholder: see Intranet deployment.

Evidence: email thread with IT and IT's email of 10/06 (cited, not published). Base: IT (provided the environment). Level: DOC.

### Engine

#### Statistical engine — 05/05 → 26/05/2026

Statistical engine (Stage 1, 05/05/2026; Stage 2 with 13 distributions, 17/05–19/05/2026): implemented by Octavio Carpineti with Claude Code from Facundo Ganancias's thesis. During construction, Octavio detected errors and requested full reviews against the thesis, which were done with Claude Code: on 19/05 the transcription of the thesis in `formulas-etapa2.md` was corrected (`7864a15`, `sprint.md:170-182`); on 26/05 the Stage 1 implementation was audited against `formulas-etapa1.md`, new, verified against the thesis, the same appendix and Bulletin 17B (`d201285`). The 13 distributions are counted as one file per distribution, without counting estimation methods separately: 13 stubs in `5b4532b` (17/05), 13 implemented in `7864a15` (19/05) and 13 in `_DISTRIBUCIONES` in `f9b4d9c` and in `6612a0a`. Later development by Kevin Massholder in the engine: see Temporal aggregation to annual maxima, Explanation of the Stage 1 statistical tests, Generalized Pareto in v1, Point exclusion, Negative values, Quality, and Frontend and integration; DECISION 030, in DECISIONS 011–031, and 078, in DECISION 018.

Base: Facundo Ganancias's thesis (chs. III and IV); the same appendix; Bulletin 17B (review of 26/05). Level: REPO + DECL.

#### DECISION 018 — 26/05 → 18/10/2026

Chow: Grubbs-Beck / Bulletin 17B criterion investigated and incorporated by Octavio Carpineti (26/05/2026); query on the equivalence with Escalante Sandoval & Reyes Chávez formulated by Octavio; correction implemented with Claude Code in the Phase 1 audit conducted by Octavio; answer from Carlos Catalini obtained by Kevin Massholder and recorded by Octavio (09/09); α = 5% answered by Facundo Ganancias and recorded by Kevin (18/10, DECISION 078). Kevin implemented the configurable significance level of DECISION 078 (`eafa653`, 18/10/2026).

Evidence: `d201285` (26/05/2026). Base: Bulletin 17B; Escalante Sandoval & Reyes Chávez (2005). Level: REPO + DOC + DECL. Annex: [DECISION 018](autoria-y-aportes-anexo.md#decision-018).

### Audit

#### Transcription of the hydrometric information — 02/06 → 14/07/2026

Transcription of the hydrometric information of the thesis (02/06 → 14/07/2026): turning the PDF into text with Gemini; transfer to spreadsheets and verification against the thesis, table by table, in Octavio Carpineti's charge; conversion of the spreadsheets to markdown with Claude Code.

Evidence: "Serie (Sheet 1)" sections of `regresion-pipeline/` and `regresion-unitaria/` (`b0b9196`, 18/06/2026: est_02; `5e9edaf`, 18/07/2026: the rest); Octavio Carpineti's spreadsheets, with revisions and verification images [link](autoria-y-aportes-evidencia/README.md#transcription-of-the-hydrometric-information). Base: Facundo Ganancias's thesis (ch. VII, Stage 1; annex, ch. XIII, Stage 2 parameters); EVARSA series (La Suela: CRSA). Level: REPO (records) + DOC + DECL (AI).

#### Regression with tolerances — 18/06 (`b0b9196`: est_02) → 18/07/2026 (`5e9edaf`: the other 8)

Regression against the 9 stations of the thesis, in three layers (unit, pipeline and end-to-end), with tolerances by magnitude and two tiers (PASS/FAIL and INFO): classification criterion put forward by Octavio Carpineti; tolerance table put together with Claude. Evidence: `.claude/rules/regression/README.md` (`b0b9196`, 18/06/2026), now `docs/auditoria/regresion/README.md`, and per-station records (`5e9edaf`, 18/07/2026).

Base: Facundo Ganancias's thesis (results by station). Level: REPO + DECL (criterion).

#### A/B/C/D cause framework — 18/06 → 18/07/2026

A/B/C/D cause framework to classify each difference from the thesis by its origin, without the spreadsheet with which Facundo Ganancias did the thesis calculations, which was never received (see Reading guide): Octavio Carpineti's idea, recorded with Claude (`b0b9196`, 18/06/2026: causes A to C) and refined during the audit (`5e9edaf`, 18/07/2026: conditions of application and cause D). Evidence: `.claude/rules/regression/README.md` in `b0b9196` and `docs/auditoria/regresion/README.md` in `5e9edaf`.

Base: —. Level: REPO + DECL (idea).

#### DECISIONS 011–031 — 18/06; 18/07/2026

DECISIONS 011 to 031: recorded by Octavio Carpineti during the audit (011–013 on 18/06/2026; 014–031 on 18/07/2026). The writing, with AI. Kevin Massholder added revisions to 011 (`1914cec`, 22/10), 012 (`246a07f`, 21/10) and 018 (`eafa653`, 18/10), with answers from Facundo Ganancias (see Consolidated Questions v3), and implemented 030 (`2ca473d`, 19/08). Evidence: `docs/decisiones/`.

Base: the one each decision cites (thesis, bibliography, Facundo Ganancias's spreadsheets separate from the thesis calculation spreadsheet, which was never received; see Reading guide). Level: REPO + DOC + DECL (AI).

#### Phase 1 — fidelity to the thesis — no later than 12/07; `5e9edaf` (18/07/2026)

Phase 1 — fidelity to the thesis, function by function of `core/`: conducted by Octavio Carpineti. The verification of the formulas against the thesis was done by Octavio, with Claude; the finding on the KS criterion, verified numerically, is his. The corrections were implemented with Claude Code. Evidence: `docs/auditoria/fases/fase1-unitarias.md` (`5e9edaf`, 18/07/2026).

Base: Facundo Ganancias's thesis; the same appendix; Facundo Ganancias's spreadsheets for a Despeñaderos station (30/06), separate from the thesis calculation spreadsheet, which was never received (see Reading guide); Bulletin 17B; Gibbons & Chakraborti; Wald & Wolfowitz. Level: DOC + REPO + DECL.

#### Phase 2 — wiring and integration — 12/07 → 14/07/2026

Phase 2 — wiring and integration: it arose from an error detected by Octavio Carpineti in the Stage 1 pipeline (Student's t was receiving the partition intended for Cramer), corrected with Claude Code. The phase, conducted by Octavio with Claude and Claude Code, verified how the orchestrator passes the data to each function verified in Phase 1. The end-to-end test was split off as Phase 4. Evidence: `docs/auditoria/fases/fase2-cableado.md` (`5e9edaf`, 18/07/2026).

Base: Facundo Ganancias's thesis (est_02 to est_06). Level: DOC + REPO + DECL.

#### Phase 3 — integrity of the Stage 2 test suite — arises in Phase 2; closed on 13/07/2026

Phase 3 — integrity of the Stage 2 test suite: it arose in Phase 2, faced with 17 Stage 2 tests that were failing. Conducted by Octavio Carpineti with Claude and Claude Code: each failure was classified as a code error or a test error, and the corrections were implemented with Claude Code. Evidence: `docs/auditoria/fases/fase3-testing.md` (`5e9edaf`, 18/07/2026).

Base: Facundo Ganancias's thesis; Manfredi series (Facundo Ganancias's spreadsheet of 01/04, fixture `serie_facundo`), separate from the thesis calculation spreadsheet, which was never received (see Reading guide). Level: DOC + REPO.

#### Phase 4 — end-to-end regression — 14/07 → 18/07/2026

Phase 4 — end-to-end regression: the full pipeline against the 9 stations of the thesis, with each result classified as passed, code-pending or domain-pending. Redefined from the end-to-end test of Phase 2 on 14/07/2026; conducted by Octavio Carpineti with Claude and Claude Code. Evidence: `docs/auditoria/fases/fase4-e2e-coreEstadistico.md` and `docs/auditoria/regresion/regresion-e2e-coreEstadistico/` (`5e9edaf`, 18/07/2026).

Base: Facundo Ganancias's thesis: series, results and model selection for the 9 stations, including Facundo's graphical criterion at est_04. Level: DOC + REPO + DECL.

#### `pendientes-facundo.md` — 18/07/2026 (precursor: PDF of 14/07 [link](autoria-y-aportes-evidencia/README.md#pendientes-facundomd))

`pendientes-facundo.md`: log of queries to the advisors, created by Octavio Carpineti (`5e9edaf`, 18/07/2026), with the questions from the engine audit written for closed-ended answers. The writing, with AI. Kevin Massholder added the temporal aggregation section (12/08 to 29/08/2026, DECISIONS 057, 065, 066 and 067) and, from 18/10/2026, the answers received (see Consolidated Questions v3). He also added question sections on the Generalized Pareto (`518b7b3`, 01/10) and the significance level (`b6d6c65`, 19/10). On 29/10 he recorded the answers to the four questions presented at the meeting with the advisors (`cda6cd3`): U_T and Student's t partition with odd n (see Comparison with other tools), the Mann-Kendall tails (from his audit of 20/09) and the Generalized Pareto.

Base: —. Level: REPO + DOC + DECL (AI).

### Escalation

#### Targeted audit of Stage 2 domain constraints — 13/08 → 17/08/2026

Targeted audit of Stage 2 domain constraints (13/08 → 17/08/2026), after the close of the four phases, without being one of them: conducted by Octavio Carpineti, in parallel with an audit session in Claude, with the corrections implemented with Claude Code and the series and results of the 9 stations verified by hand against the thesis. Result: domain check on the origin parameter in Exponential x0-β and Generalized Pareto (DECISION 060) and tolerance with a warning for zeros in three distributions (DECISION 061). Evidence: `docs/auditoria/hallazgos/restricciones-dominio-etapa2.md` (`f520eab`) and PR #65 (17/08/2026).

Base: Facundo Ganancias's thesis. Level: REPO + DECL ("conducted").

#### Consolidated Questions v3 — sent: 09/09/2026; answers: from 18/10/2026

Consolidated Questions v3 (09/09/2026), written by Octavio Carpineti: questions 1–11 raised and formulated by Octavio; 12–16, from uncertainties identified by Kevin Massholder and put forward as open-ended questions in `pendientes-facundo.md` (`ebc3c08`, 12/08; `10652cc`, 28/08), reformulated by Octavio for Yes/No or closed-ended answers when writing the Consolidated Questions; 17, written by Octavio on a topic raised by Kevin; sent by Kevin. The writing and the final formulation of the 17 questions are Octavio's: labeled for Yes/No answers and formulated for Yes/No answers or, where that was not possible, for closed-ended answers. Kevin's review of open items, no later than 03/09/2026, detected that four of Octavio's questions were missing from v2 of the Consolidated Questions: items 3, 9, 10 and 11 of v3. The answers received from 18/10/2026 and their destination were recorded by Kevin in `pendientes-facundo.md` (table "Respuestas del 22/10/2026", `1914cec`); for example, DECISION 078 (18/10/2026).

Base: —. Level: REPO + DOC + DECL. Annex: [Consolidated Questions v3](autoria-y-aportes-anexo.md#consolidated-questions-v3).

### Later development

#### Frontend and integration — from 22/07/2026

Frontend and integration: Kevin Massholder. `frontend/`, from 22/07 (`3945674`); `api/` and `services/`, from 31/07 (`d93e972`, `73f6e59`). The backend work includes the connection of Stage 2 through the stream (DECISIONS 052 to 055, 09/08); the series exposed in the results (DECISION 058, 12/08); the history (DECISIONS 048, 062 and 080, 31/07 to 21/10); the wiring of the custom Cramer partition (DECISION 036, 29/07; applied on 18/08), which the engine already accepted (`db67490`, 05/05); the flagging of every value beyond the two Chow thresholds, which extends DECISION 018 (DECISION 079, 18/10); the minimum coverage of interior years chosen by the user (DECISION 081, 22/10); and backend dependencies installed from a lock with hashes (DECISION 082, 22/10). It also includes DECISIONS 038 (`1588f33`, 29/07, with its fix `a51a9a2`, 09/10) and 063 (`92029bf`, 18/08), the finding on misaligned timestamps (`hallazgo-timestamps-desalineados.md`, `c0012a1`, 20/09) and his commits in the engine that do not belong to another of his pieces.

Base: —. Level: REPO.

#### Quality — from 30/07/2026

Quality: Kevin Massholder. SonarCloud, from 30/07 (`5256708`); Playwright, from 09/10 (`7d29941`, DECISION 046) to 02/11 (`969b676`); k6, 09/10 (`3accb53`). It includes his commits in the engine that cite DECISION 044 or name SonarCloud. On 08/10 (`ae82d0f`), Kevin removed from the `test` job the tolerance for exit code 5 that Octavio Carpineti had put in the CI (`6d97a47` and `4e72c75`, 06/05).

Base: —. Level: REPO.

#### Temporal aggregation to annual maxima — 12/08; 28/08/2026

Temporal aggregation to annual maxima: Kevin Massholder. The Manual's v3.0 and v4.0 incorporate the aggregation of monthly (12/08/2026) and daily (28/08/2026, DECISION 065) series to annual maxima. In the engine: `67d96d0` (12/08/2026) and `d83d525` (28/08/2026). The temporal aggregation section of `pendientes-facundo.md`: see `pendientes-facundo.md`.

Base: Carlos Catalini: hydrological year (meeting of 13/04, the source stated by RF-GEN-P-10 of v3.0). Level: REPO + DOC.

#### Explanation of the Stage 1 statistical tests — 18/08 → 01/10/2026

Explanation of the Stage 1 statistical tests (DECISION 064 and its breakdown): Kevin Massholder, from 18/08 (`02dabba`) to 01/10 (`2dc0ad9`, addendum to 064). Code in `core/etapa1/` and `core/types.py`, with its tests, and the audit of the formulas of the step-by-step mode (`auditoria-formulas-latex.md`, `59f9114`, 20/09).

Base: —. Level: REPO.

#### Point exclusion (DECISION 071) — 01/10/2026

Point exclusion (DECISION 071): Kevin Massholder, 01/10 (`01b978a`; in the engine, `e51c209`).

Base: Carlos Catalini: request in the advisors' feedback, item A (`decision071.md:7`). Level: REPO.

#### Negative values (DECISION 073) — 01/10/2026

Negative values (DECISION 073): Kevin Massholder, 01/10 (`f326ec6`; in the engine, `e1c71b4`, 01/10, and `1da8417`, 19/10).

Base: Carlos Catalini: request in the advisors' feedback, item C (`decision073.md:6`). Level: REPO.

#### Generalized Pareto in v1 (DECISION 074) — 01/10 → 29/10/2026

Generalized Pareto in v1 (DECISION 074): Kevin Massholder. On 01/10 he documented the finding on sign conventions, with its analysis script (`hallazgo-gen-pareto-convenciones.md`, `518b7b3`), and added an addendum to DECISION 068 (`518b7b3`, `decision068.md:122-130`); pending validation on 01/10 (`9c334cd`); out of the v1 calculation on 29/10 (`2e1f1ef`; `EXCLUIDAS_V1`, `distributions/__init__.py:82`), after Facundo Ganancias's answer of 29/10. DECISION 068 (correction of IV-153, Least Squares) is Octavio Carpineti's: the record of Carlos Catalini's confirmation (`4ea53f2`, 13/08/2026), the correction (`51bef0a`) and the decision (`b7ff241`), 04/09/2026.

Base: Facundo Ganancias's thesis (`decision068.md:125-126`); DECISION 068 (Octavio Carpineti). Level: REPO.

#### PDF export (DECISION 075) — 06/10/2026

PDF export (DECISION 075): Kevin Massholder, 06/10 (`54b5d0b`; `decision075.md`, `6814f57`).

Base: —. Level: REPO.

#### Comparison with other tools — 08/10/2026

Comparison of METIS with SAMHIA, R (lmom), SciPy and a spreadsheet, with its scripts and results (`docs/auditoria/comparacion-herramientas/`); the U_T finding (`hallazgo-ut-planilla-causa-c.md`), which applies cause C of the A/B/C/D cause framework; and two questions added to `pendientes-facundo.md`, on U_T and on Student's t partition with odd n (Q16, raised by Octavio Carpineti in Phase 4, `consolidacion-e2e.md:386`, `5e9edaf`): Kevin Massholder, with Claude Code. The commit (`c9fcce0`, 08/10/2026) has git author `Claude` and entered through PR #109, merged by Kevin (see Use of AI).

Base: Carlos Catalini (request of 08/10/2026); A/B/C/D cause framework (Octavio Carpineti); SAMHIA; Facundo Ganancias's thesis. Level: REPO + DECL (Kevin: authorship of the `Claude` commit).

#### Authentication: later development — 08/10 → 02/11/2026

Later development of authentication, in Kevin Massholder's charge: Mailpit (DECISION 049; `956a436`, 08/10, `decision049.md:7`; `54dd5f6`), TLS errors (`10d0197`), timeout (`adb60a2`) and password recovery (DECISION 085; `2607d36`, `3b7307f`, `cac9cfa`).

Base: —. Level: REPO.

#### Intranet deployment (DECISION 083) — 09/10 → 02/11/2026

Intranet deployment (DECISION 083): Kevin Massholder, 02/11. Before it, the production-like configuration for CI and local deployment, with its smoke test (`53dbb9c`, 09/10).

Evidence: `docs/decisiones/decision083.md`. Base: IT (environment: container server, SMTP, domain user). Level: REPO.

#### Ruleset "staging y main" — 22/10/2026

Ruleset "staging y main" (active on both branches, without exceptions, with a mandatory PR and the eight `ci.yml` jobs as required checks): configured by Octavio Carpineti as repository owner on 22/10/2026, under Kevin Massholder's DECISION 077. Evidence: `docs/decisiones/decision077.md`, addendum of 22/10/2026 (`f639e83`).

Base: Kevin Massholder's DECISION 077. Level: REPO (Kevin's written acknowledgment) + DOC. Annex: [Ruleset "staging y main"](autoria-y-aportes-anexo.md#ruleset-staging-y-main).

## Part 6 — Figures

Lines per author of the files of each piece, and of two cross-cutting directories, at two cut-offs of the METIS repository: `f9b4d9c` (09/09/2026, merge of Octavio Carpineti's last PR) and `6612a0a` (staging, 17/11/2026). Method: `git blame --line-porcelain -w -M -C`; non-empty lines are counted, attributed to the author of the commit that introduced them, with each person's git identities combined. The three commits whose git author is `Claude` (`c9fcce0`, `b58f5ba`, `ac786fe`) entered through PRs #109 and #157, merged by Kevin Massholder, and their lines are attributed to him (see Use of AI). The figures measure only what is versioned, and each cut-off includes edits made after the piece's range. Excluded are `docker-compose.ci.yml`, `docker-compose.ucc.yml` and `docker-compose.ucc-tls.yml` (compose, Dockerfile and nginx row), `.github/workflows/carga-sostenida.yml` (CI row), `pipeline/referencia_etapa1_alfa_005.json`, Kevin Massholder's reference JSON (engine tests row), and `frontend/package-lock.json`, generated by npm (Frontend and integration row). Test rows count `.py` files only.

| Piece | Path | `f9b4d9c` (09/09/2026) | `6612a0a` (staging, 17/11/2026) |
|---|---|---|---|
| PI_METIS scaffolding | `backend/metis/db/`, `backend/alembic/` and `backend/alembic.ini` | 607 = Octavio 549 (90.4%) · Kevin 58 (9.6%) | 702 = Octavio 547 (77.9%) · Kevin 155 (22.1%) |
| PI_METIS scaffolding | `backend/metis/schemas/` | 160 = Octavio 97 (60.6%) · Kevin 63 (39.4%) | 214 = Octavio 99 (46.3%) · Kevin 115 (53.7%) |
| PI_METIS scaffolding | `backend/metis/api/` | 403 = Octavio 113 (28.0%) · Kevin 290 (72.0%) | 742 = Octavio 121 (16.3%) · Kevin 621 (83.7%) |
| PI_METIS scaffolding | `backend/metis/services/` | 1,096 = Octavio 438 (40.0%) · Kevin 658 (60.0%) | 1,661 = Octavio 435 (26.2%) · Kevin 1,226 (73.8%) |
| PI_METIS scaffolding | `docker-compose.yml`, `backend/Dockerfile` and `nginx/` | 83 = Octavio 69 (83.1%) · Kevin 14 (16.9%) | 191 = Octavio 66 (34.6%) · Kevin 125 (65.4%) |
| PI_METIS scaffolding | `CLAUDE.md` | 175 = Octavio 86 (49.1%) · Kevin 89 (50.9%) | 243 = Octavio 60 (24.7%) · Kevin 183 (75.3%) |
| PI_METIS scaffolding | `.claude/rules/architecture/` | 1,077 = Octavio 490 (45.5%) · Kevin 587 (54.5%) | 1,354 = Octavio 481 (35.5%) · Kevin 873 (64.5%) |
| Authentication up to 09/09 | `backend/metis/auth/` | 276 = Octavio 276 (100.0%) · Kevin 0 (0.0%) | 488 = Octavio 294 (60.2%) · Kevin 194 (39.8%) |
| PI_METIS CI | `.github/workflows/ci.yml` | 74 = Octavio 56 (75.7%) · Kevin 18 (24.3%) | 324 = Octavio 60 (18.5%) · Kevin 264 (81.5%) |
| Statistical engine | `backend/metis/core/` | 4,219 = Octavio 3,386 (80.3%) · Kevin 833 (19.7%) | 4,634 = Octavio 3,317 (71.6%) · Kevin 1,317 (28.4%) |
| Statistical engine | `core/etapa1/` | 555 = Octavio 444 (80.0%) · Kevin 111 (20.0%) | 713 = Octavio 410 (57.5%) · Kevin 303 (42.5%) |
| Statistical engine | `core/etapa2/` (includes `distributions/`) | 2,359 = Octavio 2,310 (97.9%) · Kevin 49 (2.1%) | 2,409 = Octavio 2,300 (95.5%) · Kevin 109 (4.5%) |
| Statistical engine | `core/etapa2/distributions/` | 2,188 = Octavio 2,188 (100.0%) · Kevin 0 (0.0%) | 2,231 = Octavio 2,178 (97.6%) · Kevin 53 (2.4%) |
| Statistical engine | `backend/tests/unit/core/` (.py only) | 2,671 = Octavio 1,686 (63.1%) · Kevin 985 (36.9%) | 3,659 = Octavio 1,685 (46.1%) · Kevin 1,974 (53.9%) |
| Regression with tolerances | `docs/auditoria/regresion/` (entire directory: README and 28 records; it also contains evidence for the A/B/C/D cause framework, the Transcription of the hydrometric information and Phase 4 — end-to-end regression) | 10,240 = Octavio 10,240 (100.0%) | 10,254 = Octavio 10,240 (99.9%) · Kevin 14 (0.1%) |
| Phase 1 — fidelity to the thesis | `fase1-unitarias.md` | 557 = Octavio 557 (100.0%) | 561 = Octavio 557 (99.3%) · Kevin 4 (0.7%) |
| Phase 2 — wiring and integration | `fase2-cableado.md` | 294 = Octavio 294 (100.0%) | 294 = Octavio 294 (100.0%) |
| Phase 3 — integrity of the Stage 2 test suite | `fase3-testing.md` | 393 = Octavio 393 (100.0%) | 393 = Octavio 393 (100.0%) |
| Phase 4 — end-to-end regression | `fase4-e2e-coreEstadistico.md` | 452 = Octavio 452 (100.0%) | 452 = Octavio 452 (100.0%) |
| `pendientes-facundo.md` | `pendientes-facundo.md` | 859 = Octavio 770 (89.6%) · Kevin 89 (10.4%) | 1,017 = Octavio 758 (74.5%) · Kevin 259 (25.5%) |
| Targeted audit of Stage 2 domain constraints | `docs/auditoria/hallazgos/restricciones-dominio-etapa2.md` | 252 = Octavio 252 (100%) | 252 = Octavio 252 (100%) |
| Frontend and integration | `frontend/` | 22,277 = Octavio 3 (0.0%) · Kevin 22,274 (100.0%) | 30,502 = Octavio 3 (0.0%) · Kevin 30,499 (100.0%) |
| Quality | `docs/calidad/` | — (did not exist) | 2,012 = Octavio 12 (0.6%) · Kevin 2,000 (99.4%) |
| Quality | `carga/` | — (did not exist) | 368 = Kevin 368 (100.0%) |
| Cross-cutting | `backend/tests/` (.py only; includes `backend/tests/unit/core/`) | 4,954 = Octavio 2,125 (42.9%) · Kevin 2,829 (57.1%) | 10,007 = Octavio 2,116 (21.1%) · Kevin 7,891 (78.9%) |
| Cross-cutting | `scripts/` | 133 = Kevin 133 (100.0%) | 895 = Kevin 895 (100.0%) |
| DECISIONS log | `docs/decisiones/` | 67 = Octavio 39 · Kevin 28 | 83 = Octavio 39 · Kevin 44 |

DECISIONS log: the unit is the `decisionNNN.md` file, attributed to the git author of the commit that adds it; `README.md` is not counted. 001–013 come in when `.claude/rules/decisions-log.md` is split in `5e9edaf` (18/07), with headers from Octavio Carpineti's commits from `8eb8ed3` (10/05) to `b0b9196` (18/06); 014–031 are created in `5e9edaf`.

## Part 7 — Use of AI

Claude was used as a general implementer in the work of both of them.

Octavio Carpineti: used AI throughout the project, with Claude Chat and Claude Code and separate responsibilities: Claude Chat, the conceptual part; Claude Code, the implementation, with direct access to the repository. Octavio acted as mediator: he debated with Claude Chat and determined the implementation with Claude Code, analyzing what each one indicated. Limitation: both are from the same model family; the separation sought to have them act as independently as possible. The writing inside the repository was also done with AI. Gemini was used only in specific cases: in the transcription of the hydrometric information, where, after Gemini errors, Octavio verified by hand, copying the values from the thesis annex into the spreadsheet, and in the SMTP plan attached to the email of 11/05. The co-authorship lines of the commits (`Co-Authored-By`) are irregular and do not prove the use of AI; this declaration does not depend on them.

Kevin Massholder: used AI throughout his work on the project. With Claude Code, with access to the repository, he implemented the frontend, the later backend work, quality and deployment; with Claude Chat, he planned and wrote documentation. The decisions were his: he reviewed and verified each change before merging it. The commits whose git author is `Claude` come from those sessions, because Claude Code made the commits directly.

How AI is read in each line: see Attribution method note.

Base: —. Level: DECL (each member's part is his own); the SMTP plan with Gemini: DOC (internal PDF metadata).

## Part 8 — Cross-cutting notes

### Cover pages with both names

The cover pages of the documents from the step before development and of Architecture v1.0 and v2.0 carry the names of both members because Octavio included them as a team convention; the writing of those documents is Octavio's, except for the Project Proposal, which is joint (see Project Proposal).

Evidence: revision histories of each document (see their pieces). Base: —. Level: DOC + DECL (convention). Annex: [Cover pages with both names](autoria-y-aportes-anexo.md#cover-pages-with-both-names).

### "2025" from the template

The cover pages and footers that show '2025' come from the template provided for the capstone project and were left in by mistake when the template was copied; the documents are from 2026, as shown by the creation dates and the linked version histories.

Base: template provided by the capstone course. Level: DOC.

### IPI of v1

The IPI of v1 ("METIS - Informe Final de Grado", 09/11/2026) carries both names on its cover and is presented by Kevin Massholder; Octavio Carpineti presents his own IPI with v2. Octavio wrote Block A (presentation of the topic, diagnosis and objectives; units A1 to A5), which the final version keeps in chapters 1, 3 and 4; Block B (theoretical framework; units B1 to B20), which is the base of chapter 5: Kevin reorganized and developed it, kept its figures, redrawn, and added sections of his own. The conclusions under Octavio's name are his. The rest is Kevin's.

Evidence: files of Block A (12/08/2026) and Block B (13/08/2026), the draft "IPI - METIS 20-08-2026" and the final version in Kevin's Drive [link](autoria-y-aportes-evidencia/README.md#ipi-of-v1). Base: —. Level: DOC + DECL. Annex: [IPI of v1](autoria-y-aportes-anexo.md#ipi-of-v1).

## Part 9 — Sign-off

Signatories' sign-off on this document:

Octavio Carpineti — 18/12/2026

Kevin Massholder — 18/12/2026
