## Adding business

### 1. What is business data

The business data can include a diverse range of establishments, such as

- companies/employers, 
- educational institutions, 
- cinemas, 
- supermarkets, and 
- shared transportation services. 

These establishments represent the varied places people frequent or utilize in their daily lives, and share spaces with others. 

### 2. Business and commute
When incorporating business-related data, such as an individual's employer, it is essential to integrate both the business dataset (e.g., which sector the individual works for) and commute dataset (e.g., information illustrating the commuting patterns between home and work).

#### 2.1 Company/employer:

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

### 3. Shared transportation

Obtaining precise public transportation data, such as the real-time number of buses or the occupancy of a specific vehicle, can be a challenging task. To address this challenge (to make the share transportation simulation as realistic as possible), we rely on a set of assumptions for shared transportation based on the available information:

- Users: Utilizing information from commute datasets, we estimate the number of people traveling from one location (A) to another (B) using public transportation.

- Seat Usage: We assume an average daily usage for each seat, providing an estimate of how frequently a seat is occupied throughout the day.

- Vehicle Capacity: This represents the maximum number of individuals a single vehicle can accommodate, serving as another assumed value.

Using the above information, we can estimate the number of public vehicles (e.g., buses, trains, ferries) available between points A and B using the formula:

``number of vehicle`` = (``number of users`` / ``vehicle capacity``) * ``seat usage``

Subsequently, a random vehicle is assigned to an individual utilizing that specific type of public transportation. This approach allows for the generation of realistic scenarios based on the available data and assumptions.

> Note that we can choose whether the transportation routes happy on ``area`` or ``super area`` level (see [geography details](https://github.com/jzanetti/Syspop/wiki/Input:-geography)). For the New Zealand synthetic population, the term ``area`` corresponds to SA2, which proves to be too granular for establishing start/end points for routes. This granularity leads to an excess of small routes, particularly for trains, as it is impractical to have start/end points at every SA2 area. To address this, we make the assumption that routes occur only at the ``super area`` level, providing a more feasible and manageable framework for route planning and implementation.





