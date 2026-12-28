Andes Retail Group — Commercial Performance Dashboard (Power BI)

Two-page Power BI dashboard analyzing 5,000 retail orders across **Chile, Colombia and Peru** (2024–2025). Final project of the TripleTen Data Analytics Bootcamp.

**Business question:** How did total revenue evolve between 2024 and 2025, and why did it fall, rise or hold steady?

## Dashboard

| View | Purpose |
|---|---|
| **Executive Overview** | *What* happened: KPIs, monthly trend, segments, product categories, countries and regions |
| **Detailed Analysis** | *Why* it happened: revenue by season and by sales level (2024 vs 2025), country summary table |

![Executive Overview](images/overview.png)
![Detailed Analysis](images/detalle.png)

## Key findings

- **$5.53M revenue, $1.94M profit, 35% margin** over 5,000 orders and 3,821 unique customers.
- Revenue fell about **7%** in 2025 ($2.67M vs. about $2.86M in 2024) **without any loss of profitability**: the margin held at 35% in every country.
- The drop is concentrated in **high-value orders** (≥ $1,000: $2.08M → $1.90M) and in **summer** (Dec–Feb, southern hemisphere: $1.22M → $1.02M).
- Premium and Standard segments generate about 90% of revenue; product categories are evenly balanced.
- **Colombia** ($1.35M) trails Peru ($2.16M) and Chile ($2.03M), making it the main growth opportunity.

## Recommendations

1. Prepare inventory and campaigns for high-value orders ahead of summer.
2. Build a growth plan for Colombia.
3. Monitor high-value sales monthly.

## Data preparation (Power Query)

- Spanish (Latin America) locale for dates; data types validated with Column profile.
- Conditional column `Nivel_Venta`: orders with revenue ≥ 1,000 are "Venta Alta", the rest "Venta Baja".

## DAX measures

```DAX
Utilidad = SUM(Andes_Retail_Group_2024_2025[Ingresos]) - SUM(Andes_Retail_Group_2024_2025[Costo])

Margen % =
DIVIDE(
    SUM(Andes_Retail_Group_2024_2025[Ingresos]) - SUM(Andes_Retail_Group_2024_2025[Costo]),
    SUM(Andes_Retail_Group_2024_2025[Ingresos])
)
```

## Files

- `Andes_Retail_Dashboard.pbix` — Power BI report
- `docs/diseno_y_narrativa_ES.md` — design rationale and SCQA narratives (Spanish)
- `images/` — dashboard screenshots

## Tools

Power BI Desktop · Power Query · DAX · SCQA storytelling

---
**Mario Zarza Zárraga** · [LinkedIn](https://www.linkedin.com/in/mario-zarza-z%C3%A1rraga-26777729) · [GitHub](https://github.com/ZarzaZMario)
