# Importing Data Using Osm2Po

Below are the steps that can be used to import OSM road networks and create topologies that can be used for *pgrServer* services using Osm2Po. Osm2Po is a Java application that converts OSM XML data files into a SQL file output that can be imported into PostgreSQL to create a table that contains the attributes and geometric data of the OSM file, and creates a topology on that data. 

For this example, the latest U.K. road network will be imported. This example also presupposes that PostgreSQL and PostGIS have already been successfully installed.

### Steps for importing data:

* download [Osm2Po](https://osm2po.de)

* apply fix in order for osm2po to create SQL files.
 
* download great-britain-latest.osm.pbf from [GeoFabrik](https://download.geofabrik.de/europe/great-britain.html)

* create the topology for great-britain

```
java -Xmx2g -jar osm2po-core-5.3.2-signed.jar cmd=c prefix=great_britain great-britain-latest.osm.pbf
```

* Create a PostgreSQL database named `pgr`.

```
createdb pgr
```

* Add the PostGIS extension into the database `pgr`

```
CREATE EXTENSION postgis;
```

* import the SQL file into PostgreSQL database `pgr`. 

```
psql -f great_britain_2po_4pgr.sql pgr
```

* create a spatial index on the Geographic Field

```
create index ukndx on great_britain_2po_4pgr using gist( geom_way );
```

* do a vacuum full on the table to update the table stats.

```
VACUUM FULL;
```

* and finally, create the *pgrserver* VIEW table that will be used by the pgrServer service.

```
create view pgrserver as select id,source,target,cost * 3600 as cost,geom_way as geom from great_britain_2po_4pgr  ;
```


**NOTE:** The cost value produced by osm2po is too small and confuses the routing algorithms. This is the reason why the cost is multiplied by *3600*.
