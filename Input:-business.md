## 5.Business data

#### 5.1 Employer number for each business
Counts of employers for different business codes (e.g., A, B, C, etc.) and specific areas, are required. The following example illustrates this requirement:

|    area | business_code   |   employers_number |
|--------:|:-----------------|:-------------------:|
| 100100  | A               |               93   |
| 100200  | A               |              138  |
| 100400  | S               |               57   |
| 100500  | V               |               57   |
| 100600  | B               |               12   |

#### 5.2 Employee number (and gender ratio) for each business
Counts of employees, categorized by business codes (e.g., A, B, C, etc.) and specific areas, are essential for effectively assigning individuals to respective companies. The following example illustrates this requirement:

|    area | business_code   |   employees_number |   employee_male_ratio |   employee_female_ratio |
|--------:|:-----------------|:---------------------:|:----------------------:|:------------------------:|
| 100100  | A                |              190      |              0.688161  |               0.311839   |
| 100200  | A               |               190      |              0.688161  |               0.311839   |
| 100400  | A               |               50        |              0.688161  |               0.311839   |
| 100500  | A                |               95        |              0.688161  |               0.311839   |
| 100600  | A               |               30        |              0.688161  |               0.311839   |

Note that the male and female ratios are required.