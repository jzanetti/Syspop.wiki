## 6. School/Kindergarten data

The school data is used to create school in the synthetic area. It contains the following information for a school:
- age range (min and max)
- school capacity (e.g., how many students a school can take)
- school type (e.g., primary or secondary etc.)
- location (including area and latitude/longitude)

An example of input school data looks like:

|   area   | max_students |      sector       |  latitude  |  longitude  | age_min | age_max |
|:--------:|:------------:|:-----------------:|:----------:|:-----------:|:-------:|:-------:|
|  133400  |       0      |     secondary     | -36.851138 | 174.760643  |   14    |   19    |
|  167100  |      1087    | primary_secondary | -36.841742 | 175.696738  |    5    |   19    |
|  358500  |       28     |      primary      | -46.207408 | 168.541883  |    5    |   13    |
|  101100  |      296     | primary_secondary | -34.994245 | 173.463766  |    5    |   19    |
|  106600  |      1728    |     secondary     | -35.713358 | 174.318881  |   14    |   19    |

We also have the data for daycare/kindergarten. An example of the daycare data looks like:

| area | name | max_students | latitude | longitude |
|:----:|:----:|:------------:|:--------:|:---------:|
|100800|Anne West Kindergarten|30|-35.118228|173.258565|
|101100|Doubtless Bay Kindergarten|30|-34.994478|173.46473|
|100700|Mission Place Kindergarten|30|-35.11608|173.270685|
|103500|Hillcrest Kindergarten|0|-35.405553|173.796409|
|103900|Waitangi Kindergarten|30|-35.278121|174.081808|


