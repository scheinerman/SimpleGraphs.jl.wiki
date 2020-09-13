# Rotation Systems

A _rotation system_ is a combinatorial representation of an embedding of a graph on a surface.
Specifically, we associate with each vertex of a simple graph a circular ordering of its neighbors.

This is implemented in the `SimpleGraphs` module as a dictionary mapping vertices to a `RingList` of its 
neighbors. The rotation system of a graph is held in the graph's cache: `G.cache[:RotationSystem]`.

## Attaching 

The function `set_rot` is used to attach a rotation system to a graph. If `G` is a `SimpleGraph{T}` then 
the rotation system is a `Dict{T,RingList{T}}`. Use `set_rot(G)` to attach a default rotation system or
`set_rot(G,d)` to attach a rotation system `d` to the graph. 

The function `check_rot(G,d)` may be used to check if `d` is a valid rotation system for the graph `G`.

A random rotation system can be attached to a graph using `rand_rot(G)`. 

## Accessing 

The function `get_rot(G)` returns (a copy of) the rotation system associated with the graph. Use `get_rot(G,v)` to get
the `RingList` of neighbors of `G`. 

## Faces

Once a rotation system is attached to a graph, one can get the set of faces of graph using the `faces` function. Each 
face is represented as a `RingList` of (directed) edges that bound the face. 

The function `euler_char` returns the Euler characteristic of the embedding. 