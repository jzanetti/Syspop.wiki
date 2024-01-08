# Adding business and commute

## 1. Introduction

The business data can include a diverse range of establishments, such as

- companies/employers, 
- educational institutions, 
- cinemas, 
- supermarkets, and 
- shared transportation services. 

These establishments represent the varied places people frequent or utilize in their daily lives, and share spaces with others. 

People need to travel between their homes and the location of their business (e.g., commuting between home and work). Therefore, commute data is needed here. The commute data includes:

- The start and end areas (e.g., the start area can be the location of home, and the end area can be the location of work).
- How people travel (e.g., by bus, car, etc.).
- If they use public transportation, information on which vehicle they use (e.g., the bus ID, etc.).

## 2. Data processing
As noted above, when incorporating business-related data, such as an individual's employer, it is essential to integrate both the business dataset (e.g., which sector the individual works for) and commute dataset (e.g., information illustrating the commuting patterns between home and work).

The input data for this are:

- [base population (pre-generated synthetic data)](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population)
- [geography hierarchy data](https://github.com/jzanetti/Syspop/wiki/Input:-geography#21-geography-hierarchy)
- [business data](https://github.com/jzanetti/Syspop/wiki/Input:-business)
- [commute dataset](https://github.com/jzanetti/Syspop/wiki/Input:-commute#4-commute)

### 2.1 Business data:

Individuals in the synthetic population are affiliated with specific business (e.g., an employer or a school etc.) based on their age. This comprehensive dataset is constructed by integrating information from [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population) and [business data](https://github.com/jzanetti/Syspop/wiki/Input:-business).

> For the employer/employee related data, it's important to note that the employee counts in both the ``business data`` and ``commute data (home and work)`` are derived from distinct sources. Consequently, there may be discrepancies between the two datasets. In this context, we consider the ``business data`` as the reference standard and align the employee counts from the ``commute data (home and work)`` to match it.

An example of business data is shown below, an additional column ``company`` is added in the dataset:

|   area  | age | gender | ethnicity |      household      |        address        | social_economics | company |
|---------|-----|--------|-----------|----------------------|-----------------------|-------------------|-----------|
| 110400  |  19 | female |   Maori   |   110400_0_373      | (-36.24773, 174.53497)|        4.0        | K_2_111100 |
| 110400  |  19 | female | European  |   110400_4_7_sp     |  (-36.3087, 174.77753)|        4.0        | K_2_111100 |
| 110400  |  19 | female | European  |   110400_3_12      | (-36.30474, 174.56798)|        4.0        | K_2_111100 |
| 110400  |  19 |  male  |   Maori   |   110400_0_643     | (-36.28448, 174.56325)|        4.0        | K_2_111100 |
| 110400  |  19 | female | European  |    110400_0_64     |  (-36.2293, 174.50345)|        4.0        | K_2_111100 |
|   ...   | ... |  ...   |    ...    |         ...          |          ...          |        ...        |  ... |

The ``company`` indicates the company name with the format of ``<business code>_<business ID>_<area>``.

### 2.2 Commute data:

#### 2.2.1 Basic commute information

The commute dataset is used to show how people travel between business and home. It is built on top of the [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population) and [commute dataset](https://github.com/jzanetti/Syspop/wiki/Input:-commute#4-commute), each individual (e.g., within the working age) is assigned a destination (e.g., work) and the travel method for travelling between origin (e.g., home) and destination (e.g., work).

An example of business data is given below, three additional columns, namely

- ``company``
- ``area_work`` and 
- ``travel_mode_work`` 

have been introduced. The ``area_work`` column denotes the area ID designated for work, while the associated mode of travel is indicated in the ``travel_mode_work`` column (e.g., utilizing a bus, working from home, etc.). In cases where an individual is not employed or lacks work-related travel information, the ``area_work`` is represented as ``-9999``, and the ``travel_mode_work`` is denoted as ``NaN``.

An example is given below:

|   area  | age | gender | ethnicity |      household      |        address        | social_economics | area_work |         travel_mode_work          | company |
|---------|-----|--------|-----------|----------------------|-----------------------|-------------------|-----------|----------------------------------|-----|
| 110400  |  19 | female |   Maori   |   110400_0_373      | (-36.24773, 174.53497)|        4.0        |   -9999   |               NaN                | K_2_111100 |
| 110400  |  19 | female | European  |   110400_4_7_sp     |  (-36.3087, 174.77753)|        4.0        |   111300  | Bus | K_2_111100 |
| 110400  |  19 | female | European  |   110400_3_12      | (-36.30474, 174.56798)|        4.0        |   110400  |            Work_at_home           | K_2_111100 |
| 110400  |  19 |  male  |   Maori   |   110400_0_643     | (-36.28448, 174.56325)|        4.0        |   110400  |            Work_at_home           | K_2_111100 |
| 110400  |  19 | female | European  |    110400_0_64     |  (-36.2293, 174.50345)|        4.0        |   -9999   |               NaN                | K_2_111100 |
|   ...   | ... |  ...   |    ...    |         ...          |          ...          |        ...        |    ...    |               ...                | ... |

#### 2.2.2 Shared transportation

Obtaining precise public transportation data, such as the real-time number of buses or the occupancy of a specific vehicle, can be a challenging task. To address this challenge (to make the share transportation simulation as realistic as possible), we rely on a set of assumptions for shared transportation based on the available information:

- **Users**: Utilizing information from commute datasets, we estimate the number of people traveling from one location (A) to another (B) using public transportation.
- **Seat Usage**: We assume an average daily usage for each seat, providing an estimate of how frequently a seat is occupied throughout the day.
- **Vehicle Capacity**: This represents the maximum number of individuals a single vehicle can accommodate, serving as another assumed value.

Using the above information, we can estimate the shared trips of using public vehicles (e.g., buses, trains, ferries) available between points A and B using the formula:

``number of vehicle trips`` = (``number of users`` / ``vehicle capacity``) * ``seat usage``

To understand the above, consider the bus scenario as an example:

- Step 1: ``number of users / vehicle capacity``: This determines the number of vehicles required if each bus operates once a day (one trip). For instance, if there are 100 users daily and the bus capacity is 20, then 5 buses (each bus with one trip) would be necessary to transport all users.

- Step 2: ``seat usage``: In reality, vehicles seldom operate only at one trip a day. To account for this, for example, we assume each bus operate at full capacity for 2 trips a day (this is an average estimation, in reality, one bus will operate many times a day, but not on full capacity), so we set ``seat usage`` to 2. Using the previous example, the adjusted number of distinct bus trips for this specific route would be calculated as (100 / 20) * 2 = 10". So, all the users will be assigned to 10 distinct trips a day.

Subsequently, a random vehicle is assigned to an individual utilizing that specific type of public transportation. This approach allows for the generation of realistic scenarios based on the available data and assumptions.

Note that:
- Each trip is defined between the areas of home and business (e.g., so there is no change of bus/train, and all the travel between home and work is considered as start-to-end service without middle point)

- The choice of transportation routes can be made at either the ``area`` or ``super area`` level (refer to [geography details](https://github.com/jzanetti/Syspop/wiki/Input:-geography)). In the context of the New Zealand synthetic population, 'area' corresponds to SA2, which, due to its granularity, proves to be excessively detailed for establishing start/end points for routes. This granularity results in an abundance of small routes, particularly problematic for trains, where having start/end points at every SA2 area is impractical. To address this issue, we adopt the assumption that routes occur exclusively at the ``super area`` level. This assumption provides a more practical and manageable framework for route planning and implementation.

An example of the business + commute dataset looks like:

|   |  area | age | gender | ethnicity |         household         |       address        | social_economics | area_work | travel_mode_work |   company    |   public_transport_trip   |
|---|-------|-----|--------|-----------|--------------------------|----------------------|------------------|-----------|------------------|--------------|---------------------------|
|8086| 110700|  59 | female | European  | 110700_1_random48        | (-36.66926, 174.43842)| 5.0              | 112600    | Train            | L_71_112600  | work_Train_50460_50500_0   |
|8212| 110700|  62 | male   | European  | 110700_0_342             | (-36.66994, 174.40724)| 5.0              | 116100    | Train            | L_116_116100 | work_Train_50460_50610_0   |
|9450| 110800|  26 | male   | European  | 110800_1_random101       | (-36.46854, 174.46377)| 5.0              | 113000    | Train            | S_20_113000  | work_Train_50410_50480_0   |
|9489| 110800|  28 | male   | European  | 110800_0_181             | (-36.36644, 174.48658)| 5.0              | 113000    | Train            | S_11_113000  | work_Train_50410_50480_0   |
|9805| 110800|  43 | male   | European  | 110800_0_143             | (-36.36644, 174.48658)| 5.0              | 113000    | Train            | E_32_113000  | work_Train_50410_50480_0   |






