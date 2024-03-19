In this workbook, we show step-by-step how to create synthetic population for New Zealand

## Step 1: Creating the inputs data for running ``Syspop``:

Assuming that we want to store the inputs at the location of ``/tmp/input_test``:

One good place to start with is using the data from ``etc/data/raw_nz_latest``:

``cp -rf etc/data/raw_nz_latest /tmp/input_test``

Within the above datasets, most data is static (e.g., the data are collected from __IDI__ or other places, see [here](https://github.com/jzanetti/Syspop/wiki/Input-data) for details.). However, some amenities are obtained from OSM and can be dynamically updated:

- Getting the latest amenities information: ``python etc/get_osm_data.py``
- Copy the latest information to the input directory: ``cp -rf <osm_output> /tmp/input_test``, where ``<osm_output>`` is the directory defined in ``get_osm_data.py``.