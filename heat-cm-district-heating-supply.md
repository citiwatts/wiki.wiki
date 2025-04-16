---
title: "Heat CM: District Heating Supply"
---

Previous wiki: https://wiki.hotmaps.eu/en/CM-District-heating-supply-dispatch

## In A Glance
This module can be run in two modes: 1)dispatch, 2)invest. In the dispatch mode, it calculates the cost-minimal operation of a portfolio of heat supply technologies in a defined district heating system for each hour of the year. The inputs to the module are hourly profiles for the heat demand in the network, for the potential heat supply from different sources and for energy carrier prices. Furthermore, cost and efficiency parameters for each technology are required. The module yields the costs of heat supply, the share of energy carriers used and the implied CO2 emissions. In the invest mode, the module optimizes the capacities of installed heat supply technologies to cover heat demand.

**[Go To Top](#top)**

## Introduction
This module can be run in two modes: 1) dispatch, 2) invest. In the dispatch mode, it calculates the cost-minimal operation of a portfolio of heat supply technologies in a defined district heating system for each hour of the year. The inputs to the module are hourly profiles for the heat demand in the network, for the potential heat supply from different sources and for energy carrier prices. Furthermore, cost and efficiency parameters for each technology are required. The module yields the costs of heat supply, the share of energy carriers used and the implied CO2 emissions. In the invest mode, the module optimizes the capacities of installed heat supply technologies to cover heat demand.

<img src="https://github.com/citiwatts/wiki/raw/main/assets/concept.png">

The method described here is to be understood as a first concept and can deviate from the actual implementation (model complexity, inputs and outputs, etc. must be seen from this point of view). This wiki page explains the version of the calculation module that is integrated into the toolbox. A **stand-alone version** of the calculation module is much more comprehensive and can be downloaded from **[here](https://github.com/tuw-eeg/hotmapsDispatch)**. This version requires, however, basic knowledge of Python programming. The **documentation** of the stand-alone version can be found **[here](https://hotmapsdispatch.readthedocs.io/en/latest/)**.

**[Go To Top](#top)**

## Inputs And Outputs

### Main inputs
The module requires a long array of input parameters. The main input parameters are however:
- Heat demand of the grid (selected region)
- Installed capacities of heat generators/storage
- Technical(en-efficiencies) and financial parameters(opex,capex,lifetime) of heat generators/storages
- Profiles (time series of the heat demand, solar radiation, temperature, electricity prices, etc..)

### Main outputs
The main output indicators of the calculation module are:
- Heat generation costs
- Investment, operation and fuel costs
- Heat generation mix per heat generator
- CO2 Emissions
- Full Load Hours,

**[Go To Top](#top)**

## Method
The module is implemented as a linear program and can be used on the one hand as a pure dispatch model and on the other hand for investment planning to cover a load profile.
The objective function aims to minimize the difference between heat generation costs and electricity production revenues.

### Equation fragments of the linear program:

<img src="https://github.com/citiwatts/wiki/raw/main/assets/lp_fragment.png">

#### The total costs <code>c<sub>total</sub></code> yield from the sum of:
 
##### investment costs <code>IC</code> (installed capacities multiplied by the annuities of the specific investment costs) 

<img src="https://github.com/citiwatts/wiki/raw/main/assets/ic.png">

##### captial costs <code>CC</code> :

<img src="https://github.com/citiwatts/wiki/raw/main/assets/cc.png">

##### the variable costs <code>OPEX</code> :

<img src="https://github.com/citiwatts/wiki/raw/main/assets/opex.png">
    
##### ramp costs of CHP and waste incineration plants (rough Estimation) :

<img src="https://github.com/citiwatts/wiki/raw/main/assets/ramp.png">

##### assumed costs for the peak electrical load in the winter time (rough Estimation):

<img src="https://github.com/citiwatts/wiki/raw/main/assets/peak.png">

#### The total revenues <code>rev<sub>total</sub></code> yield from::

##### the sale of electricity (for example from CHP plants and waste incineration plants).:

<img src="https://github.com/citiwatts/wiki/raw/main/assets/rev.png">

[**`To Top`**](#table-of-contents)

#### Legend

<img src="https://github.com/citiwatts/wiki/raw/main/assets/legend.png">

**[Go To Top](#top)**

## GitHub Repository Of This Calculation Module
You can access the open-source code for this calculation module [here](https://vlhtuleap.hevs.ch/plugins/git/git-eranet/dispatch_module).

**[Go To Top](#top)**

## Sample Run
**<ins>WARNING:<ins>** The model does not a have default DH demand assumption. The users should provide it. Otherwise, the model will raise the error: "Notification: The annual DH demand is zero. Please provide a valid demand value".

The "District heating demand (incl. grid losses)" input parameter can be found at the bottom of the "INPUTS" section.

### Step 1: Select the region
The DH Supply CM works on all geographical levels provided by the platform. Please note that the chosen area will be treated as a single-connected DH system.

Select LAU2 region Vienna for this sample run.

***Figure CM - DH Supply: Selection of the working region (LAU2)***
<img src="https://github.com/citiwatts/wiki/raw/main/assets/CM-DH-Supply-AreaSelection.png">

### Step 2: Enter the input parameters
After selecting the region, users should click on the "Calculation Modules" tab located in the left pane. Next, click on "CM - District Heating Supply" to display the input options.
The inputs are organized into several levels, ranging from the most basic to the most advanced. 

***Figure CM - SAPHEA GEOPHIRES: Selection of the input parameters***


**[Go To Top](#top)**

## References

**[Go To Top](#top)**

## How To Cite
Ali Kök, in CitiWatts-Wiki, CM DH Supply.
**[Go To Top](#top)**

## Authors And Reviewers
This page is written by Ali Kök [EEG-TU Wien](https://eeg.tuwien.ac.at/).

This page is reviewed by <Reviewer name> [<Reviewer institution>](<Reviewer institution website>).

**[Go To Top](#top)**

## License
Copyright © 2025: Ali Kök

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

**[Go To Top](#top)**

