# Rotation Systems

A _rotation system_ is a combinatorial representation of an embedding of a graph on a surface.
Specifically, we associate with each vertex of a simple graph a circular ordering of its neighbors.

This is implemented in the `SimpleGraphs` module as a dictionary mapping vertices to a `RingList` of its 
neighbors. The rotation system of a graph is held in the graph's cache: `G.cache[:RotationSystem]`.

## Attaching a rotation system to a graph

The function `set_rot` is used to attach a rotation system to a graph. If `G` is a `SimpleGraph{T}` then 
the rotation system is a `Dict{T,RingList{T}}`. Use `set_rot(G)` to attach a default 