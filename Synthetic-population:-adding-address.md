## Adding entity address:


We have the opportunity to enhance the synthetic population data by incorporating specific addresses for each entity. The process of assigning addresses varies based on the type of entity involved.

- **household**: the address for each household is assigned by linking a household to a random address from [Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location).

- **company**: Similar to ``household``, each company is assigned a address randomly from [Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location).

- **school**: the address of a school is extracted from [Input data: school](https://github.com/jzanetti/Syspop/wiki/Input:-school)

- **hospital**: the address of a school is extracted from [Input data: hospital](https://github.com/jzanetti/Syspop/wiki/Input:-hospital)

- **shared space**: the address of a shared space (e.g., supermarket) is extracted from [Input data: shared space](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space)

An example of the synthetic address data is given below:

|    type    |       name       |  latitude  | longitude   |
|------------|------------------|------------|-------------|
| household  | 110400_3_13_sp   | -36.135730 | 174.615470  |
| household  | 110400_2_70      | -36.322860 | 174.745000  |
| household  | 110400_4_0_sp    | -36.157090 | 174.588130  |
| household  | 110400_4_9_sp    | -36.280750 | 174.768210  |
| household  | 110400_3_20_sp   | -36.312480 | 174.768010  |
| ...        | ...              | ...        | ...         |
| restaurant | restaurant_2352  | -36.406590 | 174.723242  |
| restaurant | restaurant_2820  | -36.397970 | 174.665818  |


For example, the address ``-36.135730`` and ``174.615470`` is the location for the household ``110400_3_13_sp``.