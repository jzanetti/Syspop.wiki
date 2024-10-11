The core component of synthetic population is the __base population__:

- [Base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population)

Besides the base synthetic population as above, we can also collect the information for different activities when available. For example: ``household``, ``work (company)``, ``school/kindergarten``, ``hospital`` and shared space such as ``supermarket`` and ``restaurant``.

- [Adding household information](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-household)
- [Adding social economics](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-socialeconomics)
- [Adding business and commute](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-work-and-commute)
- [Adding school and kindergarten](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-school-and-kindergarten)
- [Adding hospital](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-hospital)
- [Adding shared space](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-shared-space)

The location for the above activities can be added in the synthetic population. Details can be found in

- [Adding address](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-address)


### Appendix Coding structure:

The synthetic population is created step by step depending on the presence of certain dataset:

| step | name | dependencies | additional if address is needed | base synthetic population needed | method |
| ----- | ----- | ----- | ----- | ------ | ------ |
| 1 | base synthetic population (required) | areas to be processed, [number of people for different gender vs age](https://github.com/jzanetti/Syspop/wiki/Input:-population#13-number-of-people-for-different-gender-vs-age), [number of people for different ethnicities vs age:](https://github.com/jzanetti/Syspop/wiki/Input:-population#12-number-of-people-for-different-ethnicities-vs-age) | NA | No | N/A |
| 2 | household | [household composition](https://github.com/jzanetti/Syspop/wiki/Input:-household#31-household-composition-number-of-children) | [Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location) | Yes | Probability |
| 4 | social-economics | [Geography (each area) social-economic index](https://github.com/jzanetti/Syspop/wiki/Input:-geography#24-geography-each-area-social-economic-index) | NA | Yes | N/A |
| 5 | work and commute| [employer number for each business](https://github.com/jzanetti/Syspop/wiki/Input:-work#51-employer-number-for-each-business), [employee number (and gender ratio) for each business](https://github.com/jzanetti/Syspop/wiki/Input:-work#52-employee-number-and-gender-ratio-for-each-business), [geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) | [Geography (each entity in an area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#23-geography-each-entity-in-an-area-location) | Yes |
| 6 | school/kindergarten |  [school/kindergarten data](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-school-and-kindergarten), [geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) | NA | Yes |
| 7 | hospital| [hospital data](https://github.com/jzanetti/Syspop/wiki/Input:-hospital#7-hospital-data), [geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy) | NA | Yes |
| 8 | Share spaces (e.g., supermarket, restaurant etc.)| [shared space data](https://github.com/jzanetti/Syspop/wiki/Input:-shared-space#8-shared-space), [Geography (each area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#22-geography-each-area-location) | NA | Yes |
