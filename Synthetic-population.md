The synthetic population contains several levels of data, which includes:

- [Base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population)
- [Adding household information](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-household)
- [Adding social economics](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-socialeconomics)
- [Adding business and commute](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-work-and-commute)
- [Adding school and kindergarten](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-school-and-kindergarten)
- [Adding hospital](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-hospital)
- [Adding shared space](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-shared-space)

Besides the base synthetic population as above, we can also collect the location information for different venues when available. For example: ``household``, ``work (company)``, ``school``, ``hospital`` and shared space such as ``supermarket`` and ``restaurant``. Details can be found in

- [Adding address](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-address)

The synthetic population is created step by step depending on the presence of certain dataset:

| step | name | dependencies | additional if address is needed | base synthetic population needed | 
| ----- | ----- | ----- | ----- | ------ | 
| 2 | base synthetic population (required) | areas to be processed, [number of people for different gender vs age](https://github.com/jzanetti/Syspop/wiki/Input:-population#13-number-of-people-for-different-gender-vs-age), [number of people for different ethnicities vs age:](https://github.com/jzanetti/Syspop/wiki/Input:-population#12-number-of-people-for-different-ethnicities-vs-age) | NA | No |
| 3 | household | [household composition](https://github.com/jzanetti/Syspop/wiki/Input:-household#31-household-composition-number-of-children) | [Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location) | Yes |
| 4 | social-economics | [Geography (each area) social-economic index](https://github.com/jzanetti/Syspop/wiki/Input:-geography#24-geography-each-area-social-economic-index) | NA | Yes |
| 5 | work and commute| [employer number for each business](https://github.com/jzanetti/Syspop/wiki/Input:-work#51-employer-number-for-each-business), [employee number (and gender ratio) for each business](https://github.com/jzanetti/Syspop/wiki/Input:-work#52-employee-number-and-gender-ratio-for-each-business), [geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) | [Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location) | Yes |
| 6 | school |  [school data](https://github.com/jzanetti/Syspop/wiki/Input:-school#6-school-data), [geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) | NA | Yes |
| 7 | hospital| [hospital data](https://github.com/jzanetti/Syspop/wiki/Input:-hospital#7-hospital-data), [geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) | NA | Yes |
| 8 | supermarket | [shared space data (for supermarket)](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space#8-shared-space), [Geography (each area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#22-geography-each-area-location) | NA | Yes |
| 9 | restaurant | [shared space data (for restaurant)](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space#8-shared-space), [Geography (each area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#22-geography-each-area-location) | NA | Yes |