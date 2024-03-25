# Synthetic diary

We produce synthetic population diary entries spanning a full day, encompassing the timeframe from T00 to T23. During this period, individuals partake in a range of activities, including household chores, professional engagements, commuting, educational pursuits, and visits to communal areas like supermarkets, restaurants, or pharmacies.

These activities can be chosen from either:

- A pre-defined catalog.
- A LLM created diary (e.g., obtained from ``etc/llm-diary``)

The synthetic diary can be created using:
```
from syspop import diary as syspop_diary
syspop_diary(output_dir="/tmp/syspop", activities_cfg=<USER DIARY CATALOG>, llm_diary_data=<LLM_DIARY_DATA>, map_loc_flag=<MAP_LOC_FLAG>)
```

where ``output_dir`` refers to the directory where the synthetic population presents (e.g., ``/tmp/syspop/syspop_base.parquet``). The output will be stored in the directory as ``<output_dir>/diaries.parquet``

- If we want to create the diary from a predefined catalog:
    - We need to set ``llm_diary_data`` to ``None``.
    - If there is an external defined activity configuration, we need to set it within ``<USER DIARY CATALOG>``. If it is not set, by default, the diary will be set up based on a predefined catalog ``DIARY_CFG``

- If we want to create the diary using LLM, we should set ``llm_diary_data`` as the output from the Syspop-LLM model.

## Default catalog:

A default activity catalog can be defined as below:

```

DIARY_CFG = {
    "worker": {
        "household": {"weight": 0.2499, "time_ranges": [(0, 8), (15, 24)]},
        "travel": {"weight": 0.15, "time_ranges": [(7, 9), (16, 19)]},
        "company": {"weight": 0.4, "time_ranges": [(9, 17)]},
        "supermarket": {"weight": 0.1, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.1, "time_ranges": [(7, 8), (18, 20)]},
        "pharmacy": {"weight": 0.0001, "time_ranges": [(0, 24)]},
    },
    "student": {
        "household": {"weight": 0.2999, "time_ranges": [(0, 8), (15, 24)]},
        "school": {"weight": 0.5, "time_ranges": [(9, 15)]},
        "supermarket": {"weight": 0.1, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.1, "time_ranges": [(7, 8), (18, 20)]},
        "pharmacy": {"weight": 0.0001, "time_ranges": [(0, 24)]},
    },
    "default": {
        "household": {"weight": 0.0599, "time_ranges": [(0, 24)]},
        "supermarket": {"weight": 0.2, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.2, "time_ranges": [(7, 8), (18, 20)]},
        "pharmacy": {"weight": 0.0001, "time_ranges": [(0, 24)]},
    },
}
```
The synthetic population is categorized into three groups: ``worker``, ``student``, and ``default`` (individuals not employed or enrolled in studies). Each activity is associated with two keys (``weight`` and ``time_ranges``). For instance, a ``worker`` may engage in the following activities:

* ``household``
* ``travel``
* ``company``
* ``supermarket``
* ``restaurant``
* ``pharmacy``

For example, during different time intervals, such as T00 to T08 or T15 to T24, the person may stay at home. Alternatively, they may go to work between T07 and T09 or between T16 and T19. Notably, at T09, the person could be either at home or at work. The likelihood of a person participating in a particular activity is determined by the associated ``weight``. A higher ``weight`` increases the probability of an individual choosing a specific activity when presented with multiple options.