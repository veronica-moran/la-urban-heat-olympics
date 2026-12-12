# Examining Surface Temperatures Around LA 2028 Olympic Facilities

![Rio Olympics. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Palisades_Playa_Vista.jpg)](images/olympics.jpg){width=90%}

## Purpose

This repository contains an exploratory spatial analysis of land surface temperatures surrounding 19 facilities that will be used during the 2028 Los Angeles Olympic and Paralympic Games. Landsat 8 surface temperature data were used to calculate mean surface temperatures within 500 meters of each facility and compare them to the Los Angeles urban area average. The analysis maps and compares these temperature differences to identify facilities that may benefit from heat mitigation efforts.

## Data

**Data Access**

US urban area boundaries were obtained from the [U.S. Census Bureau's 2026 TIGER/Line Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html).

The LA28 facilities dataset was accessed through EDS 220 [Google Drive](https://drive.google.com/drive/u/1/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP).

Landsat Collection 2 Level 2 surface temperature data were accessed remotely through the [Microsoft Planetary Computer catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).

**Data Organization**

```         
la-urban-heat-olympics/
├── README.md
├── la-urban-heat-olympics.ipynb
├── .gitignore
├── data/
│   ├── tl_2026_us_uac20.zip
│   └── la28-facilities.csv
└── images/
```

**Libraries:**

``` python
import os
import contextily as ctx
import geopandas as gpd
import matplotlib.pyplot as plt
import pandas as pd
import planetary_computer
import pystac_client
import rioxarray as rioxr
from shapely.geometry import shape
```

**Project Variables**

- LA28 venue name (`la28_venue_name`)
- Facility location (`lat`, `lon`, `geometry`)
- Land surface temperature asset (`lwir11`)
- Surface temperature in degrees Celsius (`temp_c`)
- Mean surface temperature within 500 meters of each facility (`mean_temp`)
- Mean surface temperature of the Los Angeles urban area (`urban_mean`)
- Difference from the urban average surface temperature (`temp_diff`)

**Data Cleaning and Processing**

The urban areas dataset was subset to the Los Angeles–Long Beach–Anaheim urban area, and facility latitude and longitude coordinates were converted into point geometries. Both datasets were reprojected to match the surface temperature raster CRS (EPSG:32611). No-data values were masked, and the raster was clipped to the urban area. Raster values were converted to degrees Celsius using the scale factor and offset obtained from the raster metadata.

A function was developed to create 500-meter buffers around individual facilities, clip the raster, and calculate mean surface temperatures. The function was applied to all 19 facilities using a for loop. The urban mean surface temperature was subtracted from each facility's mean to calculate differences from the urban average.

## Author

Veronica Moran

Master of Environmental Data Science (MEDS), UC Santa Barbara

## References

\[1\] U.S. Census Bureau. (2026). *2026 TIGER/Line shapefiles: 2020 Census urban areas* \[Data set\]. (https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)

\[2\] *LA28 facilities* EDS 220 course materials. Galaz García, C. (2026). EDS 220: Working with environmental datasets. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

\[3\] Earth Resources Observation and Science (EROS) Center. (2020). *Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2* \[Data set\]. U.S. Geological Survey. (https://doi.org/10.5066/P9OGBGM6)

\[4\] Microsoft Planetary Computer. *Landsat Collection 2 Level-2*. (https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2)

\[5\] Esri. (n.d.). *World Imagery* \[Basemap\]. (https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9)

Image: [Rio 2016](https://commons.wikimedia.org/wiki/File:Rio_2016._a33_29_(28872581796).jpg) by Jonas de Carvalho, licensed under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), via Wikimedia Commons.*