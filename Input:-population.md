
## 1. Population
The base population data includes:
- Number of total people (all ages, ehnicities and genders)
- Number of people (scaled to the number of total people) for different ethnicities _vs_ age
- Number of people (scaled to the number of total people) for different gender _vs_ age


The age must range from 0 to 100. For example:

#### 1.1 Number of total people _vs_ age:

| area        |  0 | 1 | ... | 100 |
| ----------- |  - | - | --- | --- |
| area1       |  30| 50| ... | 10  |
| area2       |  50| 70| ... | 15  |
| ...         | ...|...| ... | ... |

#### 1.2 Number of people for different ethnicities _vs_ age:

| area        | ethnicity | 0 | 1 | ... | 100 |
| ----------- | --------- | - | - | --- | --- |
| area1       | Asian     |2.1|1.5| ... | 0.3 |
| area1       | European  |3.0|7.2| ... | 0.1 |
| ...         | ...       |...|...| ... | ... |
| area2       | Asia      |6.0|5.3| ... | 20.0|
| ...         | ...       |...|...| ... | ... |

For instance, in a given area (e.g., ``area1``), the sum of 15-year-olds from various ethnic backgrounds (such as Asian, European, Māori, and Pacific Island) aligns with the total population count (_Section 1.1_) for that age group.

#### 1.3 Number of people for different gender _vs_ age:

| area        | gender    | 0 | 1 | ... | 100 |
| ----------- | --------- | - | - | --- | --- |
| area1       | female    |1.0|5.0| ... | 0.4 |
| area1       | male      |2.0|12.| ... | 5.5 |
| ...         | ...       |...|...| ... | ... |
| area2       | female    |4.0|19.| ... | 15.0|
| ...         | ...       |...|...| ... | ... |

For instance, in a given area (e.g., ``area1``), the sum of 15-year-olds from different genders (such as male and female) aligns with the total population count (_Section 1.1_) for that age group.