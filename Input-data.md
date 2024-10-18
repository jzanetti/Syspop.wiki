
**SysPop** requires specific mandatory input data along with some optional ones. This section offers an overview of the data utilized in the package.

> it is users' responsibilities to create the input data from their own census data (or other data sources). 

### Input data format
The below shows the input data that can be incorporated using ``Syspop``, while more data layer can be added depending on users' needs.

- [Population](https://github.com/jzanetti/Syspop/wiki/Input:-population#1-population)
- [Geography](https://github.com/jzanetti/Syspop/wiki/Input:-geography#2-geography)
- [Household](https://github.com/jzanetti/Syspop/wiki/Input:-household)
- [Commute](https://github.com/jzanetti/Syspop/wiki/Input:-commute)
- [Work and income](https://github.com/jzanetti/Syspop/wiki/Input:-work)
- [School/Kindergarten](https://github.com/jzanetti/Syspop/wiki/Input:-school-Kindergarten)
- [Hospital](https://github.com/jzanetti/Syspop/wiki/Input:-hospital)
- [Shared space](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space)

### New Zealand input data
The New Zealand input data can be created using the command ``make create_nz_data``.
 
This command asks a series of questions to prepare the data:

- **Please enter the raw input configuration file**: 
   > _user need to provide input configuration file path, see [here](https://github.com/jzanetti/Syspop/blob/main/etc/scripts_nz/input_cfg.yml) for details._
- **Please enter the raw_data directory**: 
   > _where the raw data are stored. Those data are provided directly by different government agencies and other sources in New Zealand._
- **Please enter the conf_data directory**: 
   > _the confidential data location. Those data are provided but not available in public (e.g., the immunisation data from Health NZ)._
- **Please enter the output directory**: 
   > _where the output should go_
- **Please enter the LLM diary output**: 
   > _if the agent diary is required, the LLM based diary data need to be provided_
- **If re-run OSM**: 
   > _if true, the entire OSM related data, such as the locations of every objects in a map, will be downloaded. This is a very slow process. If false, make sure that raw data directory already contains pre-downloaded OSM data. For example, the latitude and longitude for all supermarkets for the area of interest._

All the input data must be provided in the `parquet` format. Example data for New Zealand can be found at ``etc/data/test_data``.

After the data is being created, in **Syspop**, the New Zealand data can be loaded using:

```
from syspop.python.input import new_zealand
nz_data = new_zealand()
```

