# Data format

## Temporary (SQLite)

### Input (initial)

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

![data_model](https://github.com/blahami2/routing-sra/blob/development/wiki/images/data/SRA_Data_Model.png)