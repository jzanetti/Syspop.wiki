## 4.Business data

#### 4.1 Employer & employee number (and gender ratio) dataset for each business
Counts of both employers and employees, categorized by business codes (e.g., A, B, C, etc.) and specific areas, are essential for effectively assigning individuals to respective companies. The following example illustrates this requirement:

|    area | business_code   |   employers_number |   employees_number |   employee_male_ratio |   employee_female_ratio |
|--------:|:-----------------|:-------------------:|:---------------------:|:----------------------:|:------------------------:|
| 100100  | A               |               93   |              190      |              0.688161  |               0.311839   |
| 100200  | A               |              138  |               190      |              0.688161  |               0.311839   |
| 100400  | A               |               57   |               50        |              0.688161  |               0.311839   |
| 100500  | A               |               57   |               95        |              0.688161  |               0.311839   |
| 100600  | A               |               12   |               30        |              0.688161  |               0.311839   |

Note that the male/female ratios must be provided.
