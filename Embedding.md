# Embedding

An embedding of a graph is an assignment of points in the plane to the vertices of the graph. To visualize a graph in its current embedding, see the `DrawSimpleGraphs` module or one of the **Exporting** functions.

A graph's embedding is part of the graph's data structure. See the **Cache** page of this Wiki.

## Creating an Embedding

+ `embed(G)` gives `G` the circular embedding.
+ `embed(G,method)` gives `G` an embedding using one of the following methods:
  + `:circular`: vertices arranged in a circle.