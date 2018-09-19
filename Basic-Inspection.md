# Basic Inspection Functions

+ `NV(G)`: the number of vertices.
+ `NE(G)`: the number of edges.
+ `vlist(G)`: list containing the vertices.
+ `elist(G)`: list containing the edges.

<hr>

+ `has(G,v)`: is `v` a vertex of `G`?
+ `has(G,v,w)`: is `(v,w)` an edge of `G`? 
+ `adjacency(G)`: the adjacency matrix of `G`.

<hr>

+ `neighbors(G,v)`: list of `v`'s neighbors. Also `G[v]`.
+ `deg(G,v)`: degree of vertex `v`.
+ `deg(G)`: sorted list of vertex degrees.

See also `deg_hist`.