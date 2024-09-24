# How the synthetic population is produced:

## 1. Data preparation
Data collected from various sources often exhibit inconsistencies due to differences in survey or census methodologies, timing, and other factors. As a result, the same variable might have different values across different surveys, even for the same geographic area.

For instance, the total population reported in the 2018 census might differ from the population figures in immunization records from the same year.

To address these discrepancies, we establish a baseline value, typically derived from the most accurate and reliable source. We then adjust and map the variables from other surveys or censuses to align with this baseline value.

### 1.1 Aligning population data using probability
We have several sets of population data:

>(A) Population data for different areas.
>
>(B) Population data for different areas by age group.
>
>(C) Population data for different areas by age and ethnicity.
>
>(D) Population data for different areas by age and gender.

In the Syspop package, we use the population data for different areas (A) as the baseline.

- Aligning Age Group Data:
First, we align (B) with (A). For example, if area XXX has 100 people in (A) but only 25 (summed from all age groups) in (B), we scale up the population for area XXX across all age groups by a factor of 100/25 = 4.0. This gives us (E), the scaled population data for different areas by age group.

- Adjusting for Gender and Ethnicity with probability:
Next, we convert the gender and ethnicity data ((C) and (D)) into percentages for each age group. For instance, if 60% of 15-year-olds are male and 40% are female, these percentages are applied to the population numbers from (E). This ensures that the adjusted population data by age, ethnicity, and gender aligns with the baseline (A).

The output would be scaled population (grouped by age) by gender (or by ethnicity). For example,

| area   | gender | 0        | 1        | 2        | 3        | 4        | 5        |
|--------|--------|----------|----------|----------|----------|----------|----------|
| 100100 | female | 7.280005 | 7.280005 | 7.280005 | 7.280005 | 7.280005 | 7.280005 |
| 100100 | male   | 8.736007 | 8.736007 | 8.736007 | 8.736007 | 8.736007 | 8.736007 |
| 100200 | female | 19.352681| 19.352681| 19.352681| 19.352681| 19.352681| 19.352681|
| 100200 | male   | 20.687349| 20.687349| 20.687349| 20.687349| 20.687349| 20.687349|
| 100400 | female | 7.048714 | 7.048714 | 7.048714 | 7.048714 | 7.048714 | 7.048714 |

| area   | ethnicity | 0        | 1        | 2        | 3        | 4        |
|--------|-----------|----------|----------|----------|----------|----------|
| 100100 | European  | 5.700708 | 5.700708 | 5.700708 | 5.700708 | 5.700708 |
| 100100 | Maori     | 8.901105 | 8.901105 | 8.901105 | 8.901105 | 8.901105 |
| 100100 | Pacific   | 1.000124 | 1.000124 | 1.000124 | 1.000124 | 1.000124 |
| 100100 | Asian     | 0.300037 | 0.300037 | 0.300037 | 0.300037 | 0.300037 |
| 100100 | MELAA     | 0.100012 | 0.100012 | 0.100012 | 0.100012 | 0.100012 |
| ...    | ...       | ...      | ...      | ...      | ...      | ...      |
| 343000 | European  | 3.500435 | 3.500435 | 3.500435 | 3.500435 | 3.500435 |

### 1.2 Creating household

The household has the columns such as:
- area
- household composition (number of adults and children)
- the number of households
- the percentage of the households for the area

The data looks like:

| area   | adults | children | num | percentage |
|--------|--------|----------|-----|------------|
| 100100 | 0      | 1        | 3   | 0.004138   |
| 100100 | 0      | 2        | 4   | 0.005517   |
| 100100 | 1      | 0        | 142 | 0.195862   |
| 100100 | 1      | 1        | 14  | 0.019310   |
| 100100 | 1      | 2        | 15  | 0.020690   |
| ...    | ...    | ...      | ... | ...        |

And for each area, we have sth like (extracted from the above):
| area   | adults | children | num | percentage |
|--------|--------|----------|-----|------------|
| 100100 | 0      | 1        | 3   | 0.004138   |
| 100100 | 0      | 2        | 4   | 0.005517   |
| 100100 | 1      | 0        | 142 | 0.195862   |
| 100100 | ...      | ...        | ...| ...|
| 100100 | 1      | 2        | 15  | 0.020690   |
| 100100 | 1      | 3        | 3   | 0.004138   |

The percentage sum for the above will be 1.0.

