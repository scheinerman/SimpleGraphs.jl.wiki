# `SimpleGraphs` 



The `SimpleGraphs` module defines two data types for working with graphs:

+ A robustly supported `SimpleGraph` type that represents *undirected graphs* without loops
  or multiple edges.
+ A modest `SimpleDigraph` type that represents *directed* graphs in which there
  may be at most one directed edge `(u,v)` from a vertex `u` to a
  vertex `v`. There may also be a directed edge in the opposite
  direction, `(v,u)`. Loops are permitted.

At the time of this writing, this Wiki will focus exclusively on undirected graphs.

## Associated Modules

Additional graph theory functionality are provided in the following modules (which require separate installation):
+ `DrawSimpleGraphs`: draw graphs on the screen using `Plots`.
+ `SimpleGraphAlgorithms`: additional graph algorithms that typically rely on [integer] linear programming.
+ `SimpleGraphRepresentations`: working with specialty classes of graphs such as permutation graphs, interval graphs, and so forth.


