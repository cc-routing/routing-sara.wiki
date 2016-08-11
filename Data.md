# Data format

## Temporary (SQLite)

### Input (initial)

#### Nodes
* id: integer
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

##### Node-to-turn-tables
* node_id: integer
* turn-table_id: integer

##### Turn-table values
* matrix_id: integer
* row_id: integer
* column_id: integer
* value: float