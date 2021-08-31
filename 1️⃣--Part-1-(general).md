> Catastrophe modelling relates natural disasters to future pay-outs. With the advent of climate change, however, nature is no longer behaving like it used to, and past data is becoming less predictive of future events. We also have less historic data than we’ve ever had – emerging environmental phenomenon such as wildfires are thus named because they haven’t previously happened at this scale of loss. Many are trying to solve this problem by harvesting ever more data on the physical characteristics of buildings through satellite imagery and LIDAR technology. We believe this methodology is fundamentally flawed: the best indicators of housing integrity are not visible externally (and thus not obtainable through satellite imagery, no matter the resolution quality) whilst deteriorating building quality is not what is driving increasing insured losses – changes in urbanisation and socioeconomic factors are. This project is looking to revolutionalise catastrophe modelling by using machine learning, big data and cutting-edge demographic research to build new methods for property damage estimation based on a deep understanding of the urban environment rather than purely physical building characteristics.

## Part 1 (general)
- Suppose our "holy grail" (HG) solution for property loss estimation involves an exhaustive catalogue of cross-peril adaptation strategies for every residential property in the developing world combined with data detailing the level of risk reduction achieved.
- What sort of approaches could we explore in order to make the HG(s) possible?

### Solution
#### Approach 1. Extract crowdsourced information on all residential properties in the developing world using technologies such as OSM and [OSMnx](https://github.com/gboeing/osmnx)
- Develop methods and measures for  Acquiring, Constructing, Analyzing, and Visualizing Complex Street Networks and Urban Form for **every** property in developing urban environments.
  - Recent [research](https://www.pnas.org/content/117/4/1941) suggests that not only is the severity of catastrophic events associated with the size of the hazard, but also the level of [unchecked urban sprawl](https://www.theguardian.com/world/2017/sep/02/flood-waters-rising-urban-development-climate-change) onto high-risk locations such as floodplains or unstable hillslopes.
- Potential methods: 
  - Calculate and visualize shortest-path routes that minimize distance 
    - recalculate for "catastrophe-scenario" when networks may be severed
  -Calculate travel time (for every transportation mode), elevation. 
  - Visualize travel distance and travel time with isoline and isochrone maps

