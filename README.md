# EC0346 Assignment 3 — Remittances & Projections (k = 36, Chile / CHL)

- **Focus country:** Chile (`CHL`), 2023 remittances = 0.03% of GDP, 2013–2023 change = 0.00 pp.
- **Data & join:** 217 economies (174 with 2023 values); `ISO_A3_EH` gave 143 matches (144 after recoding Kosovo `-99` to `XKX`).
- **2013–2023 change:** 141 units changed, 57 fell; largest rise Nicaragua (+16.34 pp), largest fall Armenia (-13.32 pp).
- **Files:** `run_all.ipynb` and SVG maps (`q1_equal_earth_2023.svg`, `q2_projection_comparison.svg`, `q3_change_2013_2023.svg`, `bonus_dorling_2023.svg`).
- **Short answers:** Equal Earth (`EPSG:8857`) preserves area while Web Mercator (`EPSG:3857`) distorts high latitudes; diverging maps need a zero midpoint with symmetric bounds; Dorling cartograms weight population over borders.
