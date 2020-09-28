# Graph Coloring

+ `two_color(G)`: return a two-coloring of the graph (if bipartite).
+ `bipartition(G)`: return a partition of the vertex set into two independent sets (if bipartite). See the [`SimplePartitions`](https://github.com/scheinerman/SimplePartitions.jl) module.
+ `greedy_color(G,vertex_list)`: greedily color the vertices in the order specified by `vertex_list`.
+ `random_greedy_color(G,reps)`: repeatedly color the vertices of the graph with random orderings of the vertices.

See [`SimpleGraphAlgorithms`](https://github.com/scheinerman/SimpleGraphAlgorithms.jl) for more coloring functions.

