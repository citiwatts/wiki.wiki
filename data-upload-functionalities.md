---
title: "Data Upload Functionalities"
---

## Introduction
The platform allows you to upload custom data from your computer to your Hotmaps user account. This part is closely linked to the export function as the final goal of those two functions is to export data, edit it and visualize it on the toolbox later by importing those data back. Please note that your uploaded data can be visualized and certain number of them can be used in the calculation modules.

This operation requires a user account. The registration and login processes are explained on the User account page.

Uploaded data should respect the data formats and projection defined by the toolbox. To assure that you are uploading right data set, you can always download a sample data from the toolbox for a small area and subsequently, update and fill it with your own data. In case of CSV files, makes sure that you keep all the columns, column separator, and data types as of the downloaded sample. **We suggest to open CSV files in text editor rather than MS Excel in order to see all characters inside it". Regarding the upload of raster files, following aspects should be considered:

* The raster should have the coordinate reference system of ETRS89-extended / LAEA Europe - EPSG:3035;
* The coordinate of the raster origin (top-left corner of the raster) should be a multiplicand of 100, e.g. (4334900, 3019700);
* The resolution of the raster map should be 100x100m;
* The raster should refer to a location in Europe.
* pay attention to the units of the original data set shown on the toolbox. For example, the heat density map has the unit of MWh/ha and if your uploaded layer has another unit, you may encounter with difficulty in visualizing your data. Furthermore, you will not get a correct answer from the calculation modules.

---
**[Go To Top](#top)**
---

## Final remarks

### How To Cite
The Hotmaps team, in citiwatts wiki, Data upload functionalities (2025)


### Authors And Reviewers
Written by The Hotmaps team and namely by: 
([HES-SO](https://www.hevs.ch/)) Daniel Hunacek and Lucien Zuber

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
