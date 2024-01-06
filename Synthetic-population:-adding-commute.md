## Adding Commute data

Building on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population) and [commute dataset](https://github.com/jzanetti/Syspop/wiki/Input:-commute#4-commute), each individual (e.g., within the working age) is assigned a destination (e.g., work) and the travel method for travelling between origin (e.g., home) and destination (e.g., work).

An example is given below, two additional columns, namely ``area_work`` and ``travel_mode_work`` have been introduced. The ``area_work`` column denotes the area ID designated for work, while the associated mode of travel is indicated in the ``travel_mode_work`` column (e.g., utilizing a bus, working from home, etc.). In cases where an individual is not employed or lacks work-related travel information, the ``area_work`` is represented as ``-9999``, and the ``travel_mode_work`` is denoted as ``NaN``.


|   area  | age | gender | ethnicity |      household      |        address        | social_economics | area_work |         travel_mode_work          |
|---------|-----|--------|-----------|----------------------|-----------------------|-------------------|-----------|----------------------------------|
| 110400  |  19 | female |   Maori   |   110400_0_373      | (-36.24773, 174.53497)|        4.0        |   -9999   |               NaN                |
| 110400  |  19 | female | European  |   110400_4_7_sp     |  (-36.3087, 174.77753)|        4.0        |   111300  | Passenger_in_a_car_truck_van_or_company_bus |
| 110400  |  19 | female | European  |   110400_3_12      | (-36.30474, 174.56798)|        4.0        |   110400  |            Work_at_home           |
| 110400  |  19 |  male  |   Maori   |   110400_0_643     | (-36.28448, 174.56325)|        4.0        |   110400  |            Work_at_home           |
| 110400  |  19 | female | European  |    110400_0_64     |  (-36.2293, 174.50345)|        4.0        |   -9999   |               NaN                |
|   ...   | ... |  ...   |    ...    |         ...          |          ...          |        ...        |    ...    |               ...                |
