# US Cherry Market: Price Elasticity & Revenue Tracking Model

## 📌 Business Overview
In highly seasonal agricultural markets, data fragmentation and temporal gaps make it challenging to maintain accurate monthly revenue forecasting and pricing models. This project addresses the challenge by unifiying distinct USDA datasets (Terminal Market Prices and Daily Shipments) into a continuous, 12-month analytics pipeline focused on the Washington cherry campaign.

## 🛠️ Technical Solution & Data Architecture
To overcome data gaps during the off-season, the pipeline utilizes a continuous calendar generation technique combined with robust typecasting and data physicalization to eliminate nested view overhead in Google BigQuery.

### Key Features:
* **Time-Series Continuity:** Generated a dynamic monthly anchor using `GENERATE_DATE_ARRAY` to ensure seasonal zero-volume months are structurally represented instead of omitted.
* **Unit Standardization:** Implemented defensive `CASE WHEN` parsing logic to convert highly volatile commercial packaging descriptions (e.g., kilograms, pounds, film bags) into a standardized cost-per-kilogram metric.
* **Null-Value Risk Mitigation:** Used `IFNULL` controls to ensure consistent financial metrics, preventing broken aggregates during calculation.

---

## 💻 SQL Implementation (Google BigQuery)

```sql
WITH Calendario2025 AS (
    SELECT mes
    FROM UNNEST(
        GENERATE_DATE_ARRAY('2025-01-01', '2025-12-01', INTERVAL 1 MONTH)
    ) AS mes
),

PreciosAgrupados AS (
    SELECT 
        DATE_TRUNC(fecha_limpia, MONTH) AS mes_precio,
        AVG(precio_kilo) AS precio_promedio_kilo
    FROM `sql-intermedio.nube.terminal_precios_físicos`
    WHERE origin = 'Washington'
    GROUP BY mes_precio
),

VolumenAgrupado AS (
    SELECT 
        DATE_TRUNC(SAFE_CAST(shipment_date AS DATE), MONTH) AS mes_movimiento,
        SUM(`1_lb_units` * 0.000453592) AS toneladas_totales
    FROM `sql-intermedio.nube.movement_daily`
    WHERE district = 'WASHINGTON'
      AND `1_lb_units` IS NOT NULL
    GROUP BY mes_movimiento
)

SELECT 
    c.mes AS mes_reporte,
    IFNULL(v.toneladas_totales, 0.0) AS toneladas_comercializadas,
    IFNULL(p.precio_promedio_kilo, 0.0) AS precio_promedio_usd_kilo,
    IFNULL(v.toneladas_totales * 1000 * p.precio_promedio_kilo, 0.0) AS revenue_estimado_usd
FROM Calendario2025 c
LEFT JOIN PreciosAgrupados p ON c.mes = p.mes_precio
LEFT JOIN VolumenAgrupado v ON c.mes = v.mes_movimiento
ORDER BY mes_reporte ASC;

---

## 📈 Revenue Management Insights

The model successfully extracted the core financial behavior of the 2025 Washington cherry season, highlighting clear supply-and-demand market dynamics:

* **The Early-Season Premium (June):** As the harvest begins, initial low market saturation paired with high demand drives prices to their annual peak of $6.10/kg, generating a record-breaking monthly revenue of $562.5M.
* **The Mid-Season Volume Pivot (July):** Peak harvest volume hits the market at 94,387 metric tons. The resulting market saturation triggers a classic price elasticity response, pulling average prices down to $4.02/kg, which adjusts monthly revenue to $379.4M.
* **The Late-Season Bounce (August):** As supply naturally contracts to 25,533 metric tons, late-season scarcity pushes prices back up to $4.73/kg, capturing a final revenue tail of $120.9M.

This analytical structure demonstrates the capacity to transform fragmented raw market logs into clean, actionable pricing intelligence.





