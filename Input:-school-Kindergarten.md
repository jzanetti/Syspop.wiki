## 6. School/Kindergarten data

The school (kindergarten) data is used to create school (kindergarten) in the synthetic area. It contains the following information for a school:
- age range (min and max)
- school/kindergarten capacity (e.g., how many students a school can take)
- school/kindergarten type (e.g., kindergarten, primary or secondary etc.)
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

|   area   | max_students |      sector       |  latitude  |  longitude  | age_min | age_max |
|:--------:|:------------:|:-----------------:|:----------:|:-----------:|:-------:|:-------:|
|  133400  |       30      |     kindergarten | -36.851138 | 174.760643  |   1|   5|
|  167100  |      30    | kindergarten | -36.841742 | 175.696738  |    1    |   5|
|  358500  |       58     |      kindergarten | -46.207408 | 168.541883  |    1    |   5|
|  101100  |      23     | kindergarten | -34.994245 | 173.463766  |    1   |   5|
|  106600  |      20    |     kindergarten | -35.713358 | 174.318881  |   1    |   5|



