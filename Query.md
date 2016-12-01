# Query
* Query uses modified turn-aware Dijkstra algorithm, so called Multilevel Dijkstra (MLD).
* It is based on the multilevel structure, where each level consists of arbitrary number of cells.
* Cells introduce the shortcuts (i.e. the sequence of edges) which allows to go through the cell from an entry border node to an exit border node without processing inner cell nodes.
* MLD tries to reach the highest possible level as soon as possible to significantly reduce the search space (relaxing long shortcuts instead of basic edges) by ignoring uninteresting nodes for the given route (see Fig. 1).
![multileverl](https://github.com/blahami2/routing-sara/blob/images/wiki/images/data/mld.png)
_Figure 1: MLD search graph. Cells are darker for higher levels while white cells represent the fragment of basic graph._
* The found route has to be unpacked at the end since it consists of shortcuts

# Multilevel Dijkstra

```pascal
Input: basic graph G(V,E), overlay graphs L_X(V,E), metric M, turn costs T, source node s, target node t

CBS = {} // set of closed pairs(node ∈ G, edge ∈ G)
COS = {} // set of closed pairs(node ∈ L_X, edge ∈ G) 
BQ = {} // set of pairs(node ∈ G, edge ∈ G) to be relaxed
OQ = {} // set of pairs(node ∈ L_X, edge ∈ G) to be relaxed
BD = {} // set of tentative distances for pairs(node ∈ G, edge ∈ G)
OD = {} // set of tentative distances for pairs(node ∈ L_X, edge ∈ G)
P = {} // map of predecessor pairs(node ∈ G ∪ L_X, edge ∈ G)
F = null // final pair(node ∈ G, edge ∈ G)

While BQ is not empty or OQ is not empty
    //routing on the basic graph
    If OQ is empty or (BQ is not empty and BQ.minVal < OQ.minVal)
        R = BQ.extractMin
        CBS.add(R)
        //end condition
        If t = R.node
            F = R
        End If
        For each outgoing edge E of R.node
            levelNode = getMaxLevelNode(E.targetNode, E, s, t)
            If levelNode is not null
                If COS does not contain {levelNode, E}
                    dist = BD(R)+ M(E) + T(R.node,R.edge,E)
                    If (dist) < OD({levelNode, E})
                        P({levelNode, E}) = R
                        OQ.decreaseKey({levelNode, E}, dist)
                        OD({levelNode, E}) = dist
                    End If
                End If
            Else	
                If CBS does not contain {E.targetNode, E}
                    dist = BD(R)+ M(E) + T(R.node,R.edge,E)
                    If (dist) < BD({E.targetNode, E})
                        P({E.targetNode, E}) = R
                        BQ.decreaseKey({E.targetNode, E}, dist)
                        BD({E.targetNode, E}) = dist
                    End If
                End If				
            End If 
        End For
    //routing on the overlay graph
    Else
        R = OQ.extractMin
        COS.add(R)
        For each outgoing edge E of R.node
            C = border edge outgoing from the shortcut E
            levelNode = getMaxLevelNode(C.targetNode, C, s, t)
            If levelNode is not null
                If COS does not contain {levelNode, C}
                    dist = OD(R) + M(E) + M(C)
                    If dist < OD({levelNode, C})
                        P({E.targetNode, E}) = R
                        P({levelNode, C}) = {E.targetNode, E}
                        OQ.decreaseKey({levelNode, C}, dist)
                        OD({levelNode, C}) = dist
                    End If
                End If
            Else	
                If CBS does not contain {C.targetNode, C}
                    dist = OD(R) + M(E) + M(C)
                    If dist < BD({C.targetNode, C})
                        P({E.targetNode, E}) = R
                        P({C.targetNode, C}) = {E.targetNode, E}
                        BQ.decreaseKey({C.targetNode, C}, dist)
                        BD({C.targetNode, C}) = dist
                    End If
                End If				
            End If 
        End For
    End If
End While
return unpack(F, P)
```

# Unpacker
* The functionality of unpacker depends on the available information about shortcuts:
    * The worst case (Recursive unpacker): no additional information about a shortcut,
    * The best case (Unpacker from memory): a complete information, i.e. each shortcut carries a sequence of basic edges.
* One can balance these two cases according to desired behavior, i.e. trade-off between time performance and memory requirements.

## Recursive unpacker
```pascal
Input: basic graph G(V,E), overlay graphs L_X(V,E), map of predecessors P, final state F{node,edge}, metric M

C = F
While C is not null
    If C.edge ∈ G
        Route.addAsFirst(C.edge)
    Else
        S = C
        C = P(C)
        unpackHighLevels(C.level, C.edge, S.edge)
    End If
    C = P(C);
End While
return Route

//
Sub unpackHighLevels(level, fromE, toE)
    If level = 1
        unpackLowestLevel(fromE, toE)
    Else
        res = Dijkstra(L_(level - 1), fromE, toE)
        For each unique subsequent edge pair{E2, E1} of res in reverse direction
            unpackHighLevels(level – 1, E1, E2)
        End For
    End If
End Sub

//
Sub unpackLowestLevel(fromE, toE)
    res = Dijkstra(L_1, fromE, toE)
    For each edge E of res in reverse direction
        Route.addAsFirst(E)
    End For
End Sub
```

## Unpacker from memory
```pascal
Input: basic graph G(V,E), overlay graphs L_X(V,E), map of predecessors P, final state F

C = F
While C is not null
    If C.edge ∈ G
        Route.addAsFirst(C.edge)
    Else
        unpackOverlayEdge(C.edge)
    End If
    C = P(C);
End While
return Route

//
Sub unpackOverlayEdge(O)
    If O.level = 1
        For each edge E from O.basicSequence in reverse direction
            Route.addAsFirst(E)
        End For
    Else If O.level > 1
        For each edge E from O.overlaySequence in reverse direction
            unpackOverlayEdge(E)
        End For	 
    End If
End Sub
```
