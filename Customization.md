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