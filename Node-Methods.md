
## OnRequestValue

Nodes that are connected to an output port will execute that node's `OnRequestValue`. This method contains the bulk of your implementation logic for your node.

Use `GetInputValue()` to retrieve the value of one of your input ports from its connection(s). If there are no connections to that input it will fallback to the value in the second argument - which is typically the associated field that we expose in the editor.

```cs
float a = GetInputValue("a", this.a);
```

If you have multiple output ports, you will want to conditionally run logic per port:

```cs
public override object OnRequestValue(Port port)
{
    switch (port.Name) {
        case "b":
            // Logic for output port a
        case "a":
            // Logic for output port b
    }
}
```
