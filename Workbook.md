In this workbook, we show step-by-step how to create synthetic population for New Zealand

# Step 1: Prepare data

> Note that the __Step 1.1__ and __Step 1.2__ can be run via: ``make create_nz_data`` in the ``makefile``. In addition, if the __Step 1.3__ is carried out, this command will also copy the LLM diary output to the expected working directory. 

## Step 1.1: Collecting the raw input:

### 1.1.1 Data from IDI and local authorities
**Assuming that we want to store the inputs at the location of ``/tmp/input_test``:**

One good place to start with is borrowing the data from ``etc/data/raw_nz_latest``:

``cp -rf etc/data/raw_nz_latest /tmp/input_test``

### 1.1.2 Data from OSM
Within the above datasets, most data is obtained from New Zealand local authorities (e.g., the data are collected from __IDI__ or other places, see [here](https://github.com/jzanetti/Syspop/wiki/Input-data) for details.). However, some amenities are obtained from Open Street Map (OSM):

- Getting the latest amenities information by running: ``python etc/get_osm_data.py``
- Copy the latest information to the input directory: ``cp -rf <osm_output_dir> /tmp/input_test``, where ``<osm_output_dir>`` is the directory defined in ``get_osm_data.py``. For example:
    ```
    if __name__ == "__main__":
        region = NaN  # can be NaN, or sth like Auckland
        country = "New Zealand"
        ......
        output_dir = "etc/data/test"
    ```
    where the ``<osm_output_dir>`` in the above case is defined as ``etc/data/test``.

After the above steps, the raw input data directory will contain the files as:

<p align="left">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/raw_inputs_syspop.PNG" alt="Sample Image" width="15%">
</p>

## Step 1.2: Creating the inputs data in the right format:

After we collect all the required data (from Step 1), we need to write them in the right format we can use:

First we need to edit your local script to identify where the required data come from: we need to go to ``etc/scripts_nz/funcs/__init__.py``, and change the location in ``RAW_DATA={...}``. Then we can run the script:
```
etc/scripts_nz/create_nz_data.py
```

## Step 1.3: Creating diary for agents:

As noted in [Synthetic diary](https://github.com/jzanetti/Syspop/wiki/Synthetic-diary), we are able to create the agent diary from a LLM model. If we want to use the LLM model for this, we need to create it separately using the ``makefile`` provided in ``etc/llm-diary``. For example:
- Creating the diary for each type of agents: ``make create_diary``
- Combining diaries for all agents: ``make combine_diary``




