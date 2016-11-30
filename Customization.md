# Overlay graph
* Builds higher layers (level 1..N) from cell partitions (level 0)
* Creates new edges at layer X -> shortcuts calculated from routes in layer X-1

## Overlay data structures
![data](https://github.com/blahami2/routing-sara/blob/images/wiki/images/SARA_customization_data.png)
### OverlayBuilder
* represents OverlayGraph
* root class, controls all functionality for Overlay, Customization and Routing support
* contains Collection<OverLayer>
	
### SaraGraph<SaraNode, SaraEdge>
* the input for the OverlayBuilder
* each SaraNode contains reference to parent (Partition)Cells created by preprocessing

### ZeroGraph<ZeroNode, ZeroEdge>
* ZeroGraph represents layer 0
* extends SaraGraph and adds data structures and functionality required by Overlay
	
### OverLayer
* represents layer for levels 1-N
* contains Collection<OverlayCells>
	
### OverlayCell
* encapsulates SaraNode.PartitionCell
* adds data structures and functionality required by Overlay

#### Cells at level 1 contain SubZeroGraph 
* part of the SaraGraph converted to ZeroGraph for the Cell at layer 1
	
#### Cells at levels 1-N contain unidirectional SubOverlayGraph
* part of the OverlayGraph for the Cell at layer N
	
#### Two OverlayEdges are distinguished in this documentation to describe the OverlayGraph:
* CellEdge 
    * OverlayEdge inside cell where 
    * CellEdge.SourceNode (OverlayNode) is entry point - input into the cell
    * CellEgge.TargetNode (OverlayNode) is exit point - output from the cell
    * CellEdges form matrix EntryNodes x ExitNodes
* BorderEdge 
    * OverlayEdge between cells
				
#### OverlayGraph at particular level is represented by sequences

* EntryNode - CellEdge - ExitNode - BorderEdge - EntryNode …

![cell](https://github.com/blahami2/routing-sara/blob/images/wiki/images/SARA_customization_cellExitEntry.png)

### OverlayLift
* represents vertical connection among layers
* enables to navigate among OverlayCells and its Nodes and Edges among different layers

### ZeroBorder
* contains OverlayLifts and other information about one border in L0 ZeroGraph
* it is shared by Zero EntryZeroEdge and ExitZeroEdge

### OverlayBorder
* contains information about one border in L1+ OverlayGraph
* it is shared by Overlay EntryOverlayEdge and ExitOverlayEdge

## Concept of parallel Borders
* SaraEdge is a border edge when it starts and ends in diferent cells (at level 1).
* ONE Sara border edge is always represented in derived ZeroGraph by TWO parallel ZeroBorderEdges:
    * `exitZeroBorderEdge` and `entryZeroBorderEdge` (level 0)

* Two ZeroBorderEdges generate in higher levels 
* TWO parallel OverlayBorderEdges for ONEWAY SaraEdge
    * `exitOverlayEdge1` and `entryOverlayEdge1`
* and another TWO for DOUBLEWAY SaraEdge
    * `exitOverlayEdge2` and `entryOverlayEdge2`

### SaraBorderEdge
![border edge](https://github.com/blahami2/routing-sara/blob/images/wiki/images/SARA_customization_borderEdge.png)

### Disconnected Zero Exit-Entry borders
![zero](https://github.com/blahami2/routing-sara/blob/images/wiki/images/SARA_customization_zero.png)

* Each pair of border edges exit-entry can be in two modes:
    1. disconected 
        * "blind" node is assigned to the exitBorder.targetNode
        * "blind" node is assigned to the entryBorder.sourceNode
        * border is blind for routing
    1. connected
        * entryBorder.targetNode is assign to the exitBorder.targetNode
        * exitBorder.sourceNode is assign to the entryBorder.sourceNode
        * border is available for routing

* Layer itself does not contain any object with the OverlayGraph. OverlayGraph is "split" into cells. 
* Cell borders can be dynamically dis/connected and form one graph over entire layer or group of subGraphs etc.
* This conctept is used both for the customization and routing.

# Building OverLayers
* `SaraGraph` input is used to build overlays.

## Create layers
```java
// all SaraNodes contain same number of parent Cells
SaraNode firstNode = saraGraph.getFirstNode();
// level 1 cell:
Cell cell = firstNode.getCell();
int level = 0;	
while (cell != null) {
    level++;
    OverlayBuilder.addLayer(level);
    // level 2+ cells
    cell = cell.getParentCell();
}
```

## Collect cells for layers
```java
for (SaraNode node : saraGraph.getNodes()) {
    Overlacell = node.getCell();
    int level = 1;
    while (cell != null) {
        OverLayer layer = OverlayBuilder.getLayer(level);
        if (!layer.contains(cell)) {
            layer.addCell(cell)
        }
        cell = cell.getParentCell();
        level++;
    }
}
```

## Collect sub-cells
* for cells at levels 2-N sub-cells at level N-1 are collected:

```java
for (int level = 1; level < OverlayBuilder.layerCount - 1) {
    Overlay layer = OverlayBuilder.getLayer(level);
    for (OverlayCell cell : layer.getCells()) {
        cell.getParentCell.add(cell);
    }
}
```