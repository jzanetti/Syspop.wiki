In this workbook, we show step-by-step how to create synthetic population for New Zealand

## Step 1: Collecting the inputs data for running ``Syspop``:

Assuming that we want to store the inputs at the location of ``/tmp/input_test``:

One good place to start with is using the data from ``etc/data/raw_nz_latest``:

``cp -rf etc/data/raw_nz_latest /tmp/input_test``

Within the above datasets, most data is static (e.g., the data are collected from __IDI__ or other places, see [here](https://github.com/jzanetti/Syspop/wiki/Input-data) for details.). However, some amenities are obtained from OSM and can be dynamically updated:

- Getting the latest amenities information: ``python etc/get_osm_data.py``
- Copy the latest information to the input directory: ``cp -rf <osm_output> /tmp/input_test``, where ``<osm_output>`` is the directory defined in ``get_osm_data.py``.

## Step 2: Creating the inputs data in the right format:

After we collect all the required data (from Step 1), we need to write them in the right format we can use:

First we need to edit your local script to identify where the required data come from: we need to go to ``etc/scripts_nz/funcs/__init__.py``, and change the location in ``RAW_DATA={...}``. Then we can run the script:
```
etc/scripts_nz/create_nz_data.py
```