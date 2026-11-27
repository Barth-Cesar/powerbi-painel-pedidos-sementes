# Seed Sales Orders Dashboard — Power BI

🇺🇸 **English** | 🇧🇷 [Português](README.pt-BR.md)

A sales dashboard for a seed company (soybean, wheat, oats and corn), built in **Power BI**. It is based on a real project I built end to end for an agribusiness company in Southern Brazil, from ERP data extraction to the report used every day by the sales team.

This repository is a **showcase**: screenshots, the data model and a few DAX samples. The full project is not public. Every number, name and company you see here is **synthetic** ("Lumina Sementes" is fictional).

![Overview](imagens/01_visao_geral.png)

## The problem
Sales orders lived in the ERP in many packaging units (5-million-seed bags, 200k-seed sacks, big bags, kg sacks), with closed orders carrying balances that were never delivered. Managers had no single view of what was sold, delivered, received and still to load.

## What the dashboard delivers
- **Overview**: total value, received, receivable and price per bag as KPI cards, with rankings by variety, breeder, biotech trait, seed treatment, season and sales rep.
- **Variety × Treatment × Packaging**: the customer-level matrix the sales team asked for.
- **Deliveries**: ordered × delivered × still to load, and customers with open balances.
- **Drill-through** by variety, breeder, treatment, trait and sales rep, with maps and monthly trends.

## Screenshots
| Overview | Variety × Treatment × Packaging |
|---|---|
| ![Overview](imagens/01_visao_geral.png) | ![Variety × Treatment × Packaging](imagens/02_cultivar_tsi_embalagem.png) |
| **Deliveries** | **Drill-through · Variety** |
| ![Deliveries](imagens/03_entregas.png) | ![Variety detail](imagens/04_detalhe_cultivar.png) |

**Drill-through · Sales rep**
![Sales rep detail](imagens/05_detalhe_vendedor.png)

## How it is built
- **Data model**: star schema with two fact tables (order items and receivables) and shared dimensions — see [docs/data_model.png](docs/data_model.png).
- **Business rules reconciled with the ERP**: every figure was validated against ERP reports before going live.
- **DAX**: unit conversion by crop, effective quantity rules, KPI cards rendered as SVG, dynamic titles and formats — selected samples in [docs/DAX_SAMPLES.md](docs/DAX_SAMPLES.md).
- **Design system**: one theme JSON and component set reused across all my dashboards.
- **Stack**: Power BI · DAX · Power Query (M) · SQL · PBIP/TMDL · Python (synthetic data).

## Part of a larger project
This is the first module of an integrated management BI: grain contracts, field & harvest, seed lots and finance are next, all sharing the same dimensions.

## Want something like this for your company?
I build BI and automation for agribusiness: ERP data mapping, data models, dashboards and validation with the people who use them.
📫 [LinkedIn — César Barth](https://www.linkedin.com/in/barthcesar07)

---
© 2026 César Barth. All rights reserved. Screenshots and code samples are shared for portfolio purposes only.
