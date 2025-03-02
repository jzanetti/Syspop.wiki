Household composition is determined by the count of people and dependent children in a family. For example:

|   area   | adults | children |  value|
|----------|--------|----------|-------|
| 100100   |   0    |    1     |   3   |
| 100100   |   0    |    2     |   4   |
| 100100   |   1    |    0     |  142  |
| 100100   |   1    |    1     |  14   |
| 100100   |   1    |    2     |  15   |
| ...      |  ...   |   ...    |  ...  |


The value ``num`` in the dataset represents the number of household.

Optionally, there could be one column indicating the indicative ethnicity of the household. So the above dataset becomes:

|   area   | adults | children | ethnicity |  value|
|----------|--------|----------|-----------|-------|
| 100100   |   0    |    1     | Maori     |  3    |
| 100100   |   0    |    2     | European  |  4    |
| 100100   |   1    |    0     | European  |  142  |
| 100100   |   1    |    1     |  Asian    |  14   |
| 100100   |   1    |    2     |  Pacific  |  15   |
| ...      |  ...   |   ...    |  ...      |  ...  |