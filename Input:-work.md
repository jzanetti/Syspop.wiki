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
| 137488        | 1   | 15-19   | 1         | 166   |
| 137498        | 1   | 60-64   | 1         | 1215  |
| 137508        | 1   | 65-999  | 1         | 1247  |
| 137513        | 1   | 65-999  | 2         | 945   |
| 137523        | 1   | 20-24   | 1         | 1036  |
| ...           | ... | ...     | ...       | ...   |
| 146438        | 1   | 50-54   | 1         | 3165  |
