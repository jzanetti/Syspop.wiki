
**SysPop** requires specific mandatory input data along with some optional ones. This section offers an overview of the data utilized in the package.

> _it is users' responsibilities to create the input data from their own census data (or other data sources). One example is given by using the New Zealand Census and survey data in ``etc/scripts_nz/create_nz_data.py``_

All the input data must be provided in the [pickle](https://wiki.python.org/moin/UsingPickle) format. Example data for New Zealand can be found at ``etc/data/test_data``

**The below shows the input data that can be incorporated using ``Syspop``, while more data layer can be added depending on users' needs.**

**Contents:**

- [1. Population](https://github.com/jzanetti/Syspop/wiki/Input:-population#1-population)
    - [1.1 Number of people for different ethnicities _vs_ age](https://github.com/jzanetti/Syspop/wiki/Input:-population#12-number-of-people-for-different-ethnicities-vs-age) (required)
    - [1.2 Number of people for different gender _vs_ age](https://github.com/jzanetti/Syspop/wiki/Input:-population#13-number-of-people-for-different-gender-vs-age) (required)
    - [1.3 Number of total people](https://github.com/jzanetti/Syspop/wiki/Input:-population#11-number-of-total-people)

The base population data includes the number of people for different area/ethnicity/age/gender. For example:

|   area   | ethnicity | age | gender | value |
|----------|-----------|-----|--------|-------|
| 100100   |     1     |  0  |   1    |  6.0  |
| 100100   |     1     |  1  |   1    |  9.0  |
| 100100   |     1     |  2  |   1    |  9.0  |
| 100100   |     1     |  2  |   2    |  9.0  |
| 100100   |     1     |  3  |   1    |  9.0  |
| ...      |    ...    | ... |  ...   |  ...  |


- [2. Geography](https://github.com/jzanetti/Syspop/wiki/Input:-geography#2-geography)
    - [2.1 Geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) (required)
    - [2.2 Geography (each area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#22-geography-each-area-location)
    - [2.3 Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location)
    - [2.4 Geography (each area) social-economic index](https://github.com/jzanetti/Syspop/wiki/Input:-geography#24-geography-each-area-social-economic-index)

- [3. Household](https://github.com/jzanetti/Syspop/wiki/Input:-household)
    - [3.1 Household composition](https://github.com/jzanetti/Syspop/wiki/Input:-household#31-household-composition-number-of-children)

- [4. Commute](https://github.com/jzanetti/Syspop/wiki/Input:-commute)
    - [4.1 Work and home](https://github.com/jzanetti/Syspop/wiki/Input:-commute#41-home-and-work)

- [5. Work](https://github.com/jzanetti/Syspop/wiki/Input:-work)
    - [5.1 Employer number for each business type](https://github.com/jzanetti/Syspop/wiki/Input:-work#51-employer-number-for-each-business)
    - [5.2 Employee number (and gender ratio) for each business](https://github.com/jzanetti/Syspop/wiki/Input:-work#52-employee-number-and-gender-ratio-for-each-business)

- [6. School/Kindergarten](https://github.com/jzanetti/Syspop/wiki/Input:-school-Kindergarten)
- [7. Hospital](https://github.com/jzanetti/Syspop/wiki/Input:-hospital)
- [8. Shared space](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space)