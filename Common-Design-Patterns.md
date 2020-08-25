This is a collection of design patterns I've found useful while working with the framework.

## Creating a Graph Asset with Default Nodes

Sometimes you may want to have a set of nodes already placed when you create a new graph asset (e.g. an entry point or exit point). 

You can use the included reflection tooling to instantiate a node on your graph, as long as it is being done within the editor.

```cs
public class MyGraph : Graph
{
#if UNITY_EDITOR
    void OnEnable()
    {
        if (GetNode<MyEntryPoint>() == null)
        {
            var node = NodeReflection.Instantiate<MyEntryPoint>();
            AddNode(node);
        }
    }
#endif
}
```

If you want to ensure `MyEntryPoint` cannot be added or deleted by developers via the Canvas, give it a tag not in the `[IncludeList]` for the Graph (e.g. `"Hidden"`) and set `[Node(deletable = false)]`.

## Adding IMGUI Content to a NodeView

If you want to add IMGUI content (such as a scene preview) to a node, you will need to add a container wrapper to listen to IMGUI draw events.

TODO: Summarize MeshPreviewNodeView.cs

TODO: Move to Creating a NodeView page?