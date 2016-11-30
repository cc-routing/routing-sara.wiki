# Query
* Query uses modified turn-aware Dijkstra algorithm, so called Multilevel Dijkstra (MLD).
* It is based on the multilevel structure, where each level consists of arbitrary number of cells.
* Cells introduce the shortcuts (i.e. the sequence of edges) which allows to go through the cell from an entry border node to an exit border node without processing inner cell nodes.
* MLD tries to reach the highest possible level as soon as possible to significantly reduce the search space (relaxing long shortcuts instead of basic edges) by ignoring uninteresting nodes for the given route (see Fig. 1).
![multileverl](https://github.com/blahami2/routing-sara/blob/images/wiki/images/data/mld.png)
* The found route has to be unpacked at the end since it consists of shortcuts

# Multilevel Dijkstra

```pascal
Input: basic graph G(V,E), overlay graphs LX(V,E), metric M, turn costs T, source node s, target node t

CBS = {} // set of closed pairs(node ∈ G, edge ∈ G)
COS = {} // set of closed pairs(node ∈ LX, edge ∈ G) 
BQ = {} // set of pairs(node ∈ G, edge ∈ G) to be relaxed
OQ = {} // set of pairs(node ∈ LX, edge ∈ G) to be relaxed
BD = {} // set of tentative distances for pairs(node ∈ G, edge ∈ G)
OD = {} // set of tentative distances for pairs(node ∈ LX, edge ∈ G)
P = {} // map of predecessor pairs(node ∈ G ∪ LX, edge ∈ G)
F = null // final pair(node ∈ G, edge ∈ G)

while BQ is not empty or OQ is not empty
    //routing on the basic graph
    if OQ is empty or (BQ is not empty and BQ.minVal < OQ.minVal)
        R = BQ.extractMin
        CBS.add(R)
        //end condition
        if t = R.node
            F = R
        end if
        for each outgoing edge E of R.node
            levelNode = getMaxLevelNode(E.targetNode, E, s, t)
            if levelNode is not null
                if COS does not contain {levelNode, E}
                    dist = BD(R)+ M(E) + T(R.node,R.edge,E)
                    if (dist) < OD({levelNode, E})
                        P({levelNode, E}) = R
                        OQ.decreaseKey({levelNode, E}, dist)
                        OD({levelNode, E}) = dist
                    end if
                end if
            else	
                if CBS does not contain {E.targetNode, E}
                    dist = BD(R)+ M(E) + T(R.node,R.edge,E)
                    if (dist) < BD({E.targetNode, E})
                        P({E.targetNode, E}) = R
                        BQ.decreaseKey({E.targetNode, E}, dist)
                        BD({E.targetNode, E}) = dist
                    end if
                end if				
            end if 
        end for
    //routing on the overlay graph
    else
        R = OQ.extractMin
        COS.add(R)
        For each outgoing edge E of R.node
            C = border edge outgoing from the shortcut E
            levelNode = getMaxLevelNode(C.targetNode, C, s, t)
            if levelNode is not null
                if COS does not contain {levelNode, C}
                    dist = OD(R) + M(E) + M(C)
                    if dist < OD({levelNode, C})
                        P({E.targetNode, E}) = R
                        P({levelNode, C}) = {E.targetNode, E}
                        OQ.decreaseKey({levelNode, C}, dist)
                        OD({levelNode, C}) = dist
                    end if
                end if
            else	
                if CBS does not contain {C.targetNode, C}
                    dist = OD(R) + M(E) + M(C)
                    if dist < BD({C.targetNode, C})
                        P({E.targetNode, E}) = R
                        P({C.targetNode, C}) = {E.targetNode, E}
                        BQ.decreaseKey({C.targetNode, C}, dist)
                        BD({C.targetNode, C}) = dist
                    end if
                end if				
            end if 
        end for
    end if
end while
return unpack(F, P)
```