# Maps, Dashboards and Visual Analysis

GIS and data-visualization work in ArcGIS Pro, Tableau, R Shiny and Looker Studio: campus traffic studies, energy siting, health-care access, elections, public health and more. Most of it began as coursework and applied projects at Clarkson University.

| | |
|---|---|
| ![Drive times from hospitals across New York](previews/hospital_drive_times.jpg) | ![Energy generation sources in New York State](previews/nys_energy_sources.jpg) |
| **Hospital drive times.** Shortest travel times from hospitals across northern New York. | **NYS energy sources.** Every power plant by fuel type, 42,458 MW installed in total. |
| ![Land cover classification of New York State](previews/nys_land_cover.jpg) | ![Candidate solar sites](previews/solar_site_selection.jpg) |
| **NYS land cover.** Classified land cover with a share-of-area breakdown. | **Solar site selection.** Candidate solar parcels, with the top-ranked site for a hybrid installation highlighted. |
| ![US storm reports per square mile](previews/us_storm_reports.jpg) | ![Spotify trends dashboard](Spotify/Image_1.png) |
| **US storm reports.** Storm reports per square mile across the contiguous US. | **Spotify trends.** Energy, acousticness, loudness and speechiness of the 30 most popular artists, in Tableau. |

## Projects

| Project | Tools | Where |
|---|---|---|
| NYC bike lanes and expansion | ArcGIS Pro, StoryMaps | [StoryMap](https://storymaps.arcgis.com/stories/ddb6f4c98eeb4a3e968061438158252b) |
| Clarkson traffic and parking study | MetroCount, UAV surveys, YOLOv8, Looker Studio | [Report](Clarkson%20Parking%20and%20Traffic%20Data%20Collection%20Phase%202.pdf), [Phase 1](https://lookerstudio.google.com/s/m10GuqyP79E), [Phase 2](https://lookerstudio.google.com/s/qXqG17wiNhE) |
| GIS analyses (routing, classification, siting) | ArcGIS Pro, Spatial Analyst, ModelBuilder | [GIS_Visualizations](GIS_Visualizations/) |
| US Election 2020 by county | ArcGIS Pro | [Elections_US_2020](Elections_US_2020/) |
| Flu vaccine availability | Tableau | [Flu_Dashboard](Flu_Dashboard/) |
| Philadelphia police complaints | R, Shiny, ggplot2 | [PPC_Dashboard](PPC_Dashboard/) |
| Spotify trends, 1920 to 2020 | Tableau | [Spotify](Spotify/) |
| Assorted R and Tableau studies | R, Tableau | [Tableau_and_R_Random](Tableau_and_R_Random/) |

## Project notes

### NYC Bike Lanes & Expansion StoryMap
**Technologies:** ArcGIS Pro, StoryMaps

Explore the **NYC Bike Lanes & Expansion** StoryMap, which provides an in-depth analysis of New York City's bike lane infrastructure and its growth over time. This interactive narrative combines maps, data, and insights to highlight the city's efforts in promoting cycling as a sustainable mode of transportation.

The primary objective of this project is to create a comprehensive overview of NYC's current bike lane infrastructure, assess its connectivity and coverage, and propose new lanes to fill existing gaps.

The specific goals include:

- Creating a detailed map of NYC's existing bike lanes.
- Analyzing connectivity gaps in the current bike lane network.
- Proposing new bike lanes to improve safety and accessibility.
- Identifying areas for potential expansion based on traffic incident reports and population data.

**Access the StoryMap here:** [NYC Bike Lanes & Expansion](https://storymaps.arcgis.com/stories/ddb6f4c98eeb4a3e968061438158252b)

### Clarkson University Traffic & Parking Analysis
**Technologies:** UAV Drone Surveys, YOLOv8, Looker Studio, GIS

This project analyzed **Clarkson University's traffic patterns** using **MetroCount devices** and **UAV drone surveys** to improve **parking utilization and safety routes**.

**Phase 1 and Phase 2 analysis:**

- **Traffic Flow:** Analyzed vehicle movement across entrances/exits.
- **Parking Utilization:** Used **YOLOv8** for **automated car detection** in parking lots.
- **Looker Studio Dashboard:** Interactive dashboard for campus safety officials.
- **Safety & Peak Hour Optimization:** Identified congestion points and improved parking distribution.

**Dashboard Links:**
- [Report](Clarkson%20Parking%20and%20Traffic%20Data%20Collection%20Phase%202.pdf)
- [Traffic Dashboard - Phase 1](https://lookerstudio.google.com/s/m10GuqyP79E)
- [Traffic Dashboard - Phase 2](https://lookerstudio.google.com/s/qXqG17wiNhE)

### Advanced GIS Visualizations
**Technologies:** ArcGIS Pro, GIS Analysis, Spatial Modeling

This repository includes a variety of **GIS-based spatial analyses** in **ArcGIS Pro** covering diverse topics:

**Geospatial Analyses & Mapping Projects:**
- **Geocoding & Georeferencing** – Mapping addresses and satellite imagery alignment
- **Network Analysis** – Modeling optimal routes and shortest paths
- **Supervised Classifications** – Land cover classifications based on satellite imagery
- **CAD Import Alignments** – Engineering-related geospatial CAD integrations
- **Destination Cost Matrices** – Cost-distance mapping for accessibility analysis
- **Energy Sources in NYS** – Renewable energy suitability analysis
- **Wind Power Site Selection** – Identifying ideal wind energy locations
- **NYS Road AADT Classifications** – Analyzing Annual Average Daily Traffic
- **NYS Road Safety Classifications** – Identifying high-risk road segments
- **US Storm Report Classification** – Analyzing storm reports and impacts

**Tools Used:** ArcGIS Pro, Spatial Analyst, Model Builder, Python for ArcPy

**Folder** : [GIS_Visualizations](GIS_Visualizations/)

### US Election 2020 GIS Visualization
**Technologies:** ArcGIS Pro, Geospatial Analysis

This project visualizes the **2020 U.S. Presidential Election** results at the **county level**. The GIS maps highlight **Democratic vs. Republican strongholds** using:

- **3D Extrusion Mapping** for **vote density visualization**
- **Choropleth Maps** displaying **geopolitical trends**
- **Spatial Analysis** of voting distribution

**Tools Used:** ArcGIS Pro

**Folder** : [Elections_US_2020](Elections_US_2020/)

### Flu Vaccination Monitoring Dashboard
**Technologies:** Tableau

A comprehensive **Flu Vaccination Tracking Dashboard** built using **Tableau**, analyzing **vaccine availability across the U.S.**

- **Key Features:**
- **Supply Density Analysis:** Identifies areas with vaccine shortages
- **Shot Type Distribution:** Visualizes different flu shots available
- **Provider Insights:** Evaluates supply levels and provider efficiency

**Data Source:** [CDC Flu Vaccination Data](https://data.cdc.gov/Flu-Vaccinations/Vaccines-gov-Flu-vaccinating-provider-locations/bugr-bbfr)

**Folder** : [Flu_Dashboard](Flu_Dashboard/)

### Philadelphia Police Complaints Dashboard
**Technologies:** R, Shiny, ggplot2

A **Shiny app** dashboard built in **R Studio** to analyze **Philadelphia police complaints**.

- **Features:**
- **Monthly Complaint Trends**
- **Disciplinary Findings Breakdown**
- **District-wise Complaint Insights**

**Dynamic & Static Components** for interactive exploration

**Folder** : [PPC_Dashboard](PPC_Dashboard/)

### Spotify Trends Analysis (1920-2020)
**Technologies:** Tableau

Analyzes **100 years of Spotify music trends**, focusing on:
- **Danceability vs. Energy** across genres
- **Popularity Trends** of artists
- **Explicit Song Trends Over Time**
- **Music Genre Evolution**

**Data Source:** [Spotify Dataset on Kaggle](https://www.kaggle.com/code/varunsaikanuri/spotify-data-visualization/input)

**Folder** : [Spotify](Spotify/)

### Miscellaneous Data Visualizations
Includes multiple **data visualization projects** in **R and Tableau** across diverse datasets:

**Stock Market Analysis** - Trends in market fluctuations
**Organ Donation Statistics** - Insights into donation patterns
**Cereal & Food Nutrition** - Health impact analysis
**Baseball Metrics** - Performance evaluation of players
**Superstore Sales** - Business analytics insights

**Folder** : [Tableau_and_R_Random](Tableau_and_R_Random/)

---

Kranthi Chaithanya Thota · [LinkedIn](https://www.linkedin.com/in/kranthi-chaithanya-thota/) · [kc-3000.com](https://kc-3000.com)
