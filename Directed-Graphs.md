# Directed Graphs

The `SimpleGraphs` module contains support for directed graphs. A `SimpleDigraph` contains directed edges. There can be at most one edge from a vertex `v` to a vertex `w`; it is possible for there to be a pair of antiparallel edges between two vertices. By default a `SimpleDigraph` may have loops, but at most one loop per vertex. 

This page gives an overview of the functions for dealing with directed graphs. One may also look in the `src` directory at files that begin `d_` for additional insights.

## Basics

Create a new directed graph by `D = SimpleDigraph()` or `D = SimpleDigraph{T}()` where `T` is the vertex type (defaults to `Any`). Special cases of this include `IntDigraph()` (`Int` vertices) and `StringDigraph()` (`String` vertices). 

Vertices may be added with `add!(D,v)` and directed edges added with `add!(D,v,w)`. Conversely, vertices/edges may be deleted with `delete!`.

Loops are permitted by default and `add!(D,v,v)` will place a loop at vertex `v`. The following functions are provided for dealing with loops:
+ `is_looped(D)` returns `true` if `D` permits loops.
+ `allow_loops!(D)` enables `D` to have loops.
+ `forbid_loops!(D)` disables the ability of `D` to have loops (and removes any loops it may have).
+ `loops(D)` returns a list of loops (if any) as a list of the vertices where a loop is present.

