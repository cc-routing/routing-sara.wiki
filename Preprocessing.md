# Graph reduction
* Reduces graph size
* Preserves graph structure

## Minimal cuts filtering algorithm

```java
while (Q.notEmpty()) {
    node = Q.pop();
    tree = bfs(node, TREE_SIZE);
    core = subtree(tree, node, CORE_SIZE);
    ring = complement(graph, tree);
    s    = contract(core);
    t    = contract(ring);
    cut  = minimalCut(complement(tree, core), s, t);
    cutEdges.add(cut);
    Q.remove(core);
}
```

### S-T minimal-cut
#### Ford-Fulkerson algorithm
**CAUTION! Add/substract 1 to predecessors, see condition in the increaseFlow method: predecessor[] > 0**
```java
while ( findImprovementPath( predecessors, pathFlows, limits, flows, source, target ) ) {
    maxFlow += pathFlows[target];
    increaseFlow( predecessors, pathFlows, limits, flows, source, target );
}
```
```java
boolean findImprovementPath( int[] predecessors, int[] pathFlows, int[][] limits, int[][] flows, int source, int target ) {
    int node = source;
    pathFlows[source] = INFINITY;
    predecessors[source] = source;
    queue.add( node );
    // while queue is not empty and the target has not been reached
    while ( !queue.isEmpty() && node != target ) {
        // dequeue node from queue and close it
        node = queue.poll();
        states[node] = CLOSED;
        for ( int i = 0; i < nodeCount; i++ ) {
            // for all outgoing fresh nodes, which have yet to fill the flow limit
            if ( limits[node][i] != 0 && states[i] == FRESH && flows[node][i] < limits[node][i] ) {
                // open them, set predecessor to this
                states[i] = OPEN;
                predecessors[i] = node;
                // set delta to minimum of this delta and the remaining flow capacity to this node
                pathFlows[i] = min( pathFlows[node], limits[node][i] - flows[node][i] );
                queue.add( i );
            }
            // for all incoming fresh nodes, which have already been somehow filled
            if ( limits[i][node] != 0 && states[i] == FRESH && 0 < flows[i][node] ) {
                // open them, set predecessor to negative of this (opposite direction)
                states[i] = OPEN;
                predecessors[i] = -node;
                // set delta to minimum of this delta and flow from it to this node
                pathFlows[i] = min(pathFlows[node], flows[i][node]);
                queue.add( i );
            }
        }
    }
    // return true if the target has been reached
    return node == target;
}
```
```java
private void increaseFlow( int[] predecessors, int[] pathFlows, int[][] limits, int[][] flows, int source, int target ) {
    // increase flow along the improvement path
    // travel from target
    int predecessor = target;
    int node = target;
    int pathFlow = pathFlows[target];
    // while source is not reached
    while ( node != source ) {
        // set node to previous predecessor
        node = predecessor;
        // set predecessor to node's predecessor (without the sign)
        predecessor = Math.abs( predecessors[node] );
        // check the sign, if flow went forward
        if ( predecessors[node] > 0 ) {
            // add target's delta to flow in the forward direction
            flows[predecessor][node] += pathFlow;
        } else {
            // if backward, substract target's delta from flow in backward direction
            flows[node][predecessor] -= pathFlow;
        }
    }
}
```

# Partitioning
* Builds partitions
* Combines fragments

# Common graph building
* Precomputes partitions in general