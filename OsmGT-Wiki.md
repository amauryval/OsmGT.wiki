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

## Load Data

Before to present code lines, we have to present you some prerequisites informations about functions arguments.


You can load data from _[both roads and POIs]_ : 
1.  a location name (ex: Lyon)
2.  a bounding box (min_x=-74.018433, min_y=40.718087, max_x=-73.982749, max_y=40.733356)


You can load a specific network based on the transport mode _[only roads]_ : 
1.  vehicle mode
2.  pedestrian mode (freeway are not load here for example)
3.  _more will comming soon..._


You can add addtionals nodes on your next network _[only roads]_ : 
1.  with a nodes Geodataframe (attributes are preserved)


### Roads data

2 methods are available. 

* Get roads network from a location name : 

```python
from osmgt import OsmGt

roads_osmgt_initialized = OsmGt.roads_from_location(
    location_name="Lyon",
    mode="vehicle",  # or "pedestrian"
    additional_nodes=my_additional_nodes_gdf  # eat a GeoDataframe [optional]
)

# You can get the GeoDataframe
roads_gdf = roads_osmgt_initialized.get_gdf()

# You can get the graph-tool graph based on the roads gdf built
roads_gdf = roads_osmgt_initialized.get_graph()
```

Now you can play with the graph-tool library, compute some network analysis. 

Be careful: if you do some geometry changes on the output roads Geodataframe, the roads graph generated won't match anymore

* Get roads network from a bounding box: 

```python
from osmgt import OsmGt

roads_osmgt_initialized = OsmGt.roads_from_bbox(
    bbox_values=(min_x=-74.018433, min_y=40.718087, max_x=-73.982749, max_y=40.733356),
    mode="vehicle",  # or "pedestrian"
    additional_nodes=my_additional_nodes_gdf  # eat a GeoDataframe [optional]
)

# You can get the GeoDataframe
roads_gdf = roads_osmgt_initialized.get_gdf()

# You can get the graph-tool graph based on the roads gdf built
roads_gdf = roads_osmgt_initialized.get_graph()
```

### Pois data

2 methods are available. 

* Get POIs from a location name: 

```python
from osmgt import OsmGt

pois_gdf = OsmGt.pois_from_location(
    location_name="Lyon"
)

# Now we can use the GeoDataframe output as argument on the OsmGt.roads_from_bbox() method
# to add all the POIs found on the roads network !
```

* Get POIs from a bounding box: 

```python
from osmgt import OsmGt

pois_gdf = OsmGt.pois_from_bbox(
    bbox_values=(min_x=-74.018433, min_y=40.718087, max_x=-73.982749, max_y=40.733356),
)
```