# Green Space Accessibility Analysis — Mornington Peninsula

## Overview
This project analyses accessibility to green space (parks) across the Mornington Peninsula, Victoria, Australia. It measures accessibility at three distance thresholds (1km, 2km, 5km) and calculates a green space per-capita indicator (m² of park area per resident) for each Statistical Area Level 1 (SA1).

**Key results:**
- 92.2% of the population lives within 1km of a park
- 97.1% of the population lives within 2km of a park
- 100% of the population lives within 5km of a park
- Median green space per capita: 9.5 m² per person (mean: 285.5 m², skewed upward by a small number of SA1s containing large reserves)

## Data Sources
- **SA1 boundaries and population** — Australian Bureau of Statistics (ABS), 2021 ASGS / 2021 Census (Table G01)
- **Park locations** — OpenStreetMap (via QuickOSM plugin), `leisure=park`
- **Study area boundary** — Mornington Peninsula polygon (ABS)

## Methodology
1. Extracted park polygons intersecting the Mornington Peninsula study area from OpenStreetMap and reprojected to GDA2020 / MGA Zone 55 (EPSG:7855)
2. Filtered out parks smaller than 500 m² to exclude very small or non-meaningful green spaces (456 of 470 parks retained)
3. Created three buffers around the filtered parks — 1km, 2km, and 5km — each dissolved into a single coverage polygon
4. Intersected each buffer with the SA1 layer (which carries 2021 Census population) and estimated population within each buffer using area-weighted interpolation:

   `population_in_buffer = total_population × (area_within_buffer / total_SA1_area)`
5. Calculated total park area within each SA1 via intersection and aggregation, then derived green space per capita:

   `green_space_per_capita = total_park_area_in_SA1 / SA1_population`

## Results
- Accessibility to green space is high across the peninsula, in contrast to more limited childcare accessibility found in a related analysis
- Many SA1s in the built-up coastal strips have little or no park area inside their boundaries, while several large southern SA1s have high per-capita values
- A per-capita value of zero means there is no mapped park inside that SA1; residents may still have a park nearby, just across the boundary
- A small number of SA1s show very high per-capita values due to large reserves combined with low population — the median (9.5 m²) is a more representative figure than the mean (285.5 m²)
- 4 SA1s were excluded from the per-capita calculation due to missing population data (likely unpopulated or industrial areas) and appear uncoloured on the map

## Limitations
- Park locations are sourced from OpenStreetMap, a crowd-sourced dataset that may not capture all green spaces
- Population is assumed to be evenly distributed within each SA1
- Distance buffers are straight-line (Euclidean) and do not account for road networks or actual walking routes
- Per-capita figures for SA1s with very low population and a large park can be misleadingly high
- Only features tagged leisure=park were included, so some national parks, nature reserves and other open spaces may be missing

## Tools
QGIS 3.44, QuickOSM plugin

## Author
Shiva Shanaki
