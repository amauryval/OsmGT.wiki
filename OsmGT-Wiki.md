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


Before to present code lines, we have to present you some prerequisites informations about functions arguments.


You can load/compute data from: 
1.  a location name (ex: Lyon)
2.  a bounding box (min_x=-74.018433, min_y=40.718087, max_x=-73.982749, max_y=40.733356)


You can load a specific network based on the transport mode: 
1.  vehicle mode: will create a directed graph, because direction are important
2.  pedestrian mode (freeway are not load here for example): will create an undirected graph
3.  _more will comming soon..._


## Load data

### Roads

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
roads_graph = roads_osmgt_initialized.get_graph()
```

As you can add addtionals nodes on your next network: 
1.  with a nodes Geodataframe (attributes are preserved)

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
# the topology processing generate a column named "topo_uuid" used as unique id for each features, because the network has been fixing (intersection, connection...)
# OSM attributes are present, especially the OSM ID named "id" (not unique after processing)

# You can get the graph-tool graph based on the roads gdf built
roads_graph = roads_osmgt_initialized.get_graph()
```

### Pois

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

## Play with theoutput data

Now you have load some data. So we can play with the graph-tool library, compute some network analysis. 

We are starting with this:
```
from osmgt import OsmGt

pois_gdf = OsmGt.pois_from_bbox(
    bbox_values=(min_x=-74.018433, min_y=40.718087, max_x=-73.982749, max_y=40.733356),
)

roads_osmgt_initialized = OsmGt.roads_from_bbox(
    bbox_values=(min_x=-74.018433, min_y=40.718087, max_x=-73.982749, max_y=40.733356),
    mode="vehicle",
    additional_nodes=pois_gdf
)

# You can get the GeoDataframe
roads_gdf = roads_osmgt_initialized.get_gdf()

# You can get the graph-tool graph based on the roads gdf built
roads_graph = roads_osmgt_initialized.get_graph()
```

Be careful: if you do some geometry changes on the output roads Geodataframe, the roads graph generated won't match anymore, because the link between them is based on **the node wkt geometry value** :
* graph is build with the start and end geom wkt nodes of each road lines
* graph edge are based on the "topo_uuid" linestring value
* graph edge wiegth based on the line length

That's why the graph-tool graph have some specified methods to link the roads GeoDataframe: 
```
roads_graph = roads_osmgt_initialized.get_graph()

# find a specific vertex based on the name (means geom wkt)
a_vertex = roads_graph.find_vertex_from_name("POINT (1 0)")  # vertex (or node)
an_edge = roads_graph.find_edge_from_name("10_0")  # edge (meaning linestring on the GeoDataframe)

# find a specific edge/vertex based on a graph-tool edge/vertex
an_edge = roads_graph.edge_names[a_graph_tool_edge]
a_vertex = roads_graphaph.vertex_names[a_graph_tool_vertex]
``` 

So if you are doing a shortest path computing with graph-tool based on the graph, you can link the shortest path output with your GeoDataframe with these methods. You can see an example [HERE](https://amauryval.github.io/osmgt/).

