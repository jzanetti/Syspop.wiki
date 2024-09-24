# How the synthetic population is produced:

## Ensuring Data Consistency
Data collected from various sources often exhibit inconsistencies due to differences in survey or census methodologies, timing, and other factors. As a result, the same variable might have different values across different surveys, even for the same geographic area.

For instance, the total population reported in the 2018 census might differ from the population figures in immunization records from the same year.

To address these discrepancies, we establish a baseline value, typically derived from the most accurate and reliable source. We then adjust and map the variables from other surveys or censuses to align with this baseline value.

#### Aligning population data
We have multiple population data, e.g., (A) the population data for different areas, (B) the population data for different areas at different age group, (C) the population data for different area at different age and ethnicity group, and (D) the population data for different areas at different age and gender group. 

In the Syspop package, we use the population data for different areas as the baseline. 
- First we align (B) to (A), for example, if area XXX has 100 people in (A) while only 25 (summed from all age groups) in (B). Then we scaling up the population for the area XXX, for all age groups, by 100/25 = 4.0. From this step, we have the (D) scaled population data for different areas at different age groups.

- 

