# Cache

Attached to every `SimpleGraph` is a data structure, called the *cache*, holding additional information about the graph. Typically, the cache holds the results of expensive operations, but also other items such as the name of the graph and its embedding. 

Any modification to a graph will completely erase the contents of its cache (because the results of any calculation are no longer valid for this graph). The function `cache_clear(G)` will also clear the cache. 

Generally, the user will have no reason to access the cache directly, but it's simply a field in the `SimpleGraph` type. For example:
```julia
julia> G = Dodecahedron()
Dodecahedron (n=20, m=30)

julia> diam(G)
5

julia> G.cache
Dict{Symbol,Any} with 6 entries:
  :RotationSystem => Dict{Int64,RingLists.RingList{Int64}}(1=>[ 2 → 11 → 20 → 2 ],2=>[ 1 → 3 → 9 → 1 ],16=>…
  :components     => Set(Set{Int64}[Set([18, 2, 16, 11, 7, 9, 10, 19, 17, 8, 6, 4, 3, 5, 20, 14, 13, 15, 12…
  :name           => "Dodecahedron"
  :dist           => Dict((6, 9)=>3,(18, 3)=>3,(15, 17)=>2,(13, 9)=>3,(8, 9)=>1,(9, 1)=>2,(17, 14)=>2,(16, …
  :GraphEmbedding => Embedding of Dodecahedron (n=20, m=30)
  :num_components => 1
```

#### Notes

+ Computing a graph's diameter involves computing pairwise distances and connected components, hence these are saved in the cache. No `:diam` field is saved because the diameter is easily computed from the `:dist` dictionary.
+ The `:components` entry in the cache is a `Partition` 
(from our [`SimplePartitions`](https://github.com/scheinerman/SimplePartitions.jl) module). 
It is nicely displayed because we previously invoked `using ShowSet`. 
See: [ShowSet](https://github.com/scheinerman/ShowSet.jl). 