# **PA2 | Bryophyte Diversity and Composition Changes over 24 Years Using Swiss Biodiversity Monitoring Data**
## **Project Description**

This repository contains the analysis code and documentation for studying bryophyte diversity and composition changes over the past 24 years using the Z9 indicator data from the Swiss Biodiversity Monitoring (BDM).  
This project was conducted as part of the PA2 course at ZHAW.

![](outputs/plots_paper/fig-spatial_distribution_plot.png)

## **Repository Structure**

```
pa2-bryophytes-public/
│
├── analysis.qmd                # Main research document containing the full analysis
├── plots.qmd                   # File for creating plots
├── bibliography.bib            # Bibliography references
├── report.pdf                  # Final rendered report with titlepage
├── README.md                   # This file
│
├── outputs/                    # Analysis and plot outputs
│   ├── glm_trend_summary.csv
│   ├── species_list.csv        # Unique species list
│   ├── plots_analysis/         # Plots for analysis
│   └── plots_paper/            # Plots for report (actually nice)
│
└── assets/                     # Spatial data and shapefiles (used for plotting)
    ├── biogeographische_regionen_2056.shp/
    ├── swissboundaries3d_2025-04_2056_5728.shp/
    └── swissTLMRegio_Product_LV95/
```

## **Data**

No data gets provided through the repo.

Data might be handed out by contacting BDM directly:
https://biodiversitymonitoring.ch/index.php/de/

## **Requirements**

- R (version 4.4.0 or higher)
- Quarto
- R packages: tidyverse, glmmTMB, ggeffects, DHARMa, broom, sf, ggplot2, ggsci, extrafont, knitr, readxl (excact version see in the report)