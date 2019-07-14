# Directed Graphs

The `SimpleGraphs` module contains support for directed graphs. A `SimpleDigraph` contains directed edges. There can be at most one edge from a vertex `v` to a vertex `w`; it is possible for there to be a pair of antiparallel edges between two vertices. By default a `SimpleDigraph` may have loops, but at most one loop per vertex. 

This page gives an overview of the functions for dealing with directed graphs. One may also look in the `src` directory at files that begin `d_` for additional insights.

A directed graph can be converted to an ordinary simple graph like this: `G = simplify(D)`. The vertices of `G` are the same as those in `D`. There is an edges between two vertices of `G` if there is either directed edge is present between them in `D`. Loops are not carried over to `G.

## Vertices and edges

Create a new directed graph by `D = SimpleDigraph()` or `D = SimpleDigraph{T}()` where `T` is the vertex type (defaults to `Any`). Special cases of this include `IntDigraph()` (`Int` vertices) and `StringDigraph()` (`String` vertices). 

Vertices may be added with `add!(D,v)` and directed edges added with `add!(D,v,w)`. Conversely, vertices/edges may be deleted with `delete!`.

Lists of the vertices and edges are returned by `vlist(D)` and `elist(D)` respectively. `NV(D)` and `NE(G)` return the number of vertices and edges, respectively.

Loops are permitted by default and `add!(D,v,v)` will place a loop at vertex `v`. The following functions are provided for dealing with loops:
+ `is_looped(D)` returns `true` if `D` permits loops.
+ `allow_loops!(D)` enables `D` to have loops.
+ `forbid_loops!(D)` disables the ability of `D` to have loops (and removes any loops it may have).
+ `loops(D)` returns a list of loops (if any) as a list of the vertices where a loop is present.
+ `remove_loops!(D)` removes all loops from `D`.

## 

