## Employer/employee linked data

Counts of employees and employers for different business codes (e.g., A, B, C, etc.) and specific areas. For example, the data looks like:

| area   | business_code | employer        | employee        |
|--------|---------------|-----------------|-----------------|
| 100100 | A             | 93              | 190             |
| 100200 | A             | 138             | 190             |
| 100300 | A             | 6               | 25              |
| 100400 | A             | 57              | 50              |
| 100500 | A             | 57              | 95              |

For each area, the data looks like:

| area   | business_code | employer        | employee        |
|--------|---------------|-----------------|-----------------|
| 100100 | A             | 93              | 190             |
| 100100 | C             | 0               | 6               |
| 100100 | E             | 12              | 6               |
| ...    | ...           | ...             | ...             |
| 100100 | I             | 6               | 9               |
| 100100 | K             | 6               | 0               |

## Income data

Also, there is income data which looks like:

| business_code | sex |   age   | ethnicity | value |
|---------------|-----|---------|-----------|-------|
| 137488        | Male   | 15-19   | Asian         | 166   |
| 137498        | Male   | 60-64   | European        | 1215  |
| 137508        | Male   | 65-999  | Asian         | 1247  |
| 137513        | Female   | 65-999  | European         | 945   |
| 137523        | Male   | 20-24   | Maori         | 1036  |
| ...           | ... | ...     | ...       | ...   |
| 146438        | Female   | 50-54   | Pacific         | 3165  |
