---
title: "Retrieve Indicators Of A Selected Area"
---

## Introduction

Depending on the layers and region you selected, indicators for your configuration are shown in a sidebar at the right of your screen

![image](https://github.com/user-attachments/assets/20ad9c6b-3902-452b-b35d-453206f2fec6)


In the following, we look at the indicators that are displayed for raster layers.

##### Indicators for raster layers
The indicators on raster layers are different from vector layers. With different, we mean in terms of aggregation and disaggregation. This different behaviour comes from territorial resolutions.

Raster Layers have generally a much higher resolution whereas vector layers have only attributes at points or polygons.

That means on the one hand for example that if you select a vector layer which is defined by NUTS3 polygons and you want for example to select an LAU region then the NUTS3 value will not be disaggregated to LAU level, instead, the NUTS3 indicator where this LAU region is located will be shown in the results sidebar.

On the other hand, raster layers are aggregated and disaggregated "arbitrarily"*
*by the containing cells within the region you selected (naturally within the limit of the raster resolution itself)

---
**[Go To Top](#top)**
---

## Final remarks

##" How To Cite
The citiwatts and Hotmaps teams, in citiwatts wiki, Retrieve indicators of a selected area (2025)


### Authors And Reviewers
Written by the OpenGIS4ET/citiwatts and Hotmaps teams and namely by:

[EASILab - HES-SO](https://www.hevs.ch/easilab) Marie-Esther Mabillard
[EEG - TU Wien](https://eeg.tuwien.ac.at/) Jeton Hasani


### License

Copyright © 2016-2025: OpenGIS4ET/citiwatts and Hotmaps teams

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: [https://spdx.org/licenses/CC-BY-4.0.html](https://spdx.org/licenses/CC-BY-4.0.html)


### Acknowledgement

The project “Open Geographic Information System for Energy Transition” (OpenGIS4ET, Project Number 111 786) has been supported by partners of the [ERA-Net Smart Energy Systems](https://www.eranet-smartenergysystems.eu/) and [Mission Innovation](https://mission-innovation.net/) through the Joint Call 2020. As such, this project has received funding from the

* Energy Technology Development and Demonstration (EUDP), Denmark (Project No.: 64021-6026), 

* Federal Ministry for Economic Affairs and Climate Action, Germany (Project No.: 03EI4050B), 

* The Austrian Research Promotion Agency (FFG), Austria (Project No.: 889031), 

* Swiss Federal Office of Energy (SFOE), Switzerland (Project No.: 502364).


The OpenGIS4ET project builts on the H2020 [Hotmaps Project](https://www.hotmaps-project.eu/).

For more details please refer to the [About page of this wiki](https://citiwatts.github.io/wiki/about-the-citiwatts-toolbox/).


### Disclaimers

The content and views expressed in this material are those of the authors and do not necessarily reflect the views or opinion of the ERA-Net SES initiative. Any reference given does not necessarily imply the endorsement by ERA-Net SES.

The citiwatts toolbox is a living platform: As the research project as well as its sister and follow-up projects evolve, (new) functionalities are refined and bugs are addressed and solved. The toolbox is hosted in two environments: the development server and the production server. The development server has the most up-to-date version, with most of issues and bugs solved, but it might be unstable as developers keep working on it daily. The production server instead is a stable environment.

**[Go To Top](#top)**