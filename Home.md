# `SimpleGraphs` 



The `SimpleGraphs` module defines two data types for working with graphs:

+ A robustly supported he `SimpleGraph` type represents *undirected graphs* without loops
  or multiple edges.
+ A modest `SimpleDigraph` type represents *directed* graphs in which there
  may be at most one directed edge `(u,v)` from a vertex `u` to a
  vertex `v`. There may also be a directed edge in the opposite
  direction, `(v,u)`.