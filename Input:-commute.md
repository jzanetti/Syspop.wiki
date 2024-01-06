## 4. Commute

The Commute dataset is used to simulate commuting in the synthetic population between the origin (e.g., home) and the destination (e.g., work). The dataset shows the number of people using different travel approaches for each origin-destination combination.

### 4.1 Home and work
The ``Home and work`` dataset includes the number of people traveling between work and home, the travel approaches in the dataset contains:

 - Work_at_home
 - Drive_a_private_car_truck_or_van
 - Drive_a_company_car_truck_or_van
 - Passenger_in_a_car_truck_van_or_company_bus
 - Public_bus
 - Train
 - Bicycle
 - Walk_or_jog
 - Ferry
 - Other

A sample dataset looks like:

| area_home | area_work | Work_at_home | Drive_a_private_car_truck_or_van | Drive_a_company_car_truck_or_van | ... | Bicycle | Walk_or_jog | Ferry | Other | Total |
|-----------|-----------|--------------|-----------------------------------|-----------------------------------|-----|---------|-------------|-------|-------|-------|
| 100100    | 100100    | 144          | 117                               | 33                                | ... | 0       | 21          | 0     | 6     | 330   |
| 100200    | 100200    | 210          | 93                                | 24                                | ... | 0       | 12          | 0     | 0     | 354   |
| 100400    | 100400    | 102          | 54                                | 6                                 | ... | 0       | 0           | 0     | 0     | 177   |
| 100500    | 100500    | 123          | 30                                | 9                                 | ... | 0       | 0           | 0     | 0     | 168   |
| 100600    | 100600    | 63           | 18                                | 0                                 | ... | 0       | 0           | 0     | 0     | 90    |
