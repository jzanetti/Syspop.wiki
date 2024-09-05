In this workbook, we show step-by-step how to create synthetic population for New Zealand

# Step 1: Prepare data

The required input data for creating synthetic population for New Zealand can be created by running the wrapper ``make create_nz_data`` through the ``makefile``, this command will be:

>  - Collecting required raw input (Step 1.1)
>  - Copying the raw input to a predefined directory ``<raw_data_dir>``
>  - If Step 1.2 is being carried out, copy the LLM diary data to ``<raw_data_dir>``

Read ``etc/scripts_nz/create_nz_data.bash`` for more details.


## Step 1.1: Collecting the raw input:

### 1.1.1 Data from IDI and local authorities
First we need to store all the data from IDI and local authorities (e.g., MoH, MoT etc.) in ``<raw_data_dir>``. See an example in ``etc/data/raw_nz_latest``.

### 1.1.2 Data from OSM
Within the above datasets, most data is obtained from New Zealand local authorities (e.g., the data are collected from __IDI__ or other places, see [here](https://github.com/jzanetti/Syspop/wiki/Input-data) for details.). However, some amenities are obtained from Open Street Map (OSM). If we want to have updated amenities, we can run 

``python etc/get_osm_data.py``

Note that the output from ``get_osm_data.py`` should be obtained by adjusting the file as below (the output directory should match ``<raw_data_dir>`` defined in the Step 1.1.1):

```
    if __name__ == "__main__":
        region = NaN  # can be NaN, or sth like Auckland
        country = "New Zealand"
        ......
        query_results(query_keys, region, country, output=<raw_data_dir>)
```

## Step 1.2: Creating diary for agents (optional):

As noted in [Synthetic diary](https://github.com/jzanetti/Syspop/wiki/Synthetic-diary), we are able to create the agent diary from a LLM model. If we want to use the LLM model for this, we need to create it separately using the ``makefile`` provided in ``etc/llm-diary``. For example:
- First, creating the diary for each type of agents: ``make create_diary``
- Second, combining diaries for all agents: ``make combine_diary``

From the above two steps, we will have many diagnostic graphs related to people's schedule, and a file called ``llm_diary.pickle`` storing all the related data

## Step 1.3: Creating the inputs data in the right format:

After we collect all the required data (from Step 1.1 and Step 1.2), we need to write them in the right format we can use:

First we need to edit your local script to identify where the required data come from: we need to go to ``etc/scripts_nz/funcs/__init__.py``, and change the location in ``RAW_DATA={...}``. Then we can run the script:
```
python etc/scripts_nz/create_nz_data.py
```

# Step 2: Create synthetic data
An sample script is provided in `syspop/run_nz.py`. Alternatively, you can run `make run_syspop_nz` to trigger the workflow


