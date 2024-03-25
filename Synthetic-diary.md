# Synthetic diary

### Introduction

We produce synthetic population diary entries spanning a full day, encompassing the timeframe from T00 to T23. During this period, individuals partake in a range of activities, including household chores, professional engagements, commuting, educational pursuits, and visits to communal areas like supermarkets, restaurants, or pharmacies.

These activities can be chosen from either:

- A pre-defined catalog.
- A LLM created diary (e.g., obtained from ``etc/llm-diary``)

The synthetic diary can be created using:
```
from syspop import diary as syspop_diary
syspop_diary(output_dir="/tmp/syspop", 
             activities_cfg=<USER DIARY CATALOG>, 
             llm_diary_data=<LLM_DIARY_DATA>, 
             map_loc_flag=<MAP_LOC_FLAG>)
```

where ``output_dir`` specifies the directory where the synthetic population will be stored(e.g., ``/tmp/syspop/syspop_base.parquet``).


- To create the diary from a predefined catalog:
    - Set ``llm_diary_data`` to None.
    - If an external activity configuration is available, it should be specified within ``<USER DIARY CATALOG>``. If not specified, the diary will default to using a predefined catalog named DIARY_CFG.

- If the diary is to be generated using LLM, ``llm_diary_data`` should be assigned the output from the Syspop-LLM model.

### A predefined catalog:

A default activity catalog can be defined as below:

```
DIARY_CFG = {
    "worker": {
        "random_seeds": ["household", "travel", "company"],
        "household": {
            "weight": 0.75,  # every 1.0 people, how many will do such an acitivity
            "time_ranges": [(0, 8), (15, 24)],
            "age_weight": None,
            "time_weight": {"0-5": 2.0, "5-6": 1.5, "20-23": 1.5},
            "max_occurrence": None,
        },
        "travel": {
            "weight": 0.15,
            "time_ranges": [(7, 9), (16, 19)],
            "age_weight": None,
            "time_weight": None,
            "max_occurrence": 6,
        },
......
```
The synthetic population is categorized into various groups such as ``worker``, ``student``, and an additional ``default`` (e.g., individuals not employed or enrolled in studies). Each activity is associated with five keys (``weight``, ``time_ranges``, ``age_weight``, ``time_weight`` and ``max_occurrence``). There is an additional variable called ``random_seeds``. For instance, in the above configuration, a ``worker`` may engage in the following activities:

* ``household``
* ``travel``

For example, during different time intervals, such as T00 to T08 or T15 to T24, the person may stay at home. Alternatively, they may go to travel between T07 and T09 or between T16 and T19. Notably, at T08, the person could be either at home or travelling. The likelihood of a person participating in a particular activity is determined by the associated ``weight``. A higher ``weight`` increases the probability of an individual choosing a specific activity when presented with multiple options.