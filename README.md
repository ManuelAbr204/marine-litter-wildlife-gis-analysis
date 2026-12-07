# Danger Zones at Sea — Marine Litter and Wildlife in European Coastal Waters

**University GIS group project | Environmental Informatics, HTW Berlin | ArcGIS Pro**

This repository documents a GIS-based spatial analysis of areas where reported marine litter and marine wildlife observations overlap along European coasts. The project was completed in **ArcGIS Pro**, not as a Python or standalone software application.

![Project poster preview](poster-preview.png)

## Research question

Where do high reported litter densities and high concentrations of wildlife sightings overlap in European coastal waters, and which of these areas may require closer examination for conservation?

## Methods

The project poster describes the following workflow:

1. **Data preparation:** Process marine litter observations from the OSPAR Commission and wildlife sightings from OBIS / Duke Marine Geospatial Ecology Lab sources, including geographic and temporal filtering.
2. **Spatial reference:** Standardize spatial datasets to **ETRS89-LAEA**, an equal-area coordinate reference system suitable for regional comparison.
3. **Wildlife observations:** Analyze selected seabird and marine-mammal sightings, including a coastal-distance filter.
4. **Density estimation:** Compare **Thiessen (Voronoi) polygons** with **Kernel Density Estimation (KDE)** to identify concentrations of observations.
5. **Spatial overlay:** Reclassify relative density surfaces and overlay them with litter-density categories to create an **exploratory risk index from 0 to 16**.
6. **Cartographic communication:** Present methods, maps, and limitations in a scientific poster.

The work involved approximately **2.5 million records** according to the project poster; this is a project-level figure, not a claim about a personal programming contribution.

## Findings and interpretation

The poster highlights overlap zones in parts of the waters around the British Isles, the North Sea, and the Adriatic. Results reflect the **distribution of available observations** and should not be interpreted as a validated prediction of actual wildlife harm.

**Important limitations:** Observation effort and monitoring coverage are uneven. Areas without records are not necessarily safe, and the two density methods use different classification schemes. Consequently, the risk-index maps are exploratory and should not be treated as directly comparable across every panel.

## Tools and skills demonstrated

- ArcGIS Pro
- Coordinate reference systems and data harmonization
- Spatial filtering and geoprocessing
- Kernel Density Estimation (KDE)
- Thiessen / Voronoi polygons
- Spatial overlay and raster map algebra
- Cartography and communication of methodological uncertainty

## Deliverables

- [`Danger-Zones-at-Sea.pdf`](Danger-Zones-at-Sea.pdf) — original scientific group poster
- [`poster-preview.png`](poster-preview.png) — browser-friendly poster preview

**This is a documentation portfolio, not a runnable application.** The original ArcGIS Pro project files and full underlying datasets are not included. The analyses therefore cannot be reproduced from this repository alone.

## Project team and individual contribution

**Project team:** Jan Wedemeier, Reuben Sugianto, Manuel Abram (as credited on the poster).

**Individual contribution (Manuel Abram):** Data preparation and Kernel Density Estimation (KDE) in ArcGIS Pro. This included preparing spatial input data for analysis and working on density-based hotspot mapping. Other workflow elements and the scientific poster reflect the contributions of the project team as a whole.

## Data sources and attribution

- OSPAR Commission — marine litter observations (as cited on the original poster)
- OBIS / Duke Marine Geospatial Ecology Lab — marine species observations (as cited on the original poster)

Data are not redistributed here. Consult the respective providers for current licensing, citation, access, and reuse conditions.

## Reuse and licensing

No open-source license is granted for the original group poster or other project materials by the presence of this repository. Please contact the respective contributors before reusing them.
