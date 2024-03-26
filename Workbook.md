In this workbook, we show step-by-step how to create synthetic population for New Zealand

## Step 1: Collecting the raw input:

### 1.1 Data from IDI and local authorities
**Assuming that we want to store the inputs at the location of ``/tmp/input_test``:**

One good place to start with is borrowing the data from ``etc/data/raw_nz_latest``:

``cp -rf etc/data/raw_nz_latest /tmp/input_test``

### 1.2 Data from OSM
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

## Step 2: Creating the inputs data in the right format:

After we collect all the required data (from Step 1), we need to write them in the right format we can use:

First we need to edit your local script to identify where the required data come from: we need to go to ``etc/scripts_nz/funcs/__init__.py``, and change the location in ``RAW_DATA={...}``. Then we can run the script:
```
etc/scripts_nz/create_nz_data.py
```

> Note that the Step 1 and Step 2 can be run via: ``make create_nz_data`` in the ``makefile``


