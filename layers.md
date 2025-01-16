---
title: "Layers"
---

## New layer
1. Create a repository on the project's gitlab and push data. Contact citiwatts@hevs.ch to ask access. **Caution** : datapackage.json is the key file for integration.
2. The Integration file will copy data to geoserver
3. Contact citiwatts@hevs.ch to define :
   - the legend
   - the content of the result panel
   - the category and the type of the layer

**[Go To Top](#top)**

## Avalaible layers
[Main layers repository is on Gitlab](https://gitlab.com/hotmaps)

| Buildings layers                                                | Name                     | Type                 | Link                                                                                                 |
| --------------------------------------------------------------- | ------------------------ | -------------------- | ---------------------------------------------------------------------------------------------------- |
| HEAT DENSITY TOTAL                                              | heat_tot_curr_density    | heat                 | [heat_tot_curr_density ](https://gitlab.com/hotmaps/heat/heat_tot_curr_density)                      |
| HEAT DENSITY RESIDENTIAL SECTOR                                 | heat_tot_curr_density    | heat                 | [heat_res_curr_density ](https://gitlab.com/hotmaps/heat/heat_res_curr_density)                      |
| HEAT DENSITY NON-RESIDENTIAL SECTOR                             | heat_nonres_curr_density | heat                 | [heat_nonres_curr_density ](https://gitlab.com/hotmaps/heat/heat_nonres_curr_density)                |
| COOLING DENSITY TOTAL                                           | cool_tot_curr_density    | cooling              | [cool_tot_curr_density](https://gitlab.com/hotmaps/heat/cool_tot_curr_density)                       |
| GROSS FLOOR AREA TOTAL                                          | gfa_tot_curr_density     | gross_floor_area     | [gfa_tot_curr_density](https://gitlab.com/hotmaps/gfa_tot_curr_density)                              |
| GROSS FLOOR AREA RESIDENTIAL                                    | gfa_res_curr_density     | gross_floor_area     | [gfa_res_curr_density ](https://gitlab.com/hotmaps/gfa_res_curr_density)                             |
| GROSS FLOOR AREA NON-RESIDENTIAL                                | gfa_nonres_curr_density  | gross_floor_area     | [gfa_nonres_curr_density](https://gitlab.com/hotmaps/gfa_nonres_curr_density)                        |
| BUILDING VOLUMES TOTAL                                          | vol_tot_curr_density     | building_volumes     | [vol_tot_curr_density ](https://gitlab.com/hotmaps/vol_tot_curr_density)                             |
| BUILDING VOLUMES RESIDENTIAL                                    | vol_res_curr_density     | building_volumes     | [vol_res_curr_density](https://gitlab.com/hotmaps/vol_res_curr_density)                              |
| BUILDING VOLUMES NON-RESIDENTIAL                                | vol_nonres_curr_density  | building_volumes     | [vol_nonres_curr_density](https://gitlab.com/hotmaps/vol_nonres_curr_density)                        |
| SHARE OF GROSS FLOOR AREA - CONSTRUCTIONS BEFORE 1975           | ghs_built_1975_100_share | construction_periods | [ghs_built_1975_100_share](https://gitlab.com/hotmaps/construction_periods/ghs_built_1975_100_share) |
| SHARE OF GROSS FLOOR AREA - CONSTRUCTIONS BETWEEN 1975 AND 1990 | ghs_built_1990_100_share | construction_periods | [ghs_built_1990_100_share](https://gitlab.com/hotmaps/construction_periods/ghs_built_1990_100_share) |
| SHARE OF GROSS FLOOR AREA - CONSTRUCTIONS BETWEEN 1990 AND 2000 | ghs_built_2000_100_share | construction_periods | [ghs_built_2000_100_share](https://gitlab.com/hotmaps/construction_periods/ghs_built_2000_100_share) |
| SHARE OF GROSS FLOOR AREA - CONSTRUCTIONS BETWEEN 2000 AND 2014 | ghs_built_2014_100_share | construction_periods | [ghs_built_2014_100_share](https://gitlab.com/hotmaps/construction_periods/ghs_built_2014_100_share) |

| Industry                      | Name                             | Link                                                                                                                     |
| ----------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| INDUSTRIAL SITES EMISSIONS    | industrial_database_emissions    | [industrial_sites_Industrial_Database](https://gitlab.com/hotmaps/industrial_sites/industrial_sites_Industrial_Database) |
| INDUSTRIAL SITES EXCESS HEAT  | industrial_database_excess_heat  | [industrial_sites_Industrial_Database](https://gitlab.com/hotmaps/industrial_sites/industrial_sites_Industrial_Database) |
| INDUSTRIAL SITES COMPANY NAME | industrial_database_compagnyname | [industrial_sites_Industrial_Database](https://gitlab.com/hotmaps/industrial_sites/industrial_sites_Industrial_Database) |
| INDUSTRIAL SITES SUBSECTOR    | industrial_database_subsector    | [industrial_sites_Industrial_Database](https://gitlab.com/hotmaps/industrial_sites/industrial_sites_Industrial_Database) |

| Population       | Name            | Type                 | Link                                                                    |
| ---------------- | --------------- | -------------------- | ----------------------------------------------------------------------- |
| POPULATION TOTAL | population_type | pop_tot_curr_density | [pop_tot_curr_density](https://gitlab.com/hotmaps/pop_tot_curr_density) |

| Mobility                             | Name                         | Link                                                                                |
| ------------------------------------ | ---------------------------- | ----------------------------------------------------------------------------------- |
| MOTORIZATION RATE                    | motorization_rate_nuts2_view | [motorization_rate_nuts2](https://gitlab.com/hotmaps/motorization_rate_nuts2)       |
| EV DENSITY                           | default_ev_density           | [default_ev_density](https://gitlab.com/hotmaps/default_ev_density)                 |
| CHARGING STATIONS DENSITY            | cs_density                   | [cs_density](https://gitlab.com/hotmaps/cs_density)                                 |
| EUROSTAT CITIES ISOCHRONES           | rasterized_iso_urban         | [rasterized_iso_urban](https://gitlab.com/hotmaps/rasterized_iso_urban)             |
| SMALLER CITIES ISOCHRONES            | rasterized_iso_rural         | [rasterized_iso_rural](https://gitlab.com/hotmaps/rasterized_iso_rural)             |
| TRANSBORDER COMUTER RATIO            | rasterized_border            | [rasterized_border ](https://gitlab.com/hotmaps/rasterized_border)                  |
| EUROSTAT CITIES ID                   | rasterized_urau              | [rasterized_urau ](https://gitlab.com/hotmaps/rasterized_urau)                      |
| SMALLER CITIES ID                    | rasterized_urau_rural        | [rasterized_urau_rural](https://gitlab.com/hotmaps/rasterized_urau_rural)           |
| WORKPLACES FROM OPENSTREETMAP        | work_osm                     | [work_osm](https://gitlab.com/hotmaps/work_osm)                                     |
| WORKING AREAS FROM CORINE LAND COVER | filtered_corine_land_cover   | [filtered_corine_land_cover](https://gitlab.com/hotmaps/filtered_corine_land_cover) |
| POINTS OF INTEREST                   | poi_osm                      | [poi_osm](https://gitlab.com/hotmaps/poi_osm)                                       |

| R.E.S. Potential                               | Name                                         | Link                                                                                                                               |
| ---------------------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| WASTE WATER TREATMENT PLANTS - POWER           | wwtp_power                                   | [WWTP](https://gitlab.com/hotmaps/potential/WWTP)                                                                                  |
| WASTE WATER TREATMENT PLANTS - CAPACITY        | wwtp_capacity                                | [WWTP](https://gitlab.com/hotmaps/potential/WWTP)                                                                                  |
| AGRICULTURAL RESIDUES                          | agricultural_residues_view                   | [potential_biomass](https://gitlab.com/hotmaps/potential/potential_biomass)                                                        |
| LIVESTOCK EFFLUENTS                            | livestock_effluents_view                     | [potential_biomass](https://gitlab.com/hotmaps/potential/potential_biomass)                                                        |
| FOREST RESIDUES                                | potential_forest                             | [potential_biomass](https://gitlab.com/hotmaps/potential/potential_biomass)                                                        |
| MUNICIPAL SOLID WASTE                          | solid_waste_view                             | [potential_municipal_solid_waste ](https://gitlab.com/hotmaps/potential/potential_municipal_solid_waste)                           |
| WIND POTENTIAL AT 50 METERS                    | wind_50m                                     | [potential_wind](https://gitlab.com/hotmaps/potential/potential_wind)                                                              |
| SOLAR RADIATION ON BUILDING FOOTPRINT          | solar_optimal_total                          | [potential_solar](https://gitlab.com/hotmaps/potential/potential_solar)                                                            |
| GEOTHERMAL POTENTIAL HEAT CONDUCTIVITY         | shallow_geothermal_potential                 | [potential_shallowgeothermal](https://gitlab.com/hotmaps/potential/potential_shallowgeothermal)                                    |
| POTENTIAL SOLARTHERMAL COLLECTORS - ROOFTOP    | potential_solarthermal_collectors_rooftop    | [potential_solarthermal_collectors_rooftop](https://gitlab.com/hotmaps/potential/potential_solarthermal_collectors_rooftop)        |
| POTENTIAL SOLARTHERMAL COLLECTORS - OPEN FIELD | potential_solarthermal_collectors_open_field | [potential_solarthermal_collectors_open_field ](https://gitlab.com/hotmaps/potential/potential_solarthermal_collectors_open_field) |

| Climate             | Name                     | Link                                                                                            |
| ------------------- | ------------------------ | ----------------------------------------------------------------------------------------------- |
| AVERAGE TEMPERATURE | land_surface_temperature | [climate_land_surface_temperature](https://gitlab.com/hotmaps/climate/land_surface_temperature) |
| COOLING DEGREE DAYS | cdd_curr                 | [CDD_ha_curr](https://gitlab.com/hotmaps/climate/CDD_ha_curr)                                   |
| HEATING DEGREE DAYS | hdd_curr                 | [HDD_ha_curr](https://gitlab.com/hotmaps/climate/HDD_ha_curr)                                   |
| SOLAR RADIATION     | solar_radiation          | [climate_solar_radiation](https://gitlab.com/hotmaps/climate/climate_solar_radiation)           |
| WIND SPEED          | output_wind_speed        | [climate_wind_speed](https://gitlab.com/hotmaps/climate/climate_wind_speed)                     |

| Electricity                                 | Name                | link                                                                                                     |
| ------------------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------- |
| ELECTRICITY CO2 EMISSIONS - COUNTRY AVERAGE | yearly_co2_emission | [electricity_emissions_hourly](https://gitlab.com/hotmaps/load_electricity/electricity_emissions_hourly) |

**[Go To Top](#top)**

## References

**[Go To Top](#top)**

## How to cite

**[Go To Top](#top)**

## Authors And Reviewers

**[Go To Top](#top)**

## License

**[Go To Top](#top)**

## Acknowledgement

**[Go To Top](#top)**

