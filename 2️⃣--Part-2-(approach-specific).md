> The efficacy of adaptation strategies is, amongst other variables, a function of socioeconomic factors and urbanisation. One HG approach we are exploring is a best- in-class, plug and play vulnerability curve library. In order to make the vulnerability curves best-in-class, we will be developing a new methodology which combines socioeconomic data with physical property data (partially inspired by this paper).
> - What would you suggest as the product roadmap for developing this product to Proof of Concept (PoC)? PoC outcomes would include having a searchable database of adaptation strategies with a defined relationship to risk (i.e. adaptation strategy A will reduce risk B by C % on property D). Please specify timelines, a potential architecture and the level of resources (including skillsets) necessary.
> - Some major features that we are looking to derive include population density, relative level of urbanisation and house value. From where would you suggest we derive these features and using which methods? Are there any considerations about data cleaning or file formats/sizes that you'd like to flag upfront?

## Proof of Concept (PoC)?
Please see this this [wiki page](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/wiki/1%EF%B8%8F%E2%83%A3--Part-1-(general)) for stage-specific outcomes that would achieve PoC objectives.

### :hourglass_flowing_sand: Timeline
The achievement of these technical objectives would be completed through two-week long [sprints](https://www.atlassian.com/agile/scrum/sprints). The current EPICS and associated sprints suggest a PoC model for "best-in-class" vulnerability curves would be deliverable within a **6-month development plan**.  

### 🧱 EPIC 0 - Project Setup (3 * 2 week sprints):
  - [ ] **Sprint 1**: Complete Data model. See [here](https://dbdiagram.io/d/612aa49b825b5b0146e912f1) for data model diagram (WIP).
  - [ ] **Sprint 2**: Setup subscription and migrate data model to chosen cloud storage provider.
  - [ ] **Sprint 3**: Setup DevOps tools for CI/CD, Configuration management, logging.

### 🗺️ [EPIC 1](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/wiki/1%EF%B8%8F%E2%83%A3--Part-1-(general)#%EF%B8%8F-stage-1-extract-crowdsourced-information-on-all-residential-properties-in-the-developing-world-using-technologies-such-as-osm-and-osmnx) (4 * 2 week sprints): 
  - [ ] **Sprint 1**: Build a pipeline to extract building footprints, calculate their centroids and their nearest associated point on the road network (see WIP pipeline [here](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/blob/main/reinventing_catastrophe_modelling/src/generate_building_centroids.py)).
  - [ ] **Sprint 2**: Calculate travel times based on nearest associated point for multiple travel modes to critical facilities (elements of the infrastructure that support essential services in a society). They include such things as:
     - transport systems
     - air and sea ports
     - electricity
     - water and communications systems
     - hospitals and health clinics
     - centres for fire, police and public administration services.
 - [ ] **Sprint 3**: Using neighourhood clustering techniques identify buildings/clusters of facilities that will be cut off given meterological geohazard occurance (e.g. storm/flooding and fire events).
 - [ ] **Sprint 4**: Generate [centrality statistics](https://geoffboeing.com/2018/01/urban-street-network-centrality/) to identify if building is located in a neighbourhood classified as "urban sprawl"

### 🏚️ [EPIC 2](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/wiki/1%EF%B8%8F%E2%83%A3--Part-1-(general)#derelict_house-stage-2-extracting-google-streetview-images-and-using-supervised-learning-to-assess-pre-and-post-catastrope-loss-estimation) (9 * 2 week sprints):
  - [X] **Sprint 1**: Image download module and relationship with each building centroid (implemented [here](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/blob/main/reinventing_catastrophe_modelling/src/get_google_streetview.py)).
  - [ ] **Sprint 2**: Module to image stitch the panoramas and extract building segment of image (using [building classification computer vision algorithms](https://www.sciencedirect.com/science/article/pii/S0924271618300352)).
  - [ ] **Sprint 3**: Using [pre-and post tsunami photos](https://www.miraikioku.com/en/) to develop a training dataset of building 
  - [ ] **Sprint 4**: Hire Loss adjusters and civil engineers to label the [pre-and post tsunami photos](https://www.miraikioku.com/en/) for: 
    - construction material
    - building valuation
    - % loss of building valuation (post-hazard)
  - [ ] **Sprint 5**: Using the building segment of each pre/non-geohazard google streetview images label, Loss adjusters and civil engineers to label:
    - construction material
    - valuation for buildings (outside of Japan, to get variety of building materials and architectural styles).
  - [ ] **Sprint 6**: Implement MLOps tool for model experimentation (e.g. mlflow)
  - [ ] **Sprint 7**: Adjust previous modelling approaches (see [here](https://arxiv.org/pdf/1807.07155.pdf) and [here](https://www.nature.com/articles/s41598-019-42036-w)) to classify building valuations (non/pre-hazard) with training data labels from Sprint 5.
  - [ ] **Sprint 8**: Build machine learning model to predict property damage from geohazard using the loss-adjusted labelled images  from Japanese tsunami and pre-catastrophe valuation labels,


### 📡 [EPIC 3](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/wiki/1%EF%B8%8F%E2%83%A3--Part-1-%28general%29/_edit#-epic-3-use-machine-learning-techniques-to-build-a-catastrophe-model-using-real-time-satellite-data) (3 * 2 week sprints)
  - [x] **Sprint 1**: Capture real-time satellite data from Google Earth Engine for relevant environmental, socio-demographic and economic variables (implemented [here](https://github.com/ChristinaLast/reinventing-catastrophe-modelling/blob/main/reinventing_catastrophe_modelling/src/load_ee_data.py)
  - [ ] **Sprint 2**: Gain access to pre-trained models for catastrophe simluation
  - [ ] **Sprint 3**: Develop a machine learning model to predict affected locations given: 
    - a specific geohazard  (NOTE: Separate sprint required for each hazard)
    - a specific time horizon (NOTE: Separate sprint required for prediction of long term vs. short term hazard occurence)
    - a specific location
  - [ ] **Sprint 4**: Develop building-specific risk curves using the ML models developed from sprint 7 and 8 from EPIC 2 and the hazard prediction model from sprint 3 (SPIC 3) to assess potential property damage given specific hazard and severity. 

### :building_construction: Architecture
- Requirements 
  - **Backend**
    - Postgres relational database
    - Django framework
  - **Cloud Resource**
    - Cloud Storage
    - Compute Engine for model training
    - Google Streetview API subscription
  - **MLOps**
    - MLFlow
    - BentoML
  - **Data Labelling**
    - Amazon Mechanical Turk (if non-specialist labelling is required)
  - **CI/CD**
    - CircleCI/Github Actions
  - **Configuration management tools**
    - Ansible
    - Terraform
    - Docker 

### 💪 Skills
- **Technology**
  - _Essential_:
    - Front-end web developer (if requiring a bespoke front-end dashboard rather than existing product e.g. [CARTO](https://carto.com/solutions/catastrophe-modeling/), not part of the current EPICS)
  - _Nice-to-have_:
    - Back-end web developer
- **Expertise**
  - _Essential_:
    - Loss adjuster (contracted for data labelling for one month)
    - Civil Engineer (contracted for data labelling for one month)
  - _Nice-to-have_:
    - Climate modeller specialising in hazard risk prediction