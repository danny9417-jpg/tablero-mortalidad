# Tablero de Mortalidad — Public-Health Mortality Dashboards

Two interactive, Spanish-language mortality-surveillance dashboards and a methodological manual. Each dashboard is a **single self-contained HTML file** — every chart is drawn from scratch in vanilla JavaScript (SVG, plus canvas for the two dense grid surfaces). **No chart libraries, no external dependencies, no build step**: the files run from a double-click, offline.

**Live demos:**
[**v1 — República de Andara**](https://danny9417-jpg.github.io/tablero-mortalidad/) · [**v2 — El Salvador**](https://danny9417-jpg.github.io/tablero-mortalidad/el-salvador.html) · [**Manual metodológico**](https://danny9417-jpg.github.io/tablero-mortalidad/manual-metodologico.html)

> ⚠️ **All data are simulated.** Every figure on every chart is generated in-browser by a seeded, documented demographic model. Nothing in this repository is an official statistic.
> **Todos los datos son simulados** — generados por un modelo demográfico documentado y reproducible. No son estadísticas oficiales.

| v1 — Andara (dark theme) | v2 — El Salvador (light theme) |
|---|---|
| ![Andara national mortality dashboard](screenshots/andara.png) | ![El Salvador mortality and NCD dashboard](screenshots/el-salvador.png) |

## v1 — Tablero Nacional de Mortalidad (República de Andara)

A national mortality dashboard for a fictional 16-department country, framed for a ministry-of-health audience. The layout is organized around **three decision tiers**, each answering the question its user actually has:

- **Nivel estratégico — "¿Vamos bien como país?"** Life expectancy, age-adjusted mortality, maternal mortality ratio, infant mortality, premature NCD mortality (30–70), and excess mortality — each KPI scored against national and SDG 2030 targets (ODS 3.1, 3.2, 3.4) in a goal semaphore.
- **Nivel táctico — "¿Dónde y en qué actuar?"** Leading causes of death, avoidable mortality under the OECD preventable/treatable classification, a tile-grid department map, territorial scorecard, and a **Lexis surface** (age × year mortality heatmap, canvas-rendered).
- **Nivel operativo — "¿Qué pasa esta semana y qué tan bueno es el dato?"** Weekly deaths against the expected band (excess detection) and a data-quality panel: timeliness, completeness, and share of ill-defined causes.

Filters (year, sex, department, adjusted vs. crude rate) drive the entire page. Rates are age-adjusted to the WHO standard population so territories and years are genuinely comparable — the dashboard explains this to its reader in plain Spanish.

**The data model:** deaths are produced by a seeded synthetic demographic model written directly in the page's JavaScript — Gompertz adult mortality, an infant-mortality component, the male external-cause hump, a COVID-style 2020–21 shock, and a development-index gradient across the 16 fictional departments. Same seed, same numbers: the simulation is fully reproducible.

## v2 — Tablero de Mortalidad y ENT (El Salvador)

A restructure of the concept around **six thematic sections** — the indicator families public-health epidemiology actually reports on — set in El Salvador's real geography (14 departments) with clearly labeled simulated numbers:

1. **Mortalidad prematura por ENT** — premature NCD deaths (30–69) across the four main groups, with sex-gap dumbbells by department
2. **Mortalidad materna** — including a beeswarm where each simulated maternal death is one dot
3. **Incidencia** — dengue with an endemic-corridor chart and a week × year heatmap (seasonal pattern plus epidemic years), plus the chronic-kidney-disease hotspot modeled on the Bajo Lempa agricultural belt
4. **Prevalencia** — chronic-condition dot arrays ("out of every 100 adults…")
5. **Tasa ajustada por edad** — crude vs. adjusted, with department dumbbells and re-ranking arrows showing what age structure hides
6. **Proyecciones 2026–2035** — fan charts with uncertainty bands and a 2025-vs-2035 population-pyramid overlay

Each section opens with its own KPI tiles. The simulated series carry deliberate epidemiological texture — dengue seasonality with epidemic years, the homicide rise-and-collapse, the COVID shock — so the visual vocabulary (endemic corridors, excess bands, fan charts) has something real to show.

## Manual metodológico

A companion document ([HTML](https://danny9417-jpg.github.io/tablero-mortalidad/manual-metodologico.html) / [PDF](manual-metodologico.pdf)) defining every indicator, documenting the synthetic data model, and stating the simulation's limits. [tablero-el-salvador.pdf](tablero-el-salvador.pdf) is a print export of the v2 dashboard.

## Engineering notes

- **Single-file architecture.** Each dashboard is one HTML document (~1,500 lines) holding its CSS design tokens, markup, data model, and chart code. Deployment is "copy the file."
- **Hand-built charts.** All visuals are generated at runtime as SVG through a small vanilla-JS helper; the two dense grids (Lexis surface, dengue heatmap) render to canvas. No D3, no Chart.js, no framework.
- **Every chart has a table twin.** A "Tabla" toggle on each figure exposes the underlying numbers as an accessible HTML table — a habit borrowed from official statistics portals.
- **Light and dark themes** via CSS custom properties (v2 defaults to light; both offer a toggle), with a shared tooltip system and a sequential palette that reverses correctly in dark mode.

## How this was built

This project is part of my AI-orchestration portfolio. I set the audience framing, the three-tier decision architecture of v1, the six-section restructure of v2, the choice of El Salvador, and the chart selection — including which "star" visuals to keep (the Lexis surface) and which to cut — and directed Claude (Anthropic's agentic AI) to implement, debug, and refine the dashboards to those specifications. The methodological manual documents the synthetic model so the simulation's provenance is inspectable.

## Resumen en español

Dos tableros interactivos de vigilancia de mortalidad, en español, más un manual metodológico. **v1 (República de Andara):** tablero nacional para un país ficticio, organizado en tres niveles de decisión (estratégico / táctico / operativo), con semáforo de metas ODS 2030, mortalidad evitable (clasificación OCDE), superficie de Lexis, exceso semanal y panel de calidad del dato. **v2 (El Salvador):** seis secciones temáticas — ENT prematura, mortalidad materna, incidencia (dengue y ERC con foco en el Bajo Lempa), prevalencia, tasa ajustada por edad y proyecciones 2026–2035. Cada archivo HTML es autocontenido: todas las gráficas están construidas a mano en JavaScript (SVG y canvas), sin librerías ni dependencias. **Todos los datos son simulados** por un modelo demográfico documentado y con semilla fija; no son estadísticas oficiales.
