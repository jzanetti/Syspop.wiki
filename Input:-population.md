
The base population data includes:
- Number of total people (all ages, ehnicities and genders)
- Number of people (scaled to the number of total people) for different ethnicities _vs_ age
- Number of people (scaled to the number of total people) for different gender _vs_ age


The age must range from 0 to 100. For example:

### 1.1 Number of total people _vs_ age:

| area        |  0 | 1 | ... | 100 |
| ----------- |  - | - | --- | --- |
| area1       |  30| 50| ... | 10  |
| area2       |  50| 70| ... | 15  |
| ...         | ...|...| ... | ... |

### 1.2 Number of people for different ethnicities _vs_ age:

| area        | ethnicity | 0 | 1 | ... | 100 |
| ----------- | --------- | - | - | --- | --- |
| area1       | Asian     |2.1|1.5| ... | 0.3 |
| area1       | European  |3.0|7.2| ... | 0.1 |
| ...         | ...       |...|...| ... | ... |
| area2       | Asia      |6.0|5.3| ... | 20.0|
| ...         | ...       |...|...| ... | ... |

For instance, in a given area (e.g., ``area1``), the sum of 15-year-olds from various ethnic backgrounds (such as Asian, European, Māori, and Pacific Island) aligns with the total population count (_Section 1.1_) for that age group.

### 1.3 Number of people for different gender _vs_ age:

| area        | gender    | 0 | 1 | ... | 100 |
| ----------- | --------- | - | - | --- | --- |
| area1       | female    |1.0|5.0| ... | 0.4 |
| area1       | male      |2.0|12.| ... | 5.5 |
| ...         | ...       |...|...| ... | ... |
| area2       | female    |4.0|19.| ... | 15.0|
| ...         | ...       |...|...| ... | ... |

For instance, in a given area (e.g., ``area1``), the sum of 15-year-olds from different genders (such as male and female) aligns with the total population count (_Section 1.1_) for that age group.

### 1.4 Aligning population data using probability

Data collected from various sources often exhibit inconsistencies due to differences in survey or census methodologies, timing, and other factors. As a result, the same variable might have different values across different surveys, even for the same geographic area.

For instance, the total population reported in the 2018 census might differ from the population figures in immunization records from the same year.

To address these discrepancies, we establish a baseline value, typically derived from the most accurate and reliable source. We then adjust and map the variables from other surveys or censuses to align with this baseline value.

As above, we have several sets of population data:

>(A) Population data for different areas.
>
>(B) Population data for different areas by age group.
>
>(C) Population data for different areas by age and ethnicity.
>
>(D) Population data for different areas by age and gender.

In the Syspop package, we use the population data for different areas (A) as the baseline.

Aligning Age Group Data: First, we align (B) with (A). For example, if area XXX has 100 people in (A) but only 25 (summed from all age groups) in (B), we scale up the population for area XXX across all age groups by a factor of 100/25 = 4.0. This gives us (E), the scaled population data for different areas by age group.

Adjusting for Gender and Ethnicity with probability: Next, we convert the gender and ethnicity data ((C) and (D)) into percentages for each age group. For instance, if 60% of 15-year-olds are male and 40% are female, these percentages are applied to the population numbers from (E). This ensures that the adjusted population data by age, ethnicity, and gender aligns with the baseline (A).