# Constructors

The `SimpleGraph` module provides functions to create a wide variety of graphs.

## Complete Graphs

+ `Complete(n)`: complete graph with vertex set `{1,2,...,n}`.
+ `Complete(n,m)`: complete bipartite graph
+ `Complete([n1,n2,n3,...,nk])`: complete multipartite graph

## Common Graphs

+ `Path(n)`: path graph with vertices `{1,2,...,n}`. Also `Path(list)`.
+ `Cycle(n)`: cycle graph with vertices `{1,2,...,n}`.
+ `Wheel(n)`: wheel graph with `n` vertices.
+ `Grid(n,m)`: `n`-by-`m` grid graph