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

---

## Daily Work Log (Recovered)

### Today's Work – 13 November 2026

Today, I created a dedicated GitHub repository for my GeoPulse – Hyper-Local Retail Mobility Analytics project. I added the initial README.md file with the project overview, objectives, technologies and expected deliverables. I also created an organized folder structure for raw and processed datasets, Python notebooks, source code, charts, reports, dashboards and documentation. Additionally, I added a requirements.txt file containing the initial Python data science libraries needed for the project.

 **What I Learned:**
- How to create and manage a GitHub repository.
- How to organize a data analytics project professionally.
- The purpose of raw and processed datasets.
- How Git tracks project changes through commits.
- The importance of requirements.txt for managing Python dependencies.

 
 ### 14th November 2026
Completed work:
- Completed the initial GeoPulse GitHub repository setup.
- Added the requirements.txt file for project dependencies.
- Finalised Kolkata as the geographical study area.
- Selected Park Street and nearby areas: Camac Street, Middleton Row, and Free School Street.
- Defined the dataset structure for collecting business-location information

  
### 15th november 2026
  Worked on the GeoPulse Kolkata dataset in Google Colab. Loaded the collected GeoJSON file containing 347 geographical records and converted the data into a Pandas DataFrame. Inspected business details, coordinates and address information. Identified 7 potential duplicate records across 3 groups (Astoria Hotel, Cha Bar and Lenskart) and added duplicate-review flags without deleting any original records. Also identified missing street information in 269 records for further investigation. Learned about GeoJSON processing, data cleaning, duplicate detection and geographical data validation.
  
# What I learned
- How to load and inspect GeoJSON files using Python.
- How to convert geographical data into a Pandas DataFrame.
- How to extract latitude and longitude.
- How to identify potential duplicate business listings.
- Why missing address information and geographical search boundaries matter in spatial data analysis.

### 16th november 2026
  Worked on improving the quality of the GeoPulse Kolkata dataset. Added duplicate review flags using `duplicate_status` and `duplicate_group` columns while preserving all 347 original records. Identified 7 records across 3 potential duplicate groups for further investigation. Also reviewed the street-name standardisation report and identified entries requiring manual verification.

 # What I learned:
- Duplicate detection and data validation.
- Using Pandas to organise geographical data.
- Street-name standardisation.
- Identifying records that require manual verification.

### 18th november 2026
  Continued high-priority spatial analysis in GeoPulse. Checked distances between selected locations and nearby roads and compared the original street information with the nearest road results. Identified Acharya Jagadish Chandra Bose Road, Collin Street and Mirza Ghalib Street as nearby roads during the inspection. Completed the spatial review and exported the results as `GeoPulse_High_Priority_Spatial_Review.csv`. Started inspecting original OpenStreetMap records for verification.

  ### 19th november 2026
Continued GeoPulse spatial validation . Inspected original OpenStreetMap records for Red Arrow Residency, Taj Ladge and Desires. Verified their OSM IDs, addresses, coordinates, tags and record history. Compared the original source information with the spatial analysis results and updated the high-priority review report. All three records were verified, while unresolved discrepancies were retained for further investigation without applying any corrections.

### 20th november 2026
Continued working on GeoPulse by completing Steps 31–35. Prepared a spatial quality summary and an Excel assessment report for the selected high-priority locations. Performed a dataset health check on the original, working, business and roads datasets. Analysed the Shop, Amenity and Tourism categories and identified missing category values. Created a combined `main_category` column by applying a priority-based classification method. Successfully classified all 347 records into 57 categories with zero unclassified records and reviewed the combined category distribution.
# What I learned
- How to check dataset dimensions and data health.
- How to analyse business categories using Pandas.
- How to identify missing category information.
- How to understand OpenStreetMap tags such as shop, amenity and tourism.
- How to summarise geographical data for further analysis.

### 21st november 2026
Continued the GeoPulse project by completing next part. Analysed the combined business categories and created a horizontal bar chart showing the top 15 categories. The most frequent categories included restaurants (70), hotels (55) and fast food (42). Also created a donut chart showing the business category composition of Park Street, Kolkata, displaying the top five categories separately and grouping the remaining categories as Other categories. Added percentage labels and reviewed the completed visualisations.
# What I learned
1. How to identify the top business categories using Pandas.
2. How to create horizontal bar charts for category comparison.
3. How to create donut charts for category composition.
4. How to calculate and display percentage distributions.
5. How to communicate geographical business patterns through visualisation.

### 22nd november 2026
Continued working on GeoPulse by Created a business location and road network map using 347 OpenStreetMap location records and 325 road features. Saved the output as `GeoPulse_Business_Location_Road_Map.png`. Then created a colourful category-based map showing the top 8 business categories separately and grouping the remaining categories as Other categories. Compared the geographical distribution of different business types and saved the visualisation as `GeoPulse_Colourful_Category_Map.png`.
# What I learned
1. How to overlay business locations on a road network.
2. How to create geographical maps using Python.
3. How to visualise different business categories using colours.
4. How to identify geographical concentration and distribution patterns.
5. How to communicate spatial analysis results through maps.

# 24th november 2026
Work completed:
- Created a Kernel Density Estimation (KDE) heatmap using 347 business-location records.
- Analysed the geographical concentration of businesses.
- Used colour intensity to identify areas with higher and lower estimated business density.
- Generated and saved the heatmap.
Output: GeoPulse_Business_Density_Heatmap.png

