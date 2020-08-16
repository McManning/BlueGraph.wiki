While typically you will want to use the canvas editor to modify a Graph, some use cases may require a Graph asset to be adjustable outside of the editor. Here are a basic list of tips, if your use case requires it. 

Also note that since the Graph is a ScriptableObject under the hood, you will need to follow all of Unity's rules for persisting ScriptableObject changes and any limitations that come from modifying SO's during runtime. 

## Adding Nodes Outside of the Canvas

Sometimes you'll want to add a node automatically on creation of a Graph asset (e.g. an entry point or exit point node).

First, the `[Input]` and `[Output]` attributes of your node cannot be used to automatically add ports, as our reflection tools are not available outside of the Unity editor. Instead, you will need to manually add ports as part of the constructor for you node.

For example, let's say we had a Graph that initializes with an `EntryPoint` node. We can ensure the node is created by adding a check to the `OnEnable` for that Graph asset:

```cs
[IncludeTags("Common")]
public class ExecGraph : Graph
{
    void OnEnable()
    {
        if (GetNode<EntryPoint>() == null)
        {
            AddNode(new EntryPoint());
        }
    }
}
```

Next, you will need to set the name and call `AddPort` to the constructor for that node. Note that when nodes are later deserialized with the graph the constructor is skipped, so adding ports will only be done when you instantiate it via `new EntryPoint()`.

```cs
/// <summary>
/// Node that represents an entry point into an ExecGraph.
/// </summary>
[Node(deletable = false)]
[Tags("Hidden")]
public class EntryPoint : ExecNode 
{ 
    public EntryPoint(): base()
    {
        // Since this node is created via `new` within an ExecGraph,
        // we need to manually insert the expected ports/metadata 
        // that would be typically added via editor reflection.
        name = "Entry Point";

        AddPort(new Port
        {
            name = "Foo Bar",
            direction = PortDirection.Output,
            type = typeof(float),
        });
    }
    
    ...
}
```

We've also ensured the node cannot be deleted and is hidden by not including its tags in the Graph's `[IncludedTags]` to ensure the designer cannot remove or duplicate the entry point.

## Using NodeReflection

If you want to use the `[Input]` and `[Output]` attributes and you can guarantee that your node instantiation happens only in the editor, then you could use our reflection tools to instantiate the node for you:

```cs
[IncludeTags("Common")]
public class ExecGraph : Graph
{
#ifdef UNITY_EDITOR
    void OnEnable()
    {
        if (GetNode<EntryPoint>() == null)
        {
            var node = NodeReflection.GetNodeType(typeof(EntryPoint)).CreateInstance();
            AddNode(node);
        }
    }
#endif
}
```

Your `EntryPoint` can then just utilize the attributes for instantiation:

```cs
/// <summary>
/// Node that represents an entry point into an ExecGraph.
/// </summary>
[Node(deletable = false)]
[Tags("Hidden")]
public class EntryPoint : ExecNode 
{ 
    [Output("Foo Bar")] public float foobar;

    ...
}
```

## Modifying Edges Outside of the Canvas

Most edge operations on the canvas delegate to the Graph's `Graph.AddEdge()` and `Graph.RemoveEdge()` methods. Just make sure the canvas is not open while performing these operations, as the canvas does not automatically update if you make changes directly to the underlying graph asset.

