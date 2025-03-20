---
title: "Platform release notes"
---

## Table of content
- [Release 2.2 - 28.11.2024](#release-22---28112024)
    - [New functionalities](#new-functionalities)
        - [Calculation modules:](#calculation-modules)
        - [User experience improvements:](#user-experience-improvements)
       - [New calculation modules:](#new-calculation-modules)
    - [Bug fixes](#bug-fixes)
- [Release 2.1 - 05.06.2024](#release-21---05062024)
    - [New functionalities:](#new-functionalities-1)
        - [User experience improvements:](#user-experience-improvements-1)
        - [New calculation modules:](#new-calculation-modules-1)
    - [Bug fixes](#bug-fixes-1)

## Release 2.3 - 20.03.2023
[Available by Friday 21.03 at the latest]

## Release 2.2 - 28.11.2024

### New functionalities

- Home page with project information
- New login and registration system:
  - Better registration experience
  - User stays logged in between tabs
- Satellite map set as default in order to better visualize the layers
- Unselect all layers 
- Update logos of partners and cookies information
- Snapshots working with personal layers

#### Calculation modules:
  - Export CM inputs and results in a csv file
  - Import inputs (csv file) in CM in order to rerun with the same parameters
  - Mouse-over with information on input selection can be set by CM developers
  - Search bar on CM tab
  - Layer results can directly be saved in personal layers and reuse as input layer (if the CM developers configures it)
  - CM results can be text

#### User experience improvements:
 - Menu : auto close menu, synchronize checkbox of shared layer (if the shared layer selected is a personal layer)
- "Files" popup window: % of usage, confirm deletion of personal layer
- Add some tooltips
- Better error messages for layer results
  
#### New calculation modules:
  - EnergyPLAN
  - District cooling

### Bug fixes

- Region in Denmark in LAU2
- Blurred layers: increased zoom level for calculation modules and personal layers
- CM working at hectare level selection

**[Go To Top](#top)**

## Release 2.1 - 05.06.2024

### New functionalities:

- Mobility layers available 
- Feedback form 
- Longer CM session name (default: timestamp)
- Export indicators of CM include input 

#### User experience improvements:
- Error messages were made more explicit
- Removed all reference to "Hotmaps" 
- Auto completion in search 
- Standardized navigation bar
- Information about terms NUTS and LAU, OSM replace by road
- Selection tool improvement
- Calculation module menu: not all CM available with explanation
- Persist cookie choice

#### New calculation modules:
- Commuting distance recharge
- District heating economic assessment (without Gurobi)
- District Heating Supply dispatch (without Gurobi)
  
### Bug fixes
- Symbology replaced by "legend", graphic replace by "chart" and cities replaced by "city"
- Google Chrome : email address was being suggested by the autofill in the location search bar
- Navbar was moving when changing selection tool
- Hide Heat density total 2
- CM cancelled when going back to CM list and not just failing
- Dropdown list in results panel working
- Electricity chart hidden if layer no selected and a message is displayed
- Format of results export
- "-" button at each layer category hide the category
- Border of area always above other layers
- Export default data set of CSV layer (instead of opening the file in new tab)
- Layer cannot be shown on map and disabled in the menu anymore
- Personal layer check of all type of layer
- All links shown as clickable
- Selection Tool: square and circle selection had an unexpected behavior
- Leaflet Attribution were partially hidden after using the Selection Tool
- CSV export of graphs and indicators was not correctly formatted
- CM charts were not displayed as the proper chart type (Demand Projection)
- Results dropdown list was sometimes disappearing
- Renaming of files in feedback form to avoid failed request caused by some characters
- "Clear zones" button could be active with zero selected zones
- Specific error with personal layer fixed
- Snapshot hidden when not logged in

**[Go To Top](#top)**