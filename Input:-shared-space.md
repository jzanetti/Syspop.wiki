## 8. Shared space

For some spaces that people may visit regularly, and they are usually visited if they are nearby. A few classic examples of such spaces include supermarkets, restaurants and pharmacy. In Syspop, all shared space data should be provided in a similar format with the following information:

- _name_: the name of the space
- _latitude_: latitude of the space
- _longitude_: longitude of the space
- _area_: the geography area that the space located

For example, for supermarket we can have the data as:

| name           | latitude    | longitude   | area   |
|----------------| -------------|-------------|--------|
| supermarket_0  | -36.908078  | 174.755507  | 141200 |
| supermarket_1  | -41.272469  | 173.287298  | 304700 |
| supermarket_2  | -36.922632  | 174.783440  | 145000 |
| supermarket_3  | -41.287895  | 174.775251  | 251400 |
| supermarket_4  | -42.713954  | 170.969427  | 311500 |

In the above example, the name is formatted as ``<type of the space>_<ID>``.
