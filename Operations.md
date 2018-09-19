# Graph Operations

## Modifying Functions

In addition to `add!`, `add_edges!`, and `delete!` the following functions modify the graph on which they operate.
+ `contract!(G,v,w)`: contract the edge `(v,w)` (merging `w` into `v`). 
+ `complement!(G)`: overwrite `G` with its complement.

The remainder of the functions on this page do not modify their arguments. 

## Unary Operations

+ `G'` or `complement(G)`: return the complement of `G`.
+ `induce(G,A)`: return the induced subgraph of `G` on vertices in the set `A`.
+ `trim(A,d=0)`: iteratively remove vertices of degree at most `d`.