# Adding Hospital

Hospital data can be added in the synthetic data. Each individual (within the schooling age) will be assigned to 2 hospitals which are nearest to him/her. The synthetic data is produced based on [Base population (synthetic)](https://github.com/jzanetti/Syspop/wiki/Synthetic-population), [Hospital data](https://github.com/jzanetti/Syspop/wiki/Input:-hospital#7-hospital-data) and [Geography (each area) location](https://github.com/jzanetti/Syspop/wiki/Input:-geography#22-geography-each-area-location).

The hospital name is recorded as: ``<area>_hospital_<max beds>_<hospital ID>``. For example, ``110500_hospital_2_3`` means the hospital in the area of 110500, its ID is 3 and the maximum number of beds in the hospital is 2.

An example of the data looks like:

|   area   | age | gender | ethnicity | school |      hospital_1       |      hospital_2       |
|:--------:|:---:|:------:|:---------:|:------:|:---------------------:|:---------------------:|
|  110400  |  0  | female |  European |  NaN   | 110500_hospital_2_0   | 111300_hospital_13_0  |
|  110400  |  0  |  male  |  European |  NaN   | 110500_hospital_2_0   | 111300_hospital_13_0  |
|  110400  |  0  |  male  |  European |  NaN   | 110500_hospital_2_0   | 111300_hospital_13_0  |
|  110400  |  0  |  male  |  European |  NaN   | 110500_hospital_2_0   | 111300_hospital_13_0  |
|  110400  |  0  |  male  |  European |  NaN   | 110500_hospital_2_0   | 111300_hospital_13_0  |

where ``primary_hospital`` is the nearest hospital and ``secondary_hospital`` is the second nearest hospital. It is assumed that an individual will fist choose to visit a ``primary_hospital``, but with a lighter chance of visiting a ``secondary_hospital``.

