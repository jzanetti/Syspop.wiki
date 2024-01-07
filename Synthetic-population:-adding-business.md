## Adding business

When incorporating business-related data, such as an individual's employer, it is essential to integrate both the business dataset and information illustrating the commuting patterns between home and work.

Individuals in the synthetic population are affiliated with specific companies based on their occupations. This comprehensive dataset is constructed by integrating information from the pre-generated synthetic data:

- [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population)

and raw input data:

- [commute data (home and work)](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-commute)
- [business data](https://github.com/jzanetti/Syspop/wiki/Input:-business)

> It's important to note that the employee counts in both the ``business data`` and ``commute data (home and work)`` are derived from distinct sources. Consequently, there may be discrepancies between the two datasets. In this context, we consider the ``business data`` as the reference standard and align the employee counts from the "commute data (home and work)" to match it.

> Between the work and home, we can add the synthetic commute dataset to show how people travel. It is built on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population) and [commute dataset](https://github.com/jzanetti/Syspop/wiki/Input:-commute#4-commute), each individual (e.g., within the working age) is assigned a destination (e.g., work) and the travel method for travelling between origin (e.g., home) and destination (e.g., work).

An example of business data is given below, three additional columns, namely

- ``company``
- ``area_work`` and 
- ``travel_mode_work`` 

have been introduced. The ``area_work`` column denotes the area ID designated for work, while the associated mode of travel is indicated in the ``travel_mode_work`` column (e.g., utilizing a bus, working from home, etc.). In cases where an individual is not employed or lacks work-related travel information, the ``area_work`` is represented as ``-9999``, and the ``travel_mode_work`` is denoted as ``NaN``. The ``company`` indicates the company name with the format of ``<business code>_<business ID>_<area>``


|   area  | age | gender | ethnicity |      household      |        address        | social_economics | area_work |         travel_mode_work          | company |
|---------|-----|--------|-----------|----------------------|-----------------------|-------------------|-----------|----------------------------------|-----|
| 110400  |  19 | female |   Maori   |   110400_0_373      | (-36.24773, 174.53497)|        4.0        |   -9999   |               NaN                | K_2_111100 |
| 110400  |  19 | female | European  |   110400_4_7_sp     |  (-36.3087, 174.77753)|        4.0        |   111300  | Bus | K_2_111100 |
| 110400  |  19 | female | European  |   110400_3_12      | (-36.30474, 174.56798)|        4.0        |   110400  |            Work_at_home           | K_2_111100 |
| 110400  |  19 |  male  |   Maori   |   110400_0_643     | (-36.28448, 174.56325)|        4.0        |   110400  |            Work_at_home           | K_2_111100 |
| 110400  |  19 | female | European  |    110400_0_64     |  (-36.2293, 174.50345)|        4.0        |   -9999   |               NaN                | K_2_111100 |
|   ...   | ... |  ...   |    ...    |         ...          |          ...          |        ...        |    ...    |               ...                | ... |
