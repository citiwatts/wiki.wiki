---
title: "Developers Section"
---

- [1. Calculation Modules](#1-calculation-modules)
- [2. Getting Started](#2-getting-started)
  - [Adding a new CM](#adding-a-new-cm)
  - [Requirements](#requirements)
  - [Run VisualizationTool locally](#run-visualizationtool-locally)
  - [Relaunch the CM to see changes](#relaunch-the-cm-to-see-changes)
- [3. Architecture](#3-architecture)
  - [Important files for CM development:](#important-files-for-cm-development)
  - [base\_calculation\_module](#base_calculation_module)
  - [Access Logs from local machine](#access-logs-from-local-machine)
  - [Access Logs from development and production](#access-logs-from-development-and-production)
- [4. Signature \& Inputs](#4-signature--inputs)
  - [Signature fields](#signature-fields)
  - [Inputs](#inputs)
- [5. Outputs](#5-outputs)
- [6. Logs](#6-logs)
  - [Access Logs from local machine](#access-logs-from-local-machine-1)
  - [Access Logs from development and production](#access-logs-from-development-and-production-1)
- [7.@todo Development guidelines \& Helper functions](#7todo-development-guidelines--helper-functions)
- [8. @todo Tests](#8-todo-tests)

## 1. Calculation Modules

A Calculation Module is a plug-in application that expends the Visualization Tool. They are used to perform calculations on georeferenced data.  
In this documentation, we refer to a Calcuation Module as a **CM**.

This documentation is meant for the CM developers, who write the calculation logic.

List of existing calculation module can be found on the main [Readme](https://vlhtuleap.hevs.ch/plugins/git/git-eranet/Visualization_tool)


## 2. Getting Started

This section explains:

- How to get a new CM
- How to set up the development environment for working on a CM.
- How to relaunch the CM.
- How to use the logs.

### Adding a new CM
1. Contact citiwatts@hevs.ch to create a new git for your CM. Please specify a name, a repo name (no space, lower case) and which [vlhtuleap](https://vlhtuleap.hevs.ch) accounts need access to it.
2. Our team will duplicate base_calculation module, and adapt configuration to display it on [citiwatts.dev.hevs.ch](https://citiwattsdev.hevs.ch/map)
3. Place the console in the calculation_modules folder and run:
```sh
$ (sudo) git submodule add <repository-url>
```
If any variables are needed, write them in the .env file in the calculation_modules folder.

### Requirements

To run a CM you need to run the Visualization Tool locally, so the requirements are the same as the Visualization Tool:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) for Windows and Linux with GUI / [Docker Engine](https://docs.docker.com/engine/install/) for Linux
- Git
- An IDE ([VSCode](https://code.visualstudio.com/) or other)
- Environment files (contact us at citiwatts@hevs.ch to get the files)
- (opt) VPN access to HES-SO network (for access to dev logs)

### Run VisualizationTool locally

CMs have no graphical user interface (GUI). CMs are meant to be used via the Visualization Tool (citiwatts, COOLlife, Openmod4africa).  
Meaning, to work on the development of a CM, the Visualization Tool is needed for testing.

Follow the steps from the "visualization tool on development machine" section of the main [Readme](https://vlhtuleap.hevs.ch/plugins/git/git-eranet/Visualization_tool) to run it locally on your machine.

After completing the VisualizationTool local installation, when running the docker compose command, make sur to add a `--profile` tag that includes the CM you are working on:

```
# Run from the root of the VisualizationTool folder
docker compose -f ./docker-compose-local.yml --profile dev-cm --profile dev-base-cm up -d --build --force-recreate
```

You can see what profile a CM has in the file `./docker-compose-local.yml`

You docker desktop application (Windows) should look similar to this:  
![title](images/cm_docker_desktop.png)  
The links in the `Port(s)` column will open the web application in a browser page. Click on `4200:80` to open the Visualization Tool frontend.

### Relaunch the CM to see changes

After modifying the code of a CM, it must be restarted, so that the changes are visible on the Visualization Tool plateform.  
To restart a CM, and not the other dockers, use this command with the adapted `--profile` tag:

```
# Run from the root of the VisualizationTool folder
docker compose -f ./docker-compose-local.yml --profile dev-base-cm up -d --build --force-recreate

# Run from the root of the calculation_modules folder
docker compose -f ../docker-compose-local.yml --profile dev-base-cm up -d --build --force-recreate
```
## 3. Architecture

![alt text][visualization_tool_archi]

CMs are `Python` applications built with `Flask`. They run in a docker container and they extends the functionalities of the Visualization Tool.
CMs are run in docker containers and they communicate with the Visualisation Tool backend via a docker network. Once a CM is started, it will automatically register itself to the Backend (API). After that, the CM wait for calls to perform their computation. Those calls start from the Frontend, go the the Backend(API) and are transmitted to the CM via the intermediary of tasks and queues manager (RabbitMQ, Redis and Flower).

Most of the files in a CM are there to ensure the auto-registration and the proper interactions between the CM and the rest of the Visualization Tool project. The following sequence is the relevant part for CM development:

1. A CM takes in [**inputs**](#important-files-for-cm-development), mostly georeferenced data (or layers) and more.
2. Then it performs a calculation based on those data.
3. And finally, it [**outputs**](#outputs) the new data so that it can be displayed in the frontend of the Visualization Tool.

### Important files for CM development:

- **calculation_module.py:**

  Contains the `calculation()` method. `calculation()` is called when the CM is run. It is in the body of this method that the calculation happens.  
   Path: `cm/app/api_v1/calculation_module.py`

- **my_calculation_module_directory:**

  All additional files needed for running the calculation module must be added in this directory.  
  Path: `cm/app/api_v1/my_calculation_module_directory`

- **transactions.py:**

  Contains all the routes used for communication between the CM and the Visualization Tool backend  
  Path: `cm/app/api_v1/transactions.py`

- **constant.py:**

  Contains the constants used by the CM, including the <code><ins>**[SIGNATURE](#Signature-definition)**</ins></code> that defines all the inputs used to call the CM. More details in the [Inputs](#signature--inputs)  
  Path: `cm/app/constant.py`

### base_calculation_module

The `base_calculation_module` is a simple CM, used as the base for all other CMs.  
Known as the "CM - Scale heat and cool density maps" in the Visualizatin Tool, it takes a layer of type heat and a multiplication factor and returns a new layer with its data multiplied by the multiplication factor.  
It is available at [Base CM](https://vlhtuleap.hevs.ch/plugins/git/git-eranet/base_calculation_module?a=blob&f=README.md&hb=develop).  
Below is the file structure of the `base_calculation_module`:

```
│   .gitignore
│   docker-compose.tests.yml
│   Jenkinsfile
│   LICENSE
│   README.md
│
└───cm
    │   consumer_cm_alive.py
    │   consumer_cm_compute.py
    │   Dockerfile
    │   gunicorn-config.py
    │   register_cm.py
    │   requirements.txt
    │   run.py
    │   run_all_local_terminal.sh
    │   supervisord.conf
    │   test.py
    │   wait-for-it.sh
    │   __init__.py
    │
    ├───app
    │   │   constant.py
    │   │   exceptions.py
    │   │   helper.py
    │   │   logging.conf
    │   │   utils.py
    │   │   __init__.py
    │   │
    │   ├───api_v1
    │   │   │   calculation_module.py
    │   │   │   errors.py
    │   │   │   transactions.py
    │   │   │   __init__.py
    │   │   │
    │   │   └───my_calculation_module_directory
    │   │           __init__.py
    │   │
    │   └───decorators
    │           caching.py
    │           json.py
    │           paginate.py
    │           rate_limit.py
    │           __init__.py
    │
    ├───config
    │       development.py
    │       production.py
    │       testing.py
    │       __init__.py
    │
    └───tests
        │   tests.py
        │   test_client.py
        │   __init__.py
        │
        └───data
                raster_for_test.tif
```



Logs can help in the development process and for monitoring purposes.
To log from a CM, avoid using `print()`. The print statement is not always flushed and it may not appear in the log files. Instead use :

- `logging.info("log")` (with `import logging`)
- `print("log", flush=True)`

examples:

```python
    import logging

    logging.info("Log message")       #-> 2025-01-02 08:59:55 [97] [INFO] Log message
    print("Log message", flush=True)  #-> Log message
```

### Access Logs from local machine

At `Visualization_tool\.dockerVolumes\logs\calculation_modules\base_calculation_module`, you can find the all the log files generated by the instance of the CM running on you local machine.  
At `.dockerVolumes\logs\calculation_modules\base_calculation_module\calculation_module_service.out.log`, you can find your logs defined as explained in this documentation.

Python syntax errors should also be logged in `.dockerVolumes\logs\calculation_modules\base_calculation_module\calculation_module_service.out.log`.

### Access Logs from development and production

To access the logs from the development and production server, you need VPN access to HES-SO  
<b style="color: red;">@todo</b> how to get VPN  
<b style="color: red;">@todo</b> how to read the logs


## 4. Signature & Inputs

The SIGNATURE is an object that contains important information about the CM, like its name and the inputs it requires.  
It can be found in `cm/app/constant.py`. Some of its fields must be completed by the CM developer.

```
SIGNATURE = {

    "category": "Demand",
    "cm_name": CM_NAME,
    "wiki_url": "https://wiki.hotmaps.hevs.ch/en/CM-Scale-heat-and-cool-density-maps",
    "layers_needed": [],
    "type_layer_needed": [
        {"name":"Heat demand density", "type": "heat", "description": "Choose a heat demand density layer."}
    ],
    "type_vectors_needed": [],
    "cm_url": "Do not add something",
    "cm_description": "This calculation module allows to scale the heat demand density layer up or down.",
    "cm_id": CM_ID,
    'inputs_calculation_module': INPUTS_CALCULATION_MODULE
}
```

### Signature fields

- **category:** category of the calculation module. It is used to group CMs in the left panel of the Frontend

- **cm_name:** name of the calculation module that will be displayed in the Frontend

- **wiki_url:** url of the page in the wiki

- **layers_needed:**<b style="color: red;">@todo check what it is used for, if it is even used</b>
  This field is most likely deprecated, investigation is under way

- **type_layer_needed**:

  - name : The name is shown above the input field in the frontend
  - type : raster layers required by the CM, this will appear as a dropdown selection in the frontend.  
     The available layers can be found in the [Layers](#layers) section
  - description : The description is displayed in the frontend as a tooltip. It should help the user to choose a layer

  example:

  ```bash
      "type_layer_needed": [
          {"name":"Heat demand density", "type": "heat", "description": "Choose a heat demand density layer."}
      ]
  ```

  ![alt text][inputs_layer_frontend]

- **type_vectors_needed**: vectors needed to run the calculation module, for example:

  - name : The name is shown above the the input field in the frontend
  - type : layers required by the CM, this will appear as a dropdown selection in the frontend.  
     The available layers can be found in the [Layers](#layers) section
  - description : The description is displayed in the frontend as a tooltip. It should help the user to choose a layer

    example:

  ```bash
      "type_vectors_needed": [
          {"name":"Industrial emissions", "type": "industrial_database_emissions", "description": "You can choose the layer of type 'industrial_database_emissions'."}
      ]
  ```

- **authorized_scale:**

  if specified, this parameter will disable all scales not declared in it.

  You will find below the different scales allowed:

  - NUTS 0
  - NUTS 1
  - NUTS 2
  - NUTS 3
  - LAU 2
  - Hectare

  example:

  ```bash
  "authorized_scale":["NUTS 2","NUTS 0","Hectare"]
  ```

- **cm_description:** Description shown in the frontend, must be completed by CM developer

- **cm_id:** ID used to make the CM accessible, must not be changed

- **inputs_calculation_module:** array of inputs defined in `INPUTS_CALCULATION_MODULE`, see next chapter for details

### Inputs

A CM inputs are defined in the `INPUTS_CALCULATION_MODULE` constant.

- **input_name**: name of the input that will be displayed on the frontend GUI

- **input_type**: the input is the graphical control element that the user needs in order to enter data. There are five possible inputs, see https://getuikit.com/docs/form for more information about the implementation of the frontend GUI.

  - input: this is a textbox in which the user can enter a value  
    ![alt text][logoinput]

  - select: this is a drop down menu that allows the user to choose one value from a list  
    ![alt text][logoselect]

  - radio: this allows the user to select only one of the predefined choices  
    ![alt text][logoradio]

  - checkbox: this allows the user to choose between two choices mutually exclusive options <b style="color: red;">/!\ currently not available</b>  
    ![alt text][logocheckbox]

  - range: this allows the user to set a value by moving an indicator  
    ![alt text][logorange]

- **input_description**: description put in the tooltip, can be empty

- **input_parameter_name**: input parameter name that the CM needs to retrieve for calculation

- **input_value**: default value for the input that will be displayed on the user interface

- **input_min & max**: range of the input values needed, this will prevent from mistakes in the calculation

- **input_priority**: this parameter allows to categorize input in the user inteface. The needed value is an integer from 0 to 4:
  - 0: input always visible
  - 1 to 4: the input is on a dropdown menu

Find below two examples of inputs, one with a type _input_ and the other one with the type _select_:

```python
INPUTS_CALCULATION_MODULE = [
     {  'input_name': 'Reduction factor',
        'input_type': 'input',
        'input_description': 'Description of the input',
        'input_parameter_name': 'multiplication_factor',
        'input_value': 1,
        'input_priority': 0,
        'input_unit': '',
        'input_min': 1,
        'input_max': 10,
        'cm_id': CM_ID
      },
      { 'input_name': 'select your input',
        'input_type': 'select',
        'input_description': 'Description of the input',
        'input_parameter_name':'item name' ,
        'input_value': ["List item 1",
                       "List item 2",
                       "List item 3",
                       "List item 4"],
        'input_unit': '',
        'input_min': 'none',
        'input_max': 'none',
        'cm_id': CM_ID
      }
]
```

![alt text][inputs_frontend]

## 5. Outputs

The Outputs are all the data that the CM will return to the be displayed in the Visualization Tool. Standards have been defined to ensure the frontend can display the data correctly.
All the outputs should be retunred in the form of a dictionary named `result`. Find below an example:

    ```python
    "result":{
                "name":"CM - Scale heat and cool density maps",
                "indicator":[
                    {
                        "unit":"GWh/yr",
                        "name":"Heat density total multiplied by  1.0",
                        "value":"398.82725"
                    }
                ],
                "graphics":[],
                "vector_layers":[],
                "raster_layers":[
                    {
                        "name":"layers of heat_density 1.0",
                        "path":"ab6eb7d8-949e-4c6e-b96c-19f1f8d6ff8a",
                        "type":"heat",
                        "layer":"heat_tot_curr_density"
                    }
                ],
                "extra_zip_files":[],
                "csv_files":[]
            }
    ```

![alt text][outputs_frontend]

- **name**: name display at the top of the results in frontend

- **indicator**: array of indicators, each item in the array must have:

  - **unit (string):** unit of the indicator
  - **name (string):** name of the indicator
  - **value (number):** value of the indicator

- **graphics**: array of graphs, each item in the array is contains the neccessary data to produce a chartjs graph. Find below the most common item to declare for a graph, for more detail refer to chartjs documentation:

  - **type (string) :** type of the graphic that will be displayed. The possible types are _bar_, _line_, _radar_, _pie_, _polarArea_, _bubble_:

    - **line:** a line chart or line graph is a type of chart which displays information as a series of data points called 'markers' connected by a straight line segment:

    - **bar:** a bar chart or bar graph is a chart or graph that presents categorical data with rectangular bars with heights or lengths proportional to the values that they represent:

    - **radar:** a radar chart is a way of showing multiple data points and the variation between them:

    - **pie:** a pie chart is divided into segments, the arc of each segment shows the proportional value of each piece of data:

    - **polarArea:** polar area charts are similar to pie charts, but each segment has the same angle - the radius of the segment differs depending on the value:

  - <b style="color: red;">deprecated</b> **xLabel:** This attribute is not supported by chartjs anymore, to define the text displayed on x-axis, use the new syntax
  - <b style="color: red;">deprecated</b> **yLabel:** This attribute is not supported by chartjs anymore, to define the text displayed on y-axis, use the new syntax
    New syntax to specify axis names. (do not add to pie diagrams or it will add axis lines):

    ```
    "options": {
          "scales": {
            "x": {
              "title": {
                "display": True,
                "text":"x axis name"
              }
            },
            "y": {
              "title": {
                "display": True,
                "text":"y axis name"
              }
            }
          }
        }
    ```

  - **data:** contains labels and datasets

    - **labels (string[]) :** x axis labels only x axis.

    - **datasets (array):** set of data with its configuration
      - **label (string) :** serie's label
      - **backgroundColor (string[]) :** background color of each value to display
      - **data (number[]) :** values of the serie

  - **options:** options available to handle the charts, learn more at https://www.chartjs.org/docs/latest/charts/line.html, /!\ chartjs example are in JavaScript and should be adapted to Python syntax

  <b>All chart types and code example in [ChartsExamples.md](ChartsExamples.md)</b>  
  Basic implementation :

  ```python
  graphics = []
  graphics.append(
    {
      "type": "bar",
      "data": {
        "labels": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
        "datasets": [
          {
            "label": "Temperature (°C)",
            "data": [12, 15, 14, 17, 20, 22, 19],
            "backgroundColor": "#4169E1", #blue
            "borderColor": "#ff0000", #red
            "borderWidth": 1
          }
        ]
      },
      "options": {
        "responsive": True,
        "scales": {
          "y": {
            "beginAtZero": True
          }
        }
      }
    }
  )

  result = dict()
  result['graphics'] = graphics
  ```

  ![alt text][outputs_graph_frontend]

- **vector_layers**:

  - **name (string):** Should include "shapefile", name to be displayed on the frontend
  - **path (string):** path generated for the geotif file
  - **type (string):** type of the layer generated
  - **symbology:** <b style="color: red;">@todo check usage </b>

- **raster_layers**: array of raster layers

  - **name (string):** name to be displayed on the frontend
  - **path (string):** path generated for the geotif file
  - **type (string):** type of the layer generated for symbology (legend)
  - **layer (string):** type of the layer generated (for toolchaining in CM)

  In order to generate a path, developers should use the function _generate_output_file_tif()_, which needs the output directory as an argument. This function should be imported to the `calculation_module.py`. The path must be generated on the first lines of _calculation()_ function found in `calculation_module.py`. This funciton For example:

  ```python
    output_tif_1 = generate_output_file_tif(output_directory)
  ```

  All the layers outputs must be retrieved and added to the **raster_layers** array after they have been generated by the calculation module provider functions.

- **extra_zip_files**:
  How to return a .zip file:

  1. Import the `create_extra_zip_file()` helper function:

     ```python
     # in calculation_module.py
     from ..helper import create_extra_zip_file
     ```

  2. Use the new helper function `create_extra_zip_file()` to create the `.zip` file to return:

     The first parameter must be the output directory path. It is recommended to use `output_directory` that is accessible in the `calculation()` method of `calculation_module.py`.

     Any other parameter should be a path to a file that must be added to the zip.

     There can be as many file path passed as parameters as needed.

     ```python
     # in calculation_module.py
     def calculation(output_directory, inputs_raster_selection, inputs_parameter_selection):

         extra_output_files = create_extra_zip_file(output_directory, path_to_extra_file1, path_to_extra_file2)
     ```

  3. Add the `.zip` to the `result` dict:

     use `"extra_zip_files"` as the key

     The `.zip` must be added as an object in an array, meaning you could return multiple `.zip`

     `[{"name": "name-shown-when-downloaded", "path": path-returned-by-create_extra_zip_file}]`

     ```python
     # in calculation_module.py
     def calculation(output_directory, inputs_raster_selection, inputs_parameter_selection):

         extra_output_files = create_extra_zip_file(output_directory, path_to_extra_file1, path_to_extra_file2)
         result["extra_zip_files"] = [{"name": "ComplementaryCSVandLogs", "path": extra_output_files }]
     ```

- **csv_files**:

  See below how to add .csv files to the outputs:

  The `.csv` must be added as an object in an array, meaning you can return multiple `.csv`

  `[{"name": "name-shown-when-downloaded", "path": path-to-csv-file}]`

  ```python
  # in calculation_module.py
  def calculation(output_directory, inputs_raster_selection, inputs_parameter_selection):

      result["csv_files"] = [{"name": "ComplementaryCSV", "path": path_to_complementary_csv }]
  ```

## 6. Logs

Logs can help in the development process and for monitoring purposes.
To log from a CM, avoid using `print()`. The print statement is not always flushed and it may not appear in the log files. Instead use :

- `logging.info("log")` (with `import logging`)
- `print("log", flush=True)`

examples:

```python
    import logging

    logging.info("Log message")       #-> 2025-01-02 08:59:55 [97] [INFO] Log message
    print("Log message", flush=True)  #-> Log message
```

### Access Logs from local machine

At `Visualization_tool\.dockerVolumes\logs\calculation_modules\base_calculation_module`, you can find the all the log files generated by the instance of the CM running on you local machine.  
At `.dockerVolumes\logs\calculation_modules\base_calculation_module\calculation_module_service.out.log`, you can find your logs defined as explained in this documentation.

Python syntax errors should also be logged in `.dockerVolumes\logs\calculation_modules\base_calculation_module\calculation_module_service.out.log`.

### Access Logs from development and production

To access the logs from the development and production server, you need VPN access to HES-SO  
<b style="color: red;">@todo</b> how to get VPN  
<b style="color: red;">@todo</b> how to read the logs

## 7.<b style="color: red;">@todo</b> Development guidelines & Helper functions

- Where to code the calculation logic of the CM?  
  -> see [Important Files for CM Development](##signature--inputs)
- How to retrieve the fields and the layers
- Helper functions

## 8. <b style="color: red;">@todo</b> Tests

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

