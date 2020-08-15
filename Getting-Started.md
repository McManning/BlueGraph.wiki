# Basic Terminology

TODO

# Creating a Graph Asset

All graph assets are ScriptableObjects inherited from `BlueGraph.Graph` and have a way to be instantiated from within Unity - e.g. through `[CreateAssetMenu]`.

```cs
using BlueGraph;

[CreateAssetMenu(
    menuName = "Example Graph", 
    fileName = "New Example Graph"
)]
public class ExampleGraph : Graph
{

}
```

At a bare minimum you do not need to add anything to the body of the graph class. But based on your use case, you'll want to add methods for executing or retrieving output values from nodes. 

For example, let's say you have a graph that procedurally generates a Texture2D through a series of nodes. At the end of your graph (that all other nodes eventually feed into as inputs) you have an `OutputTextureNode`. You might then want to add a method like the following:

```cs
[CreateAssetMenu(
    menuName = "Procedural Texture", 
    fileName = "New Procedural Texture"
)]
public class ProceduralTextureGraph : Graph
{
    public Texture2D Generate()
    {
        var outputNode = GetNode<OutputTextureNode>();
        var result = outputNode.GetOutputValue<Texture2D>("Result");
        return result;
    }
}
```

As part of your MonoBehaviour or other system, you can then reference a copy of the graph as a typical ScriptableObject and execute your custom method:

```cs
public class ApplyProceduralTexture : MonoBehaviour
{
    public ProceduralTextureGraph proceduralTextureGraph;

    void Start()
    {
        Texture2D texture = proceduralTextureGraph.Generate();
        GetComponent<Renderer>().material.mainTexture = texture; 
    }
}
```


# Creating a Basic Node

All nodes inherit from `BlueGraph.Node` and have a `[Node]` attribute on the class:

```cs
using BlueGraph;

[Node(path = "Common/Math")]
public class MultiplyFloats : Node
{
    [Input] public float a;
    [Input] public float b;
    [Output] public float result;

    public override object OnRequestValue(Port port)
    {
        float a = GetInputValue("A", this.a);
        float b = GetInputValue("B", this.b);
        return a * b;
    }
}
```

The `[Node]` attribute helps the editor find and configure available nodes for a Graph. You can control how the node is organized in the search window by specifying a slash-delimited `path` argument. 

By specifying an `[Input]` or `[Output]` attribute you expose these fields as ports that can accept connections from other nodes with compatible ports. 

By default `[Input]` fields that are public have their values directly editable while working in the canvas. These values can be used as fallbacks for when no connections are made to the associated input port.

Other nodes that are connected to an output port will execute that node's `OnRequestValue`, typically through `GetInputValue`. This method contains the bulk of your implementation logic for your node.

Use `GetInputValue()` to retrieve the value of one of your input ports from its connection(s). If there are no connections to that input it will fallback to the value in the second argument - which is typically the associated field that we expose in the editor.

# Interacting with the Canvas

TODO