## [IncludeTags] Attribute

If included on a Graph, only nodes with `[Tags]` that intersect the list of tags declared in `[IncludeTags]` will be allowed on the graph. 

```cs
[IncludeTags("Heightmap", "Terrain", "Logic")]
class TerrainGraph : Graph
{
    ...
}
```
