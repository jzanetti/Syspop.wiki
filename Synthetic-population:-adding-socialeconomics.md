## Adding Social-Economics

Building on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population), individuals are allocated with area dependant social economics (e.g., [Geography (each area) social-economic index](https://github.com/jzanetti/Syspop/wiki/Input:-geography#24-geography-each-area-social-economic-index)). 

After adding social economics, a new column called ``social_economics`` will be added. For example:

| id |   area  | age | gender | ethnicity | social_economics  |
| -- |---------|-----|--------|-----------|-------------------|
| 0  | 110400  |  0  | female |   Maori   |       4.0         |
| 1  | 110400  |  0  | female |  Pacific  |       5.0         |
| 2  | 110400  |  0  |  male  | European  |       3.0         |
| 3  | 110400  |  0  |  male  | European  |       10.0        |
| 4  | 110400  |  0  | female |   Maori   |       1.0         |
| .. | ...     | ... | ...    |  ......   |      ......       |