# 25th november 2026
Work completed:
- Identified the peak location from the KDE density surface.
- Extracted its projected coordinates and converted them into latitude and longitude.
- Identified the nearest road using spatial distance analysis.
  
**Peak density location
15.53 m
Distance to nearest road
Detail	Result
Latitude	22.552946
Longitude	88.352981
Nearest road	Mirza Ghalib Street
Road type	Secondary
Distance	15.53 metres

Output: GeoPulse_Peak_Density_Location.csv

working on GeoPulse by completing by generating a KDE-based business density heatmap using 347 geographical records to identify areas of higher business concentration. Identified the peak density location at latitude 22.552946 and longitude 88.352981. Through nearest-road analysis, found Mirza Ghalib Street (secondary road) at a distance of 15.53 metres. Saved the peak location details in `GeoPulse_Peak_Density_Location.csv` and created a visualisation showing the density peak, nearest road and connecting distance in `GeoPulse_Peak_Density_Map.png`.

# What I learned
1. How Kernel Density Estimation (KDE) identifies geographical concentration patterns.
2. How to identify peak density coordinates.
3. How to convert projected coordinates into latitude and longitude.
4. How to find the nearest road using spatial analysis.
5. How to visualise density peaks and road proximity on a map.

# 28th november 2026
Work completed:
- Matched the 347 business records with their nearest roads.
- Created a nearest_matches dataset.
- Verified that the dataset contained 347 rows and 164 columns.
- Extracted road names associated with business locations.
- Analysed the number of businesses associated with different roads.

  # 30th november 2026
  - Prepared a chart showing the top 15 roads by business count.
- Compared business distribution across different roads.
- Saved the visualisation as:
GeoPulse_Top_15_Business_Roads.png

# Business Distribution by Road Type
   Work completed:
- Analysed business locations according to their nearest road type.
- Grouped the 347 locations by road classification.
- Calculated the number of businesses associated with each road type.
- Created a distribution chart.
Results:
Road type	Locations
Secondary	143
Tertiary	83
Residential	46
Primary	26
Service	26
Secondary link	23

Output: GeoPulse_Road_Type_Distribution.png

# 1st december 2026
Work completed:
- Created a cross-tabulation between business categories and road types.
- Analysed how different business categories are distributed across road classifications.
- Created a heatmap to visualise the relationship.
Important results:
Business category	Secondary	Tertiary	Residential
Restaurant	34	22	9
Hotel	16	15	6
Fast food	14	12	10

Output: GeoPulse_Category_RoadType_Heatmap.png.

# 2nd december 2026
Work completed:
- Created a cross-tabulation named road_category_counts.
- Organised 347 business locations across 57 business categories.
- Calculated category counts for individual roads.
- Started identifying the dominant business category for each road.
- Calculated the dominant category count and total business locations per road.
- Sorted the results by total business locations.
Main objective: Understand which types of businesses dominate different roads in the Kolkata study area.

# 3rd december 2026
Performed Business Concentration Pareto Analysis for the GeoPulse project. Used road-wise business distribution data to rank roads by the number of mapped business locations. Calculated cumulative counts and cumulative percentages to understand how businesses are concentrated across the study area. Applied the Pareto principle to prepare for identifying the roads accounting for approximately 80% of mapped business locations.Identified the roads accounting for approximately 80% of mapped business locations through Pareto analysis. Out of 59 analysed roads, 19 roads covered 279 out of 347 business locations, representing 80.40% of the total dataset. This helped identify the roads with the highest concentration of mapped businesses in the study area.

# 4th december 2026
Work Completed:
Performed a detailed analysis of the 347 mapped business locations to understand the distribution of business categories across the selected Park Street study area in Kolkata.

Technical Details / Results:
- Analysed 57 business categories.
- Restaurants: 70 (20.17%).
- Hotels: 55 (15.85%).
- Fast-food outlets: 42 (12.10%).
- The three largest categories represented approximately 48.13% of all mapped locations.
Key Finding:
Food and hospitality-related businesses form a significant part of the mapped commercial landscape.

What I Learned:
Learned how to use Python and Pandas for category-wise aggregation, frequency analysis and percentage calculations.

# 5th december 2026
Work Completed:
Created a visual representation of the business category distribution to make the analytical findings easier to understand and interpret.

Technical Details:
- Used Python for data visualization.
- Generated a horizontal bar chart showing the top 15 business categories.
- Compared category-wise business counts.
- Saved the chart as GeoPulse_Top_15_Category_Analysis.png.
- Exported the visualization at 300 DPI for high-quality reporting.
Key Finding:
Restaurants, hotels and fast-food outlets were among the most prominent business categories in the study area.

What I Learned:
Learned how to convert analytical results into clear visual insights using Python charts.
###
Work Completed:
Consolidated the key findings from business category analysis and road-wise distribution to understand the commercial concentration across the Park Street study area.

Technical Details / Results:
- Total mapped business locations: 347.
- Food and hospitality-related locations: 167 (48.13%).
- Top 5 roads contained 161 locations (46.40%).
- Top 10 roads contained 216 locations (62.25%).
- Analysed 59 unique nearest roads.
- All 347 business locations received a nearest-road match.
- Most common road types included secondary (143), tertiary (83) and residential (46).
Key Finding:
Business locations were concentrated along a relatively small number of roads, with the top 10 roads accounting for 62.25% of mapped locations.

What I Learned:
Learned how to combine category-wise and road-wise findings to identify spatial patterns in commercial activity.
