# Graphs

The LARA framework provides a base API for graphs based on [Cytoscape.js](https://js.cytoscape.org/), available in the package `lara.graphs`. 

## Outputting DOT from graph

The utility class [lara.graphs.Graphs](https://specs-feup.github.io/clava/api/lara.graphs.Graphs.html) contains the method `.toDot(graph, formatter)` that can be used to output the graph in the [Graphviz DOT format](https://graphviz.org/doc/info/lang.html).

The formatter is optional, and is an instance of [lara.graphs.DotFormatter](https://specs-feup.github.io/clava/api/lara.graphs.DotFormatter.html).

Using a Clava static call graph as an example, the formatter below makes a node with a dashed line if the corresponding function does not have an implementation, and fills the node if it has an implementation but was not visited:

<pre><code>const dotFormatter = new DotFormatter();
dotFormatter.addNodeAttribute("style=dashed", node => Graphs.isLeafNode(node) && !node.data().hasImplementation());
dotFormatter.addNodeAttribute("style=filled", node => Graphs.isLeafNode(node) && node.data().hasCalls());</code></pre>

To generate the graph in DOT format from the static call graph:

```
var staticCallGraph = StaticCallGraph.build();
println(Graphs.toDot(staticCallGraph.graph, dotFormatter));
```

Example where `foo2()` has a definition, but it was not visited (due to the static call graph build options):

![image](https://user-images.githubusercontent.com/5724365/178718465-316beae5-a6e5-4991-a24a-44d96ae11f40.png)
 
Example where `foo3()` does not have an implementation, only a declaration:

![image](https://user-images.githubusercontent.com/5724365/178718574-8a1fcdf7-81f0-4124-84d3-ce204afc0c35.png)


# Static Call Graph 

We will be using the [clava.graphs.StaticCallGraph](https://specs-feup.github.io/clava/api/clava.graphs.StaticCallGraph.html), with the C code in [this file](https://github.com/specs-feup/clava/blob/c4098cb700aaed008969673bda0db2105a96cb17/ClavaWeaver/resources/clava/test/api/c/src/static_call_graph.c) as example.

`StaticCallGraph` contains a static `build()` method with two optional parameters, `$jp` and `visitCalls`. `$jp` is the point in code where the static call graph will be built from and its default value is the root of the AST. `visitCalls` is a boolean that indicates if the graph construction should proceed inside functions of the calls if finds, even if they are not part of the code represented by `$jp`.

## Example 1 - Full Application Graph

To generate the static call graph for the available code of the application, we can write the following Clava snippet:

```JavaScript
laraImport("clava.graphs.StaticCallGraph");

var fullGraph = StaticCallGraph.build();
println(fullGraph.toDot());
```

Which will generate this graph:

[[/images/static_call_graph_1.png|Static Call Graph for the full program]]

Each node represents a function of the source code, and an edge represents a call from the source function to the target function, and the label of the edge the number of times the function was called inside the function (statically).


## Example 2 - Single Function Graph

Now consider we only want the static call graph of the code relative to a single function (e.g. `foo1`), we can write the following:

<pre><code>var functionGraph = StaticCallGraph.build(<b>Query.search("function", "foo1").first()</b>).graph;
println(Graphs.toDot(functionGraph));</code></pre>

Which will generate this graph:

[[/images/static_call_graph_2.png|Static Call Graph for the function foo1]]

In this graph we only have code related to the provided function.

## Example 3 - Full Single Function Graph

To go beyond the code of the function, we can enable the option `visitCalls`:

<pre><code>var functionGraphFull = StaticCallGraph.build(Query.search("function", "foo1").first()<b>, true</b>).graph;
println(Graphs.toDot(functionGraphFull));</code></pre>

This way, we are able to see the full call graph, starting from the given function:

[[/images/static_call_graph_3.png|Static Call Graph for the function foo1 and other functions it calls]]

We can also provide a call as the starting point of the graph, the following code produces the same graph above:

<pre><code>var functionGraphFull = StaticCallGraph.build(<b>Query.search("function", "main").search("call", "foo1")</b>.first(), true).graph;
println(Graphs.toDot(functionGraphFull));</code></pre>


## Static Call Graph API

The method `StaticCallGraph.build()` returns a `StaticCallGraph` instance, which contains:

* `.graph`, which returns a [Cytoscape](https://js.cytoscape.org/) version of the call graph;
* `.functions`, an object which maps functions (using `$function.astId` as key) to graph nodes;
* `.getNode($function)`, which returns the corresponding node of the given function (if a node was created for that function);

Each node contains a data object, that you can obtain by calling the function `.data()`, which contains:

* `.function`, the $function AST node that corresponds to this graph node;

Each edge contains a data object, that you can obtain by calling the function `.data()`, which contains:

* `.calls`, an array of $call AST nodes that corresponds to each call that contributed to this edge;

 
