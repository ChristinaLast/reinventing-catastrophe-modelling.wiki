> Catastrophe modelling relates natural disasters to future pay-outs. With the advent of climate change, however, nature is no longer behaving like it used to, and past data is becoming less predictive of future events. We also have less historic data than we’ve ever had – emerging environmental phenomenon such as wildfires are thus named because they haven’t previously happened at this scale of loss. Many are trying to solve this problem by harvesting ever more data on the physical characteristics of buildings through satellite imagery and LIDAR technology. We believe this methodology is fundamentally flawed: the best indicators of housing integrity are not visible externally (and thus not obtainable through satellite imagery, no matter the resolution quality) whilst deteriorating building quality is not what is driving increasing insured losses – changes in urbanisation and socioeconomic factors are. This project is looking to revolutionalise catastrophe modelling by using machine learning, big data and cutting-edge demographic research to build new methods for property damage estimation based on a deep understanding of the urban environment rather than purely physical building characteristics.

> - Suppose our "holy grail" (HG) solution for property loss estimation involves an exhaustive catalogue of cross-peril adaptation strategies for every residential property in the developing world combined with data detailing the level of risk reduction achieved.
> - What sort of approaches could we explore in order to make the HG(s) possible?

## 🗺️ EPIC 1. Extract crowdsourced information on all residential properties in the developing world using technologies such as OSM and [OSMnx](https://github.com/gboeing/osmnx)
- Develop methods and measures for  Acquiring, Constructing, Analyzing, and Visualizing Complex Street Networks and Urban Form for **every** property in developing urban environments.
  - Recent [research](https://www.pnas.org/content/117/4/1941) suggests that not only is the severity of catastrophic events associated with the size of the hazard, but also the level of [unchecked urban sprawl](https://www.theguardian.com/world/2017/sep/02/flood-waters-rising-urban-development-climate-change) onto high-risk locations such as floodplains or unstable hillslopes.
- Using geospatial querying extract all socio-demographic and economic information (e.g. census data) and match with the lowest level of geographic granularity
  - [Experiments](https://ieeexplore.ieee.org/document/4747230) show the use of cluster analysis and building separate models for different groups of clients improve significantly the accuracy of classification. 
- Potential methods (to be calculated pre and post-catastrophe): 
  - Calculate and visualize shortest-path routes that minimize distance
  - Calculate travel time (for every transportation mode), elevation. 
  - Visualize travel distance and travel time with isoline and isochrone maps
  - [Network-based clustering](https://geoffboeing.com/2018/04/network-based-spatial-clustering/) to identify network-constrained resources available

## :derelict_house: EPIC 2. Extracting Google Streetview images and using supervised learning to assess pre and post-catastrope loss estimation
- (Unlabelled) Training data ([>48,000 images pre-and post Japanese Tsumani](https://www.miraikioku.com/en/)) from pre-and post the Japanese earthquake in 2011
  - Hire Loss adjusters and civil engineers to label:
    - The construction material of the building
    - The value of the building precatastrophe
    - The damage incurred in the building images (exterior, interior and contents if possible)
    - The amount paid (and % of value lost) in insurance (per damage). 
- Experiment with labelled [image datasets](https://data.mendeley.com/datasets/8by7r5szcn/1) containing information on building attributes for hazard (seismic) performance, and [pre-trained models](https://arxiv.org/pdf/1807.07155.pdf) which predict house value from streetview images. 
- Combine the loss-adjusted labels from Japanese tsunami and pre-catastrophe valuation labels, build a supervised machine learning classification algorithm to assess potential property damage given a pre-catastrophe streetview building image.
  -  Develop [vulnerability curves](https://www.sciencedirect.com/science/article/abs/pii/S2352710220335646) to assess potential damage for a given geohazard (for different severity levels) for each individual building given:
     - Streetview image of building 
     - `Lat`, `Lon` location of the building centroid
     - Satellite data for the pixel containing the centroid (at lowest resolution possible) for the geohazard-related variables.

## 📡 EPIC 3. Use Machine learning techniques to build a catastrophe model using real-time satellite data
- [Recent studies](https://www.nature.com/articles/s41598-020-69233-2) indicate that using machine learning techniques on satellite has been successful in predicting geohazard severity.
- Capture real-time satellite data from [Google Earth Engine](https://developers.google.com/earth-engine/datasets) for relevant environmental, socio-demographic and economic variables:
  - 🔥 [Fire burn area classification](https://developers.google.com/earth-engine/datasets/catalog/ESA_CCI_FireCCI_5_1)
  - 👥 [Demographic characteristics](https://developers.google.com/earth-engine/datasets/catalog/CIESIN_GPWv411_GPW_Basic_Demographic_Characteristics)
  - :world_map: [Land cover classification](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_Landcover_100m_Proba-V-C3_Global)
    - Derived land use classification based on satellite imagery this [paper](https://www.mdpi.com/2072-4292/13/15/2908)
  - :cityscape: [Human modification](https://developers.google.com/earth-engine/datasets/catalog/CSP_HM_GlobalHumanModification)
  - :chart_with_upwards_trend: [Climate data](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_MONTHLY?hl=en#bands)
  - :earth_africa: [Satellite Imagery](https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C01_T1)
  - :sun_behind_rain_cloud: [Weather data](https://developers.google.com/earth-engine/datasets/catalog/NOAA_NWS_RTMA)
  - :night_with_stars: [Nighttime light](https://developers.google.com/earth-engine/datasets/catalog/NOAA_GFS0P25)
    - [Paper](https://www.mdpi.com/2072-4292/13/2/314) showing "night-time" economy decrease in tourism locations in developing urban environments during COVID-19 lockdowns. Similar approach going be used for post-hazard economic analysis.
  - :mountain_snow: [Elevation data](https://developers.google.com/earth-engine/datasets/catalog/CSP_ERGo_1_0_Global_ALOS_mTPI?hl=en)
- Gain access to pre-trained models for catastrophe simluation (such as [flood modelling](https://www.fathom.global/fathom-global))
- Use time-series machine learning analysis to develop catastrophe risk predictions for:
  - specific time periods
  - specific hazards
  - specific geographic locations