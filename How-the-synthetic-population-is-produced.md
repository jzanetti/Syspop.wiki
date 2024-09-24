# How the synthetic population is produced:

## Ensuring Data Consistency
Data collected from various sources often exhibit inconsistencies due to differences in survey or census methodologies, timing, and other factors. As a result, the same variable might have different values across different surveys, even for the same geographic area.

For instance, the total population reported in the 2018 census might differ from the population figures in immunization records from the same year.

To address these discrepancies, we establish a baseline value, typically derived from the most accurate and reliable source. We then adjust and map the variables from other surveys or censuses to align with this baseline value.

### Aligning population data using probability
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

