OpenStreetMap (OSM) offers a diverse array of geographic objects, including malls, hospitals, restaurants, and more. For detailed information on OSM objects, refer to the documentation available [here](https://wiki.openstreetmap.org/wiki/Map_features).

**Syspop** simplifies the process by providing a script at ``etc/get_osm_data.py``, designed to retrieve the locations of specific objects chosen from OSM. These locations can then serve as inputs for generating synthetic populations.

The output from ``etc/get_osm_data.py`` looks like:

| Name          | Latitude      | Longitude     |
|---------------|---------------|---------------|
| restaurant_0  | -36.8506597   | 174.7643444   |
| restaurant_1  | -36.8305752   | 174.7975109   |
| restaurant_2  | -36.7882055   | 175.0814461   |
| restaurant_3  | -36.880311    | 174.8116818   |

Note that when prepare the New Zealand data using ``make create_nz_data``, user will be asked if OSM should be re-run. If yes, ``etc/get_osm_data.py`` will be triggered accordingly (however it is a very time consuming process). See details [here](https://github.com/jzanetti/Syspop/wiki/Input-data)
