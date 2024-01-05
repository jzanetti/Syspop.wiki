
**SysPop** requires specific mandatory input data along with some optional ones. This section offers an overview of the data utilized in the package.

> Note: _it is users' responsibilities to create the input data from their own census data (or other data sources). One example is given by using the New Zealand Census data in ``etc/scripts_nz/create_nz_data.py``_

**Contents:**

- [1. Population](https://github.com/jzanetti/Syspop/wiki/Input:-population#1-population)
    - [1.1 Number of total people](https://github.com/jzanetti/Syspop/wiki/Input-data/_edit#11-number-of-total-people)
    - [1.2 Number of people for different ethnicities _vs_ age](https://github.com/jzanetti/Syspop/wiki/Input-data/_edit#11-number-of-total-people)
    - [1.3 Number of people for different gender _vs_ age](https://github.com/jzanetti/Syspop/wiki/Input-data/_edit#13-number-of-people-for-different-gender-vs-age)

- [2. Geography](https://github.com/jzanetti/Syspop/wiki/Input-data/_edit#2-geography)

## 1. Population
The base population data includes:
- Number of total people (all ages, ehnicities and genders)
- Number of people (scaled to the number of total people) for different ethnicities _vs_ age
- Number of people (scaled to the number of total people) for different gender _vs_ age


The age must range from 0 to 100. For example:

#### 1.1 Number of total people:

| output_area |  0 | 1 | ... | 100 |
| ----------- |  - | - | --- | --- |
| area1       |  30| 50| ... | 10  |
| area2       |  50| 70| ... | 15  |
| ...         | ...|...| ... | ... |

#### 1.2 Number of people for different ethnicities _vs_ age:

| output_area | ethnicity | 0 | 1 | ... | 100 |
| ----------- | --------- | - | - | --- | --- |
| area1       | Asian     |2.1|1.5| ... | 0.3 |
| area1       | European  |3.0|7.2| ... | 0.1 |
| ...         | ...       |...|...| ... | ... |
| area2       | Asia      |6.0|5.3| ... | 20.0|
| ...         | ...       |...|...| ... | ... |

For example, for a specific area (e.g., ``area1``), the number of people of different ethnicities (e.g., Asian, European, Māori, Pacific Island) who are 15 years old matches the total number of people for that age group (e.g., 15 years old), as detailed in _Section 1.1_.

#### 1.3 Number of people for different gender _vs_ age:

| output_area | gender    | 0 | 1 | ... | 100 |
| ----------- | --------- | - | - | --- | --- |
| area1       | female    |1.0|5.0| ... | 0.4 |
| area1       | male      |2.0|12.| ... | 5.5 |
| ...         | ...       |...|...| ... | ... |
| area2       | female    |4.0|19.| ... | 15.0|
| ...         | ...       |...|...| ... | ... |

For example, for a specific area (e.g., ``area1``), the number of people of different genders (e.g., male and female) who are 15 years old matches the total number of people for that age group (e.g., 15 years old), as detailed in _Section 1.1_.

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


