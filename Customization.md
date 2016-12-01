# Overlay graph
* Overlay uses cell partition and builds higher layers (level 1..N) over basic routing graph (level 0).
* Some Edges in OverlayGraph at layer N represent shortcuts calculated from routes in layer N-1.

## Overlay data structures
![data](https://github.com/blahami2/routing-sara/blob/images/wiki/images/SARA_customization_data.png)
### OverlayBuilder
* represents entire OverlayGraph
* root class, controls all functionality for Overlay, Customization and Routing support
* contains Collection&lt;OverLayer&gt;
	
### SaraGraph&lt;SaraNode, SaraEdge&gt;
* the input for the OverlayBuilder
* each SaraNode contains reference to parent (Partition)Cells created by preprocessing

### ZeroGraph&lt;ZeroNode, ZeroEdge&gt;
* ZeroGraph represents layer 0
* extends SaraGraph and adds data structures and functionality required by Overlay
	
### OverLayer
* represents one layer for levels 1-N
* contains Collection&lt;OverlayCells&gt;
	
### OverlayCell
* encapsulates SaraNode.PartitionCell
* adds data structures and functionality required by Overlay

#### Cells at level 1 contain SubZeroGraph 
* part of the SaraGraph converted to ZeroGraph for the Cell at layer 1
	
#### Cells at levels 1-N contain directed SubOverlayGraph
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
* contains Collection&lt;OverlayNodes&gt; in different layer over one border ZeroNode

### ZeroBorder
* contains 4 OverlayLifts over border nodes: 
    * edge in forward direction: exit1 lift over source node + entry1 lift over target node
    * edge in backward direction: exit2 lift over target node + entry2 lift over source node
* + other information about one border in L0 ZeroGraph
* it is shared by Zero EntryZeroEdge and ExitZeroEdge

### OverlayBorder
* contains information about one border in L1+ OverlayGraph
* it is shared by Overlay EntryOverlayEdge and ExitOverlayEdge

## Concept of parallel Borders
* SaraEdge is a border edge when it starts and ends in diferent cells (at level 1).
* ONE Sara border edge is always represented in derived ZeroGraph by TWO parallel ZeroBorderEdges:
    * `exitZeroBorderEdge` and `entryZeroBorderEdge` (level 0)

* Two ZeroBorderEdges generate in higher levels:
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
for (int level = 1; level < OverlayBuilder.layerCount - 1; level++) {
    Overlay layer = OverlayBuilder.getLayer(level);
    for (OverlayCell cell : layer.getCells()) {
        cell.getParentCell.add(cell);
    }
}
```

## Find border edges in SaraGraph
* core function for overlay graph building
* checks levels where SaraEdge is a border edge and creates related border edges and data:

```java
for (SaraEdge saraEdge : saraGraph.getEdges()) {
    // get level 1 cells for source and target nodes of sara edge
    OverlayCell sourceCell = OverlayBuilder.getOverlayCell(saraEdge.getSourceNode().getParentCell());
    OverlayCell targetCell = OverlayBuilder.getOverlayCell(saraEdge.getTargetNode().getParentCell());

    // check for zero border at level 1
    if (sourceCell == targetCell) {
        // edge is inside cell at level 1
        ZeroEdge zeroEdge = new ZeroEdge(saraEdge);
        sourceCell.zeroGraph.add(zeroEdge)
    } else {
        // edges is border between cells at level 1
        // border SaraEdge is represent by 2 pararel blind ZeroEdges
        ZeroNode blindExitTarget = new ZeroNode(saraEdge.targetNode);
        ZeroEdge zeroExit = new ZeroEdge(saraEdge.sourceNode, blindExitTarget)
		
        ZeroNode blindEntrySource = new ZeroNode(saraEdge.sourceNode);
        ZeroEdge zeroEntry = new ZeroEdge(blindEntrySource, saraEdge.targetNode);

        // 1 SaraEdge is converted to 2 zeroEdges 
        // and becomes part of two zeroGraphs in neighbouring cells:
        sourceCell.zeroGraph.add(zeroExit);
        targetCell.zeropGraph.add(zeroEntry);

        // exntry + exit share ZeroBorder data
        ZeroBoder zeroBorder = new ZeroBoder(zeroExit, zeroEntry)

        // create and check Overlay borders at levels 1+
        for (OverLayer layer : OverlayBuilder.layers) {
            // forward direction: SaraEdge source->target 
            OverlayEdge overExit1 = sourceCell.addExitBorder(zeroExit);
            OverlayEdge overEntry1 = targetCell.addEntryBorder(zeroEntry);
            OverlayBorder overBorder1 = new OverlayBorder(overExit1, overEntry1);
			
            if (saraEdge.isDoubleWay())	{
                // backward direction: SaraEdge target->source
                OverlayEdge overExit2 = sourceCell.addExitBorder(zeroEntry);
                OverlayEdge overEntry2 = targetCell.addEntryBorder(zeroExit);
                OverlayBorder overBorder2 = new OverlayBorder(overExit2, overEntry2);
            }

            sourceCell = sourceCell.getParent();
            targetCell = targetCell.getParent();

            if (sourceCell == targetCell) {
                // saraEdge is inside the cell at higher level
                return;
            } else {
                // continue: saraEdge represents border between cells at higher level
            }
        }
    }
}
```

## Isolated cells are separated
* Isolated cells have no entry and exit points.
* Routing is possible only inside the isolated cell.
```java
for (OverLayer layer : OverlayBuilder.getLayers()) {
    for (OverlayCell cell : layer.getCells) {
        if (cell.exitNodes.count == 0 && cell.entryNodes.count == 0) {
            layer.cells.remove(cell);
            layer.isolatedCells.add(cell);
        }
    }
}
```

## Remove unused layers
* Layers that contain only one cell are not used for routing and therefore are supressed.
```java
while (true) {
    OverLayer topLayer = OverlayBuiler.getTopLayer();
    if (topLayer.cellsCount > 1) {
        return;
    } else {
        OverlayBuilder.removeTopLayer();
    }
}
```

## Build cell edges
* Border edges between Cell1.ExitNode->Cell2.EntryNode has been already defined above.
* Now OverlayCell exit and entry nodes are used to add matrix of cellEdges inside each cell.
```java
for (OverlLayer layer : OverlayBuilder.getLayers()) {
    for (OverlayCell cell: layer.getCells()) {
        for (OverlayNode entry : cell.getEntryNodes()) {
            for (OverlayNode exit : cell.getExitNodes()) {
                OverlayEdge cellEdge = new OverlayEdge(entry, exit);
                // cell edge is created but its lengths are not known
                // there are subject of the customization
                cell.getOverlayGraph.addEdge(cellEdge);
            }
        }
    }
}
```
* Overlay graphs at all levels are built.

# Customization
* Overlay BorderEdges lengths are identical with underlying ZeroEdges resp. SaraEdges.
* These lengths are taken from the input SaraGraph.
* CellEdges (inside cell) lengths at level N must be calculated from sub-graphs at each cell.

## First layer customization
* Each cell at level 1 conatains ZeroSubGraph
    * represents part of the SaraGraph from level 0 "split" by cells
* This ZeroSubgraph is used to customize related CellEdges.

```java
OverLayer layer1 = OverlayBuilder.getLayer(1);

for (OverlayCell cell : layer1.getCells())
{
	for (OverlayNode overlayEntry : cell.getEntryNodes())
	{
		OverlayLift entryLift = overlayEntry.getLift();

		//routing is implemented via ZeroEdges in code
		ZeroNode zeroSubEntry = entryLift.getZeroNode();

		// implemented via overlayEntry.getOutgoingEdges() in code;
		for (OverlayNode overlayExit : cell.getExitNodes())
		{
			OverlayLift exitLift = overlayExit.getLift();
			ZeroNode zeroSubExit = exitLift.getZeroNode();

			OverlayEdge cellEdge = cell.overlayGraph.getEdge(overlayEntry, overlayExit);

			for (Metric metric : OverlayBuilder.getMetric())
			{
				// level 1 lengths are caluculated from ZeroSubGraph
				// ZeroGraph takes lengths from input SaraGraph
				double length = DijkstraRouter.route(metric, zeroSubEntry, zeroSubExit);
				cellEdge.setLength(metric, length);
			}
		}
	}
}
```

## Sub-cells are connected
* Borders between cells are disconnected by default after OverLayers are built.
* SubCells in each cell at levels 2-N are connected to form subGraphs for customization.
```java
for (int level = 2; level < OverlayBuilder.layerCount; level++) {
    Overlayer layer = OverlayBuilder.getLayer(level);
    for (OverlayCell cell : layer.getCells()) {
        for (OverlayCell subCell : cell.subCells) {
            subCell.setConnected();
        }
    }
}
```

## Higher Layers customization
* CellEdges for each cell at level 2-N are customized using OverlaySubGraph formed in previous step by connected subCells.
```java
for (int level = 2; level < OverlayBuilder.layerCount; level++) {
    Overlayer layer = OverlayBuilder.getLayer(level);

    for (OverlayCell cell : layer.getCells()) {
        for (OverlayNode entry : cell.getEntryNodes()) {
            OverlayLift entryLift = entry.getLift();
			
            // route start node is taken from level - 1
            OverlayNode subEntry = entryLift.getSubNode(entry);

            // in code implemented via overlayEntry.getOutgoingEdges();
            for (OverlayNode exit : cell.getExitNodes()) {
                OverlayLift exitLift = exit.getLift();

                // route end node is taken from level - 1
                OverlayNode subExit = exitLift.getSubNode(exit);

                OverlayEdge cellEdge = cell.overlayGraph.getEdge(entry, exit);

                for (Metric metric : OverlayBuilder.getMetric()) {
                    // level 2+ lengths are caluculated from OverlaySubGraph
                    // lengths calculated for CellEdges at level-1 are used in routing
                    double length = DijkstraRouter.route(metric, subEntry, subExit);
                    cellEdge.setLength(metric, length);
                }
            }
        }
    }
}
```
* All layers are now customized.

# Routing

## Connecting Overlayer graphs

* Only groups of subCells were connected for customization.
* These subGraphs resp. all cells at particular level are connected to form continuous graphs required by routing.
* Cells at level 1 are special because represent both
    * parts of the OverlayGraph at level 1
    * parts of the ZeroGraph at level 0.
* ZeroGraph is connected:
```java
OverLayer layer1 = OverlayBuilder.getLayer(1);
for (OverlayCell cell : layer1.getCells()) {
    for (ZeroBorder border : cell.getZeroBorders()) {
        border.setConnected();
    }
}
```
* All OverlayGraphs are connected:
```java
for (Overlayer layer : OverlayBuilder.getLayers()) {
    for (OverlayCell cell : layer.getCells()) {
        for (OverlayBorder border: cell.getOverlayBorders()) {
            border.setConnected();
        }	
    }
}
```
* Now OverlayGraph is ready for routing.

## Support for routing
* Function provided by OverlayBuilder for rouiting is:
    * `OverlayNode getMaxEntryNode(SaraNode node, ZeroEdge edge, SaraNode source, SaraNode target);`
* It returns the entry SaraNode of the highest layer that is available for routing.
* Routing uses outgoing CellEdge shortcuts in Dijkstra for the routing search.
* The similar applies for:
    * `OverlayNode getMaxExitNode(SaraNode node, ZeroEdge edge, SaraNode source, SaraNode target);`
    * in the case of the backward routing in bidirectional Dijkstra.

```java
OverlayNode getMaxEntryNode(SaraNode node, ZeroEdge edge, SaraNode source, SaraNode target) {
    ZeroBorder border = edge.getZeroBorder();

    if (border == null || !border.isConnected()) {
        return null;
    }

    OverlayLift lift = null;

    if (edge.getTarget() == node) {
        lift = border.getEntry1();
    } else {
        lift = border.getEntry2();
    }

    OverlayNode max = lift.getNode(level:=1);

    Cell sourceCell = source.getParent();
    Cell targetCell = target.getParent();

    int level = 0;

    while (true) {
        level++;

        if (node.isMyCell(sourceCell) || node.isMyCell(targetCell)  || sourceCell == targetCell) {
            return max;
        }
    
        max = node;
	if (level == OverlayBuilder.layerCount) {
            return max;
        }

        node = node.getUpperNode();
        if (node == null) {
            return max;
        }

        sourceCell = sourceCell.getParent();
        targetCell = targetCell.getParent();
    }
}
```

## (Dis)connecting top layer cells (=regions)
* Top layer represents the highest regions used for the routing.
* Top cells can be countries in Europe or regions in CR.

```java
void turnTopCells(boolean connection, long[] cellIds) {
    OverLayer topLayer = OverlayBuilder.getTopLayer();
    OverlayCell[] cells = topLayer.getCells(cellIds);

    for (OverlayCell cell : cells) {
        // connection for all borders in cell is set
        for (OverlayBorder border : cell.getOverlayBorders()) {
            OverlayLift lift = border.getLift();

            ZeroBorder zeroBorder = lift.getZeroBorder();
            // connection for L0 zeroBorder in lift is set
            zeroBorder.setConnection(connection);
			
            // connection for all 1-N overlayBorders in lift is set
            for (OverlayNode node : lift.getLiftNodes()) {
                OverlayBorder overlayBorder = node.getBorder();
                overlayBorder.setConnection(connection);
            }
        }
    }
}
```
* This method connects or disconnects all or selected cells (their borders) at the top level and related lower cells borders.
* This is in-memory representation when only selected regions are available for routing.
* The entire data model was developed this way to verify this feature for the future development.
