
**SysPop** requires specific mandatory input data along with some optional ones. This section offers an overview of the data utilized in the package.

> it is users' responsibilities to create the input data from their own census data (or other data sources). 

### Input data format
The below shows the input data that can be incorporated using ``Syspop``, while more data layer can be added depending on users' needs.

- [Population](https://github.com/jzanetti/Syspop/wiki/Input:-population#1-population)
- [Geography](https://github.com/jzanetti/Syspop/wiki/Input:-geography#2-geography)
- [Household](https://github.com/jzanetti/Syspop/wiki/Input:-household)
- [Commute](https://github.com/jzanetti/Syspop/wiki/Input:-commute)
    - [Work and home](https://github.com/jzanetti/Syspop/wiki/Input:-commute#41-home-and-work)
- [Work](https://github.com/jzanetti/Syspop/wiki/Input:-work)
    - [mployer number for each business type](https://github.com/jzanetti/Syspop/wiki/Input:-work#51-employer-number-for-each-business)
    - [Employee number (and gender ratio) for each business](https://github.com/jzanetti/Syspop/wiki/Input:-work#52-employee-number-and-gender-ratio-for-each-business)
- [School/Kindergarten](https://github.com/jzanetti/Syspop/wiki/Input:-school-Kindergarten)
- [Hospital](https://github.com/jzanetti/Syspop/wiki/Input:-hospital)
- [Shared space](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space)

### New Zealand input data
The New Zealand input data can be created using the command ``make create_nz_data``.
 
This command asks a series of questions to prepare the data:
- **If re-run OSM**: if true, the entire OSM related data, such as the locations of every objects in a map, will be downloaded. This is a very slow process. If false, make sure that raw data directory already contains pre-downloaded OSM data. For example, the latitude and longitude for all supermarkets for the area of interest.
- **Please enter the raw_data directory**: where the raw data are stored. Those data are provided directly by different government agencies and other sources in New Zealand.
- **Please enter the conf_data directory**: the confidential data location. Those data are provided but not available in public (e.g., the immunisation data from Health NZ).
- **Please enter the raw input configuration file**: input configuration file, see [here](https://github.com/jzanetti/Syspop/blob/main/etc/scripts_nz/input_v2.0.yml) for details.
- **Please enter the nz_data directory**: where the output should go
- **Please enter the LLM diary output**: if the agent diary is required, the LLM based diary data need to be provided

All the input data must be provided in the `parquet` format. Example data for New Zealand can be found at ``etc/data/test_data_latest_v2.0``
