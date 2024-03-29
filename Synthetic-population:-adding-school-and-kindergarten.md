# Adding School and kindergarten

Synthetic data for schools/kindergarten includes information about individual students within the school/kindergarten-age range, each assigned to a specific school/kindergarten. The selection of the school/kindergarten is determined by the following criteria:

- Location of School/kindergarten: Individuals initially opt for schools/kindergartens within their immediate ``area``. If no suitable school/kindergarten is available, they then consider one within the broader of ``super_area``. If no options remain, the selection extends to ones within the ``region``.
- Size of School/kindergarten: Each school/kindergarten has a maximum capacity for students. Once a school reaches full capacity, it no longer accepts additional students.
- Age Limit of School: Schools/kindergartens can only admit students within a predefined age range.

The synthetic data is produced using [Base population (synthetic)](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population), [school/kindergarten data](https://github.com/jzanetti/Syspop/wiki/Input:-school-Kindergarten) and [Geography hierarchy](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy).

The school/kindergarten name is recorded as ``<area>_<school type>_<id>``, where ``<school type``> include kindergarten, primary, secondary and so on. For example, ``110400_primary_1`` means the primary school in the area of 110400, with the ID of 1.

An example of the data looks like:

|   area  | age | gender | ethnicity |        school         |
|---------|-----|--------|-----------|-----------------------|
| 110400  |  5  | female | European  | 110400_primary_0      |
| 110400  |  5  | male   | European  | 110400_primary_0     |
| 110400  |  5  | female | Maori     | 110400_primary_1     |
| 110400  |  5  | female | European  | 110400_primary_0     |
| 110400  |  5  | male   | European  | 110400_primary_0     |
|   ...   | ... |  ...   |   ...     |          ...         |
