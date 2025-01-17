---
title: "Cooling CM: District Cooling"
---

## In A Glance
This calculation module helps assess the potential for developing district cooling (DC) networks in a selected area. It evaluates the cooling needs and the distribution of building space to determine where a DC grid could be more cost-effective than conventional cooling methods. The module conducts a techno-economic comparison of connecting a 100 x 100 m raster cell to a DC grid versus using conventional cooling. Cells that are more economically viable for DC are identified and grouped to form a specific DC region within the city.


**[Go To Top](#top)**

## Introduction
This calculation module is designed to provide local energy planners with a preliminary assessment and overview of the district cooling (DC) potential in their region, including cost estimates. The module takes advantage of the economies of scale offered by DC networks over individual cooling systems, making it particularly beneficial for areas with high cooling demands.

DC networks typically center around high-demand zones, such as hospitals, office buildings, and grocery stores. Considering this, the module identifies specific locations within a city (LAU2 region) where such high-demand sites coincide. These points, referred to as "anchor points," are potential centers for DC networks. Areas around these anchor points, possibly high residential zones, could benefit from lower cooling costs due to the economies of scale achieved by connecting to a DC network, even when including the costs of grid construction.

The feasibility of district cooling in these areas is assessed using the levelized cost of district cooling, which incorporates grid costs, pumping costs, and the costs of the cooling source. The calculation takes into account the total demand for cooling, the potential coverage of the DC network, and the costs associated with construction and operation. Comparing the levelized costs of district cooling against the levelized cost of cooling from the individual supply, the calculation module identifies feasible areas for district cooling. Additionally, it evaluates the average pipe diameters per cell and the total network length per identified region. This could also aid as a vital tool for planning the system.

This module thus identifies clusters of cells where district cooling is feasible and outlines the economic and practical benefits of establishing a DC network in those areas.


**[Go To Top](#top)**

## Inputs And Outputs

### Inputs
- Average Electricity Price: This refers to the typical retail electricity prices, which are essential for estimating the operational costs of individual cooling systems. For district cooling (DC), these prices are adjusted downward to reflect the more favorable rates often available to larger-scale, industrial operations.

- Estimated Cooling Days in a year
- COP District Cooling Supply Technology
- Network Delta T
- COP Individual Cooling Supply Technology
- Discount Rate
- Lifetime-District Cooling
- Lifetime-Individual Supply Technology
- Select the cold demand density layer
- Select the gross floor area density layer
- Select the gross floor area density layer non-residential

### Output
#### Indicators
- Total theoretical cooling demand in TWh within the selected zone
- Estimated actual cooling demand in TWh within the selected zone
- DC cooling potential in TWh within the selected zone
- Potential share of district cooling from total actual demand in the selected zone

#### Layers
- District Cooling Areas- Raster
- Levelized Cost of Grid in DC Areas -Raster
- Network Length in DC Areas - Raster
- Investment costs in DC Areas - Raster
- Average Pipe Diameter in DC Areas - Raster
- District Cooling areas and their Potential -Shapefile

**[Go To Top](#top)**

## Method


This calculation module operating at a 100x100 meter resolution, evaluates areas where implementing district cooling is economically viable without delving into detailed design specifics. The calculation module is aimed to serve as a planning tool that identifies where district cooling could be applied effectively, guiding preliminary design and investment decisions. Providing a framework that balances technical calculations with economic considerations helps policymakers and planners optimize their strategies for cooling infrastructure development.


Key Features:

- Techno-economic Feasibility: Identifies potential zones for district cooling based on cost-effectiveness.
- Pipe Sizing: Estimates necessary pipe sizes using simplified physical calculations adapted to specific cell layouts.
- Open Source: Accessible on GitHub for transparency and community involvement.


Module Assumptions:

- Considers a limited selection of cooling supply sources for the potential supply of district cooling.
- Excludes existing infrastructure to simplify cost calculations.
- The connection rate of DC is taken to be the same as the cooling technology diffusion rate in a region. 
- Assumes a DC as a single technology and the economic assumptions taken for different components of the grid are the same.

Granularity and Technical Details:

- Operates with a fine spatial resolution to improve planning accuracy.
- Considers only annual peak demand, simplifying the energy demand profile.

Cost and Network Design:

- Pipe Diameter Estimation: Combines empirical data with theoretical calculations to determine suitable pipe sizes.
- Network Costing: Estimates costs based on the average pipe diameter and projected network length within each cell.
- Feasibility Assessments: Utilizes the levelized cost of cooling to identify economically viable areas for DC implementation.

Specific details on the methodology will soon be made available in a peer-reviewed journal paper.

**[Go To Top](#top)**

## GitHub Repository Of This Calculation Module

**[Go To Top](#top)**

## Sample Run

**[Go To Top](#top)**

## References

**[Go To Top](#top)**

## How To Cite

**[Go To Top](#top)**

## Authors And Reviewers

**[Go To Top](#top)**

## License

**[Go To Top](#top)**

## Acknowledgement

**[Go To Top](#top)**

**[Go To Top](#top)**

