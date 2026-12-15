# YieldCraft Pro — Showcase

**An AI decision-support system for Pakistani farmers**, built as a final-year
project (FYP) for the BS Artificial Intelligence programme at COMSATS
University Islamabad (2023–2027).

YieldCraft Pro follows one field through a season: soil analysis feeds crop
recommendation, which feeds fertilizer and irrigation planning, while leaf
disease detection, market prices, profit estimation and an Urdu/English
voice advisor sit alongside the same field record.

> **This repository is a showcase.** It contains documentation and
> screenshots only — no application code. The code lives in the main
> repository: **https://github.com/abubakar192m/YieldCraftPro** (currently private — link may not open for visitors)

![Field overview](assets/screenshots/field-overview.png)

*Field workspace with sample data: soil health, selected crop, next
irrigation and season plan for one field.*

## At a glance

| | |
|---|---|
| **Team** | Bassam Zafar (SP23-BAI-008) and Muhammad AbuBakar (SP23-BAI-028) |
| **Supervisor** | Ms. Zahida Walayat |
| **Institution** | COMSATS University Islamabad — BS Artificial Intelligence, 2023–2027 |
| **Stack** | Django REST Framework · PostgreSQL · React |
| **Backend tests** | 2,913 automated tests; CI green on the 12 December 2026 run (private main repository — not publicly verifiable from this showcase) |
| **Main repository** | https://github.com/abubakar192m/YieldCraftPro (currently private — link may not open for visitors) |

## What it does

| Module | What the farmer gets |
|---|---|
| **Soil analysis** | A soil profile for the field that the other modules build on |
| **Crop recommendation** | Crops ranked for the field, evaluated across **122 crops** |
| **Fertilizer planning** | A lowest-cost fertilizer plan, solved as a mixed-integer linear program (MILP) over whole bags |
| **Irrigation advice** | When and how much to water, from the FAO-56 soil-water balance |
| **Leaf disease detection** | Photo-based diagnosis with an EfficientNet-B0 classifier |
| **Market & profit** | Market price forecasting and a profit estimate for the planned crop |
| **Voice advisor** | Urdu/English voice guidance tied to the farmer's own fields and tasks |

The modules are deliberately connected rather than separate tools: the soil
profile informs which crops are recommended, the chosen crop drives the
fertilizer and irrigation plans, and market prices feed the profit estimate
for that same plan.

## Screenshots

All screenshots use sample/demo data.

### Crop recommendation

![Crop recommendation](assets/screenshots/crop-recommendation.png)

### Fertilizer plan

![Fertilizer plan](assets/screenshots/fertilizer-plan.png)

### Irrigation advice

![Irrigation advice](assets/screenshots/irrigation.png)

### Leaf disease detection

![Disease detection](assets/screenshots/disease-detection.png)

### Urdu voice advisor

![Urdu advisor](assets/screenshots/advisor-urdu.png)

## Architecture

![Architecture](assets/architecture.svg)

```mermaid
flowchart LR
    Farmer["Farmer<br/>Urdu / English"] --> React["React frontend<br/>field workspace"]
    React --> API["Django REST API<br/>backend services"]
    API --> DB[("PostgreSQL<br/>fields, plans, history")]
    API --> Soil["Soil analysis"]
    API --> Crop["122-crop<br/>recommendation"]
    API --> Fert["MILP fertilizer<br/>plan"]
    API --> Irr["FAO-56<br/>irrigation"]
    API --> Disease["EfficientNet-B0<br/>leaf disease"]
    API --> Market["Market forecast<br/>+ profit estimate"]
    API --> Voice["Urdu/English<br/>voice advisor"]
```

The React frontend talks to a Django REST Framework backend backed by
PostgreSQL. Each decision module is a backend service working from the
shared field, soil, crop and season context, so a change in one place
(for example a new soil profile) flows into the recommendations that
depend on it. See [docs/architecture.md](docs/architecture.md) for a
short walkthrough of how a field moves through the system.

## My contribution

I co-developed YieldCraft Pro with Muhammad AbuBakar as a two-person FYP
team. On the main repository (currently private) I am contributor #1.

Specific work I landed in December 2026, after the repository became
public:

- **Removed a publicly readable backup folder** that contained a
  hard-coded secret key and debug settings, so it is no longer in the
  current tree.
- **Added CI** for the backend and frontend, including dependency version
  and pin fixes needed to get the pipeline running.
- **Corrected the project README** so the public description matches what
  the code actually does.
- **Fixed an irrigation bug** (commit `e2b8e44`): the outlook capped
  *when* to trigger watering but not *how much* it recommended applying,
  which could produce an excessive recommendation on high-evaporation
  days. The fix was made in the irrigation outlook service without
  weakening any tests.

After these fixes the full suite passed in CI: **2,913 backend tests**,
backend and frontend jobs both green on the 12 December 2026 run.

## Testing

- 2,913 automated backend tests (count from the private main repository's CI; not publicly verifiable here) cover the decision modules (soil, crop
  ranking, fertilizer optimisation, irrigation water balance, disease
  pipeline, market/profit calculations and the advisor).
- CI runs the backend and frontend suites on the main repository and was
  green on 12 December 2026.
- The backend suite is large; a full CI backend job takes roughly
  28 minutes.

## Running the project

Setup instructions live with the code in the main repository:
https://github.com/abubakar192m/YieldCraftPro (currently private — link may not open for visitors)

This showcase intentionally does not duplicate installation steps, so
there is a single source of truth for running the system.

## Limitations

- This is an academic final-year project, not a deployed commercial
  product, and it has no claimed user base.
- Recommendations are only as good as the field, soil and price data
  entered; estimates are decision support, not a substitute for local
  agronomic advice or a laboratory soil test.
- Leaf disease detection works from a single photo, so photo quality and
  conditions affect the result; uncertain cases need human judgement.
- Market forecasts and profit estimates are projections from available
  price data, not guarantees of future prices or income.
- No model accuracy figures are claimed in this showcase; evaluation
  detail belongs with the project report and main repository.

## Team and credits

- **Bassam Zafar** — SP23-BAI-008, co-developer
- **Muhammad AbuBakar** — SP23-BAI-028, co-developer
- **Supervisor:** Ms. Zahida Walayat
- COMSATS University Islamabad, BS Artificial Intelligence (2023–2027)

## Licence

The documentation and screenshots in this showcase repository are
released under the [MIT Licence](LICENSE). That licence covers this
showcase only; the main YieldCraft Pro codebase is governed by whatever
terms are stated in the main repository.
