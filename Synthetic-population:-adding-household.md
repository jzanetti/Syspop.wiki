## Adding household information:

Building on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population), individuals are allocated to households based on the dataset of [household composition (number of children)](https://github.com/jzanetti/Syspop/wiki/Input:-household#31-household-composition-number-of-children).

There are three types of household:

* a household with two parents (2 adults)
* a household with a single parent (1 adult)
* a household with a random size (random number of adults)

A new column ``household`` will be added with the household format as 

    [Area]__[Number of children]__[Household ID]__<sp>

For single parent family, the ``household`` name ends with ``<sp>``.

For example, 

- ``110400_2_47`` means the household with the ID of ``47`` (a household with two parents), the household has ``2`` children in the area of ``110400``
- ``110400_5_51_sp`` means the household with the ID of ``51`` (a household with a single parent), the household has ``5`` children in the area of ``110400`` (Note the use of ``sp`` at the end of household ID)
- ``110400_3_random204`` means the household with the ID of ``random204`` (a household with a random size), the household has ``3`` children in the area of ``110400``

The dataset (base population + household) looks like:

| id |   area  | age | gender | ethnicity |      household      |
| -- |---------|-----|--------|-----------|---------------------|
| 0  | 110400  |  0  | female |   Maori   |    110400_1_36      |
| 1  | 110400  |  0  | female |  Pacific  | 110400_1_random203  |
| 2  | 110400  |  0  |  male  | European  |    110400_2_47      |
| 3  | 110400  |  0  |  male  | European  |   110400_3_5_sp     |
| 4  | 110400  |  0  | female |   Maori   | 110400_3_random204  |
| .. | ...     |  .. | ...    |   ...     | ...                 |