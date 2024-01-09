# Adding School

School data can be added in the synthetic data. Each individual (within the schooling age) will be assigned to a school. Which school will be used is dependant on:
- The location of school (a people will first choose the school within his/her area, if no school available, then choose a school within the super_area, if not, then choose a school within the region)
- The size of school (each school has a max capacity, if it's full then no more student will be taken)
- The age limit of a school (each school can only accpet students within a age range)

Synthetic data for schools includes information about individual students within the school-age range, each assigned to a specific school. The selection of the school is determined by the following criteria:

- Location of School: Individuals initially opt for schools within their immediate ``area``. If no suitable school is available, they then consider schools within the broader of ``super_area``. If no options remain, the selection extends to schools within the ``region``.
- Size of School: Each school has a maximum capacity for students. Once a school reaches full capacity, it no longer accepts additional students.
- Age Limit of School: Schools can only admit students within a predefined age range.

The synthetic data is produced using [Base population (synthetic)](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population), [school data](https://github.com/jzanetti/Syspop/wiki/Input:-school), [Geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy).

The school name is recorded as ``<area>_<school type>_<id>``, where ``<school type``> include primary, secondary and so on. For example, ``110400_primary_1`` means the primary school in the area of 110400, with the ID of 1.

An example of the data looks like:

|   area  | age | gender | ethnicity |        school         |
|---------|-----|--------|-----------|-----------------------|
| 110400  |  5  | female | European  | 110400_primary_0      |
| 110400  |  5  | male   | European  | 110400_primary_0     |
| 110400  |  5  | female | Maori     | 110400_primary_1     |
| 110400  |  5  | female | European  | 110400_primary_0     |
| 110400  |  5  | male   | European  | 110400_primary_0     |
|   ...   | ... |  ...   |   ...     |          ...         |
