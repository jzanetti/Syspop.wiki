
## 2. Geography
Geography data include the following:
- Geography hierarchy
- Geography (each area) location
- Geography (each entity in an area) location

#### 2.1 Geography hierarchy
The package facilitates a hierarchical geography structure comprising three levels, progressing from larger to smaller entities: region, super area, and area:

![geography_hierarchy](https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/geography_hierarchy.PNG)

The data is presented as follows:

|    region    | super_area |   area   |
|--------------|------------|----------|
| Northland    |    50010   |  100100  |
| Northland    |    50010   |  100200  |
| Northland    |    50010   |  100600  |
| Northland    |    50030   |  100400  |
| Northland    |    50030   |  101000  |
| ...          |    ...     |   ...    |

For the New Zealand example, ``region`` corresponds to the regional level, ``super_area`` is SA3 level, and ``area`` is the SA2 level.

#### 2.2 Geography (each area) location
We also need the central location (latitude and longitude) for each geographic area such as:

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
