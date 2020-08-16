This is a collection of design patterns I've found useful while working with the framework.

## Creating a Graph Asset with Default Nodes

Sometimes you may want to have a set of nodes already placed when you create a new graph asset (e.g. an entry point or exit point). 

Check out [Adding Nodes Outside of the Canvas](https://github.com/McManning/BlueGraph/wiki/Modifying-a-Graph-at-Runtime#adding-nodes-outside-of-the-canvas) for an example on how to do this. 

## Adding IMGUI Content to a NodeView

If you want to add IMGUI content (such as a scene preview) to a node, you will need to add a container wrapper to listen to IMGUI draw events.

TODO: Summarize MeshPreviewNodeView.cs

TODO: Move to Creating a NodeView page?