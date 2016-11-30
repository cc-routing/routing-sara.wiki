# Introduction
* The purpose of preprocessing is to create a hierarchical structure of the map data
    * Routing can be performed in different levels of abstraction
        * We don't want to deal with village streets when routing from Madrid to Moscow 
        * We want to travel via higher level of abstraction
    * This allows computations to be less dependent on the actual distance (in theory)
    * Major routes can be precomputed
* Such preprocessing must follow certain criteria
    * Minimize the number of border edges
        * Precomputation searches for K_n routes for each cell in the given layer
            * We want to perform as few computations as possible
            * Every shortcuts increases both memory and time complexity
    * Maximize the model complexity
        * Query uses precomputed data
            * We want to have as much precomputed data as possible
    * We want to find optimum
        * Both criteria work against each other

# Graph reduction
* Reduces graph size
* Preserves graph structure
* Creates clusters of nodes with maximal node count and minimal outer-edge count

## Minimal cuts filtering algorithm
* Creates clusters based on multiple minimal cuts
    * Searches for multiple minimal cuts
    * Uses all the minimal cuts to cut the network into small clusters of nodes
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
* Algorithm for finding the minimal cut between points S and T
    * Smallest cut possible that disconnects S from T
    * Also max-flow algorithm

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

# Assembly
* Builds partitions
* Combines fragments
* Uses greedy algorithm

## Pseudo-code

```
P = {{x,y}; x,y  V, {x,y}E, s(x)+s(y) < U} // all pairs of adjacent vertices with combined size lower than U
Sort P according to (minimizing): score({x,y}) = r * (w(x,y)s(x)+w(x,y)s(y)), where r is with probability a picked randomly from [0,b] and with probability 1-a picked randomly from [b,1]
While P is not empty
    pair = P.pop
    Contract pair
    Update score value (with the new r for each iteration) for the adjacent edges (pairs) of the contracted pair (edge) and if the new size s is higher or equal to U, remove pair from P
End While
Return partition, i.e. in which cell each vertex belongs
```

## Pseudo-implementation

```java
PriorityQueue queue = initQueue(); // Q = {{x,y}; x,y  V, {x,y}E, s(x)+s(y) < U}
while( !queue.isEmpty() ){ // while Q is not empty
    NodePair pair = queue.extractMin(); // pair = Q.pop based on score function:  score({x,y}) = r * (w(x,y)s(x)+w(x,y)s(y)), where r is with probability a picked randomly from [0,b] and with probability 1-a picked randomly from [b,1]
    queue = clearPairs( queue, pair.source ); // clear pairs before contracting - pairs with the given source and target become invalid (nodes already used)
    queue = clearPairs( queue, pair.target );
    Node node = merge(source, target); // contract pair
    queue = addPairs( queue, node ); // Update score value (with the new r for each iteration) for the adjacent edges (pairs) of the contracted pair (edge) and if the new size s is higher or equal to U, remove pair from P, add new pairs with the contracted node 
} // End while
```

### `generate_r`

```java
double generateR(){ // r is with probability a picked randomly from [0,b] and with probability 1-a picked randomly from [b,1]
    double lowerBound;
    double upperBound;
    if ( rand.nextDouble() < lowIntervalProbability ) {
        lowerBound = 0;
        upperBound = lowerIntervalLimit;
    } else {
        lowerBound = lowerIntervalLimit;
        upperBound = 1;
    }
    double interval = upperBound - lowerBound;
    return rand.nextDouble() * interval + lowerBound;
}
```

### `score`

```java
private double score( NodePair nodePair, double ratio ) { // score({x,y}) = r * (w(x,y)s(x)+w(x,y)s(y)) (minimizing)
    int edgeWeight = nodePair.getEdgeSize(); // amount of original edges merged into the connecting edge
    int sourceWeight = nodePair.getSourceSize(); // amount of original nodes merged into the source
    int targetWeight = nodePair.getTargetSize(); // amount of original nodes merged into the target
    return -ratio * ( ( edgeWeight / sqrt( sourceWeight ) ) + ( edgeWeight / sqrt( targetWeight ) ) );
}
```

### `initQueue`

```java
PriorityQueue initQueue( Graph graph, long maxCellSize ) { // Q = {{x,y}; x,y  V, {x,y}E, s(x)+s(y) < U}
    double ratio = generateR();
    PriorityQueue queue = new PriorityQueue();
    for ( Node source : graph.getNodes() ) {
        for ( Edge edge : node.getEdges() ) {
            Node target = edge.getOtherNode( source );
            NodePair nodePair = new NodePair( source, target, edge ); // create all pairs
            if ( !queue.contains( nodePair ) && ( source.getSize() + target.getSize() < maxCellSize ) ) { // add if s(x) + s(y) < U (only once per each unique pair)
                queue.add( nodePair, score( nodePair, ratio ) );
            }
        }
    }
    return queue;
}
```

### `clearPairs`

```java
PriorityQueue clearPairs( PriorityQueue queue, NodePair origPair, Node origNode ) {
    for ( Edge edge : origNode.getEdges() ) { // for all possible pairs of the original node
        Node neighbor = edge.getOtherNode( origNode );
        NodePair nodePair = new NodePair( origNode, neighbor, edge ); 
        if ( queue.contains( nodePair ) ) { // remove if the pair exists (it does not have to (size higher than the limit))
            queue.remove( nodePair );
        }
    }
    return queue;
}
```

### `addPairs`

```java
PriorityQueue addPairs( PriorityQueue queue, Node node, long maxCellSize ) {
    double ratio = generateR();
    for (Edge edge : node.getEdges() ) { // for each possible pair with this node
        Node neighbor = edge.getOtherNode( node );
        NodePair nodePair = new NodePair( node, neighbor, edge );
        if ( nodePair.source.getSize() + nodePair.target.getSize() < currentMaxCellSize ) { // add if the size is lower than limit
            double newScore = score( nodePair, ratio );
            queue.add( nodePair, newScore );
        }
    }
    return queue;
}
```

### `merge`

```java
Node merge( Node source, Node target ){
    Set origNodes = source.getOrigNodes() + target.getOrigNodes();
    Node node = new Node( origNodes );
    mergeEdges(); // TODO
    getGraph().removeNode( source );
    getGraph().removeNode( target );
}
```

# Improvement tips

## Filtering

### Simple cases
* There are some trivial cut cases which could be handled before the actual filtering begins
* Such cases might improve the performance

## Assembly

### Local search
* In each step
    * Try to search locally for a better solution
    * Otherwise use the first solution greedy algorithm provides

### Multiple runs
* Assembly is a randomized algorithm
* Perform it multiple times, select the best result

### Genetic algorithm
* Use genetic algorithm in order to find a sub-optimal result