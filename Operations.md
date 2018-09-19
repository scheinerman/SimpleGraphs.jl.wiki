# Graph Operations

## Modification

In addition to `add!`, `add_edges!`, and `delete!`:
+ `contract!(G,v,w)`: contract the edge `(v,w)` (merging `w` into `v`). 
+ `complement!(G)`: overwrite `G` with its complement.

