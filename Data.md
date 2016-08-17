# Data format

## Temporary (SQLite)

### Input (initial)

![data_model](https://github.com/blahami2/routing-sra/blob/images/wiki/images/data/SRA_Data_Model.png)
<!--- 
#### Nodes
* id: integer
* turn_table_id: integer
* geom: geometry (point)

#### Edges
* id: integer
* source: integer
* target: integer
* oneway: boolean
* paid: boolean
* metric_length: float
* metric_speed_forward: float
* metric_speed_backward: float
* geom: geometry (linestring)

#### Node-to-edges
* node_id: integer
* order: integer
* edge_id: integer

#### Turn-tables
* id: integer

##### Turn-table values
* matrix_id: integer
* row_id: integer
* column_id: integer
* value: float
--->

# Data flow
![Data flow](https://github.com/blahami2/routing-sra/blob/images/wiki/images/data/SRA%20Data%20Flow.png)

## Preprocessing

### Filtering

### Assembly

### Overlay graph

## Query

### CUstomization

### Routing