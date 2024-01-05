## Adding entity address:

Building on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population) and [household information](https://github.com/jzanetti/Syspop/wiki/Input:-household#31-household-composition-number-of-children), each entity (e.g., a household) is assigned an address (e.g., latitude and longitude).

An example is given below:

| id | area   | age | gender | ethnicity | household          | address                 |
| -- |--------|-----|--------|-----------|---------------------|-------------------------|
| 1 | 110400 | 0   | female | Maori     | 110400_1_36         | (-36.31615, 174.72818)  |
| 2 | 110400 | 25  | female | Pacific   | 110400_1_random203  | (-36.32415, 174.73098)  |
| 3 | 110400 | 5   | male   | European  | 110400_2_47         | (-36.31935, 174.72703)  |
| 4 | 110400 | 3   | male   | European  | 110400_3_5_sp       | (-36.3197, 174.72985)   |
| 5 | 110400 | 15  | female | Maori     | 110400_3_random204  | (-36.23129, 174.5722)   |
| ..|  ..... | ..  | ...    | ...       | ...                 | ...                     |

For example, the address ``(-36.31615, 174.72818)`` is the location for the household ``110400_1_36``.