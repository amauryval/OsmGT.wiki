Welcome to the OsmGT wiki!

# What is it ?

OsmGt is a geospatial python library to help you to play with [OpenStreetMap (OSM)](https://www.openstreetmap.org/) roads data and to do network analysis with [Graph-tool](https://graph-tool.skewed.de/). 

This library offers some main features : 
* get roads data into a Geodataframe ([GeoPandas](https://geopandas.org/)) : vehicle or pedestrian paths _[more coming soon]_
* generate a graph-tool graph linked to the roads GeoDataframe (topolygy checking and fixing)
* add new nodes on the network to extend you network analysis

Additional features about OpenStreetMap data are available
* get OSM point of interests

Also, OsmGt can be a tool to do some common network analysis:
* (a lot of ) shortest paths
* isochrone based on time and distance

Of course you can use the geodataframe and the graph without this functions according to your specific requirements.

# How to install it ?

```bash
conda install -c amauryval osmgt
```


# How to use it ?