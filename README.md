# GeoPulse: Hyper-local Retail & Spatial Analytics in Urban Kolkata

GeoPulse is a location-based data analytics project that explores the geography of mapped businesses and their nearest road features in a compact central Kolkata study area. It combines OpenStreetMap data preparation, spatial matching, category and road analysis, density visualisation, and data-quality review.

> **Scope note:** Results describe mapped OpenStreetMap features in the study extract. They do not measure customer footfall, sales, traffic flow, real-time movement, or confirmed storefront access.

## Project at a glance

| Measure | Result |
|---|---:|
| Mapped business locations | 347 |
| Road-network features | 325 |
| Nearest roads represented | 59 |
| Business categories | 57 |
| Nearest-road matches | 347 / 347 |
| Unmatched locations | 0 |

## Key findings

- Restaurants (70), hotels (55), and fast-food businesses (42) are the three leading mapped categories. Together they represent 167 of 347 locations (48.1%).
- Park Street has the highest nearest-road assignment count: 64 locations (18.44%).
- The top five roads account for 161 locations (46.40%); the top ten account for 216 (62.25%).
- The top 19 of 59 roads account for 279 locations (80.40%).
- Secondary and tertiary road types together represent 65.13% of nearest-road assignments.
- Average nearest-road distance is 17.38 m; median distance is 14.43 m; 55.04% of locations fall within 15 m.
- The density estimate's peak is at 22.552946° N, 88.352981° E, nearest to Mirza Ghalib Street at 15.53 m.

These are descriptive findings from the supplied project evidence. Distance categories are review flags, not proof of frontage or access. Density is a smoothed relative intensity estimate, not a customer count.

## Method overview

1. Collect business and road features from OpenStreetMap for the selected central Kolkata study area.
2. Inspect missing attributes and potential duplicates; preserve source values and flag records for review rather than automatically deleting them.
3. Standardise the analysis fields for business name, category, street and coordinates.
4. Transform coordinates from WGS84 (EPSG:4326) to UTM Zone 45N (EPSG:32645) for distance calculations.
5. Match each business location to its nearest road feature.
6. Analyse business-category composition, road concentration, road types, category-by-road patterns, density and nearest-road distances.
7. Review high-distance and address-comparison cases for manual validation.

## Data quality review

The checked presentation reports 21 records missing a name, 269 records missing `addr:street`, and 7 duplicate candidates flagged for review. It also reports 78 reviewed records: 12 high, 24 medium and 42 low priority. Duplicate candidates were not automatically deleted. Example cases (Red Arrow Residency, Taj Ladge and Desires) are retained as investigation cases; no correction is claimed in the checked presentation.

## Repository guide

- `presentation/GeoPulse_Interactive_Showcase.html` — self-contained interactive showcase. Open it in a modern browser and select chart/map cards in the Visual Gallery.
- `presentation/GeoPulse_Final_Presentation_26_Slides.pptx` — 26-slide presentation.
- `presentation/GeoPulse_Final_Presentation_26_Slides.pdf` — PDF export of the same presentation.
- `outputs/GeoPulse_Dashboard_Data.xlsx` — dashboard-ready workbook (6 sheets).
- `outputs/GeoPulse_Quality_and_Analysis_Evidence.xlsx` — quality and analysis evidence workbook (25 sheets).
- `outputs/GeoPulse_Geographic_Evidence_Package.zip` — original 17-file evidence package.
- `outputs/charts/` — individual chart and map exports from the evidence package.
- `outputs/reports/GeoPulse_Visual_Atlas.pdf` — visual companion/atlas.
- `data/processed/` — exported business/road GeoJSON and dashboard/peak-density CSV files.

## Reproducing / exploring

The supplied outputs are intended for review and presentation. The evidence package includes GeoJSON, CSV and PNG exports. The repository does not claim to include the original Colab notebook source unless those notebooks are added separately from the user's Colab/GitHub workspace.

Typical Python libraries used in the analysis workflow include pandas, numpy, matplotlib, seaborn, geopandas, shapely, pyproj, folium and jupyter.

## Data source and attribution

Geographic features were sourced from OpenStreetMap. © OpenStreetMap contributors. Data is available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright.

## Project limitations

- OpenStreetMap coverage and tagging completeness can vary.
- Missing names or street tags do not necessarily mean a business is absent or invalid.
- Nearest-road assignment is geometric proximity, not verified entrance access or street frontage.
- KDE hotspots depend on the smoothing bandwidth.
- The analysis is a spatial snapshot and does not represent time-series change, footfall, sales, or mobility flows.

## Suggested presentation order

Start with the 26-slide deck for the project narrative, then use the interactive HTML showcase to open individual maps, charts and heatmaps during questions and discussion.
