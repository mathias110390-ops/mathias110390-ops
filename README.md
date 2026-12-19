# David Gómez Segredo

Fleet monitoring and compliance analytics for tuna and Caribbean fisheries, from dockside records to satellite data. Based in Venezuela.

I have spent 13 years in the field and in management: 8 in Los Roques, 2 in La Guaira and 3 at the fisheries ministry headquarters in Caracas. I have done sampling, inspections, censuses and work with fishing communities, and I have coordinated teams, permits and regulations. Because of that work in the field, I know what a landing record looks like when it is wrong, and most of my analysis starts there.

- Coordinator, Industrial Fisheries Directorate. Alternate delegate to ICCAT (SCRS, 2025 and 2026)
- Stock assessment (Catch-MSY, LBSPR, Kobe plots), CPUE standardization, fleet auditing
- R (dplyr, ggplot2, Shiny, officer), SQL (BigQuery), Python, automated Word and Excel reports, geospatial analysis (GeoPandas, Folium)

## Projects

**Fishing Removal Calculator** ([code](https://github.com/mathias110390-ops/fishing-removal-calculator) · [live app](https://e8jvsj-david-gomez.shinyapps.io/calculadora-remocion-zona-central/))
An R/Shiny app that converts landed biomass into number of fish for blue marlin, white marlin, sailfish and skipjack in Venezuela's central zone. It uses local biometric data (17,735 measured fish, 2024 to 2026) instead of Atlantic-wide averages, reports the uncertainty of each estimate, and estimates fish length from weight.

**Fleet audit pipeline** ([code](https://github.com/mathias110390-ops/fleet-audit-demo))
R scripts that audit an industrial tuna fleet from four buttons: trip records against set logs, fuel in the tank, vessel category by total engine power, positions on land, and AIS activity from Global Fishing Watch. I use it with real data at work: each run went from about 8 hours by hand to 4 minutes, so the fleet is now audited three times a week. The public demo runs the same scripts on a made-up fleet with 8 problems planted on purpose, and the README shows where each one is caught.

**ICCAT and IATTC catch explorer** ([live page](https://mathias110390-ops.github.io/iccat-iattc-explorer/) · [code](https://github.com/mathias110390-ops/iccat-iattc-explorer))
A web page to explore the public nominal catch data of ICCAT (Atlantic, 1950 to 2024) and IATTC (eastern Pacific, 1918 to 2025) by country, species, gear and year, and to compare the same species in both oceans. R scripts download the official files and prepare the data, so anyone can update it.

**Yellowfin CPUE index, eastern Pacific purse seine** ([code](https://github.com/mathias110390-ops/iattc-yft-cpue))
A standardized catch-per-set index for yellowfin tuna in dolphin-associated sets, 1975 to 2025, built in R with a delta-lognormal model (year, month and area) on IATTC public data. A second part looks at the Venezuelan flag: about 6% of the sets and 11% of the yellowfin in the last ten years.

**Longline fishing and ocean conditions in the Caribbean, 2020 to 2025** ([interactive map](https://mathias110390-ops.github.io/caribbean-longline-oceanography/) · [code](https://github.com/mathias110390-ops/caribbean-longline-oceanography))
Where and when the drifting longline fleet works in the Caribbean, and in what water. It crosses Global Fishing Watch apparent fishing effort with NOAA sea surface temperature, chlorophyll-a, thermal fronts and depth, cell by cell (0.25°) and month by month. Venezuela accounts for 60% of the AIS-detected longline hours. Effort concentrates in water of 27 to 28.5 °C, 0.15 to 0.8 mg/m³ chlorophyll and 2,000 to 5,000 m depth. In leave-one-year-out tests the environment predicts where effort will be (AUC 0.85) as well as the fleet's own habits (0.86), and both together reach 0.93.

## Certifications

- Ecosystem Approach to Fisheries; Sustainable Tuna Fisheries Management, FAO eLearning Academy (2026)
- Advanced Biostatistics, Universidad del Zulia (2025)
- Kaggle (2026): [Geospatial Analysis](certificados/Kaggle_Geospatial_Analysis_Certificate.png), [Intermediate Machine Learning](certificados/Kaggle_Intermediate_Machine_Learning_Certificate.png), [Pandas](certificados/Kaggle_Pandas_Certificate.png), [Data Visualization](certificados/Kaggle_Data_Visualization_Certificate.png), [Intro to Machine Learning](certificados/Kaggle_Intro_to_Machine_Learning_Certificate.png), [Data Cleaning](certificados/Kaggle_Data_Cleaning_Certificate.png), Advanced SQL, Intro to SQL

## Contact

mathias110390@gmail.com · [CV (Spanish)](CV_David_Gomez_Segredo_ES_publico.pdf)

Open to consulting and remote work on fleet monitoring, IUU compliance, traceability and fishery improvement projects.
