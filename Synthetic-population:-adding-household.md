## Adding household information:

Building on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population), individuals are allocated to households based on the dataset of [household composition (obtained from IDI)](https://github.com/jzanetti/Syspop/wiki/Input:-household#31-household-composition-number-of-children).

> It's important to recognize that the census household's demographic composition, such as the number of children, may not align with the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population). Consequently, prior to attributing household information to the synthetic population, it is important to adjust the count of individuals in the census household with that of the base population.

A new column ``household`` will be added with the household format as 

    [Area]_[Number of adults]_[Number of children]_[Household ID]

``[Household ID]`` is usually accumulated over an ``area``

For example, 

- ``110400_3_2_47`` means the household with the ID of ``47`` (a household with 3 adults and 2 children) for the area ``110400``

The dataset (base population + household) looks like:

| id |   area  | age | gender | ethnicity |      household      |
| -- |---------|-----|--------|-----------|---------------------|
| 0  | 110400  |  0  | female |   Maori   |    110400_3_1_36      |
| 1  | 110400  |  0  | female |  Pacific  | 110400_2_1_203  |
| 2  | 110400  |  0  |  male  | European  |    110400_2_0_47      |
| 3  | 110400  |  0  |  male  | European  |   110400_3_2_5     |
| .. | ...     |  .. | ...    |   ...     | ...                 |