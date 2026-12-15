# YieldCraft Pro — architecture walkthrough

This note explains how the pieces fit together. It is a showcase summary;
the implementation is in the main repository:
https://github.com/abubakar192m/YieldCraftPro (currently private — link may not open for visitors)

## Layers

1. **React frontend** — the field workspace a farmer uses: fields, soil,
   crop recommendation, fertilizer, irrigation, disease detection, market
   data and the advisor panel, with Urdu/English labelling.
2. **Django REST Framework backend** — API endpoints and the decision
   services behind each module. Requests are validated server-side and
   each farmer's data is scoped to their own account and fields.
3. **PostgreSQL** — fields, soil profiles, crop seasons, fertilizer and
   irrigation plans, disease history, market data and advisor state.

## How a field moves through the system

1. **Soil first.** A soil profile is created for the field. Everything
   downstream reads from it, so recommendations stay consistent with the
   field's actual condition.
2. **Crop choice.** The recommendation engine evaluates 122 crops against
   the field and soil context and ranks what fits, instead of asking the
   farmer to guess from a short list.
3. **Inputs planned, not guessed.** For the chosen crop, the fertilizer
   module solves a lowest-cost whole-bag plan as a mixed-integer linear
   program (MILP), and the irrigation module runs the FAO-56 soil-water
   balance to say when to water and how much to apply.
4. **Health checks during the season.** A leaf photo goes to an
   EfficientNet-B0 classifier for disease detection, with the result kept
   in the field's history.
5. **Money view.** Market price forecasting and profit estimation use the
   planned crop and input costs, so the farmer sees the expected economics
   of the same plan the agronomy modules produced.
6. **Voice advisor.** Urdu/English voice interaction lets the farmer ask
   about today's tasks and work through field setup without typing,
   reading from the same field records as the screens.

## Why it is built this way

- **One shared field record.** Modules exchange results through the
  backend rather than each keeping its own copy of the farm, which keeps
  soil, crop, fertilizer, irrigation and profit advice consistent.
- **Established methods where they exist.** FAO-56 for irrigation and
  MILP optimisation for fertilizer cost are standard, auditable
  approaches; machine learning is used where it fits, such as the
  EfficientNet-B0 leaf classifier.
- **Tested like a product.** 2,913 automated backend tests and CI
  (green on 12 December 2026) guard the decision logic, because wrong
  fertilizer or irrigation advice costs a farmer real money.

## Diagram

```mermaid
flowchart TD
    Soil["Soil profile"] --> Crop["Crop recommendation<br/>122 crops"]
    Crop --> Fert["Fertilizer plan<br/>MILP, lowest cost"]
    Crop --> Irr["Irrigation advice<br/>FAO-56 water balance"]
    Crop --> Profit["Profit estimate"]
    Market["Market price<br/>forecast"] --> Profit
    Fert --> Profit
    Disease["Leaf disease detection<br/>EfficientNet-B0"] --> History["Field history"]
    Voice["Urdu/English<br/>voice advisor"] --> Soil
    Voice --> History
```
