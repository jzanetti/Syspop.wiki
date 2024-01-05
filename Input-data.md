
**SysPop** requires specific mandatory input data along with some optional ones. This section offers an overview of the data utilized in the package.

> Note: _it is users' responsibilities to create the input data from their own census data (or other data sources). One example is given by using the New Zealand Census data in ``etc/scripts_nz/create_nz_data.py``_

**Contents:**

- [1. Population](https://github.com/jzanetti/Syspop/wiki/Input:-population#1-population)
    - [1.1 Number of total people](https://github.com/jzanetti/Syspop/wiki/Input:-population#11-number-of-total-people)
    - [1.2 Number of people for different ethnicities _vs_ age](https://github.com/jzanetti/Syspop/wiki/Input:-population#12-number-of-people-for-different-ethnicities-vs-age)
    - [1.3 Number of people for different gender _vs_ age](https://github.com/jzanetti/Syspop/wiki/Input:-population#13-number-of-people-for-different-gender-vs-age)

- [2. Geography](https://github.com/jzanetti/Syspop/wiki/Input-data/_edit#2-geography)

## 2. Geography
Geography data include the following:
- Geography hierarchy

#### 2.1 Geography hierarchy
The package facilitates a hierarchical geography structure comprising three levels, progressing from larger to smaller entities: region, super area, and area:

![geography_hierarchy](https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/geography_hierarchy.PNG)

The data is presented as follows:

|   region   | super_area    | super_area_name | area |
|   -------  | ---------     | --------------- | ---- |
|     ...    | ...           | ...             | ...  |
|  Auckland  | 50010         | Te Hiku         |10010 |
|  Auckland  | 50010         | North City      |11010 |
|  Auckland  | 50011         | City Centre     |30030 |
|     ...    | ...           | ...             | ...  |


