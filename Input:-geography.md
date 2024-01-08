
## 2. Geography
Geography data include the following:
- Geography hierarchy
- Geography (each area) location
- Geography (each entity in an area) location
- Geography (each area) social-economic index

#### 2.1 Geography hierarchy
The package facilitates a hierarchical geography structure comprising three levels, progressing from larger to smaller entities: region, super area, and area:

![geography_hierarchy](https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/geography_hierarchy.PNG)

The data is presented as follows:

|   region   | super_area    | super_area_name | area |
|   -------  | ---------     | --------------- | ---- |
|  Auckland  | 50010         | Te Hiku         |10010 |
|  Auckland  | 50010         | North City      |11010 |
|  Auckland  | 50011         | City Centre     |30030 |
|     ...    | ...           | ...             | ...  |

For the New Zealand example, ``region`` corresponds to the regional level, ``super_area`` is SA3 level, and ``area`` is the SA2 level.

#### 2.2 Geography (each area) location
We also need the location (latitude and longitude) for each geographic area such as:

|   area | latitude | longitude |
|   ---- | -------  | --------- |
|  10010 | -34.5    | 172.5     |
|  11020 | -35.1    | 165.3     |
|  ...   | ...      | ...       |

#### 2.3 Geography (each entity in an area) location
The location (for every entity) for each geographic area such as:

|   area | latitude | longitude |
|   ---- | -------  | --------- |
|  10010 | -34.5    | 172.5     |
|  11010 | -34.6    | 172.3     |
|  ...   | ...      | ...       |

_Note that each area contains multiple entities (therefore there are multiple combinations of latitude and longitude)_
 
#### 2.4 Geography (each area) social-economic index

The social economic index for each area such as:

|   area | socialeconomic_centile |
|   ---- | -------                |
|  10010 | 10.0                   |
|  11010 | 9.5                    |
|  ...   | ...                    |

The higher the socioeconomic centile, the higher the living standard of the area. The socioeconomic index may be NaN.