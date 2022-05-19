# API Examples

## Static Call Graph 

We will be using the [clava.graphs.StaticCallGraph](https://specs-feup.github.io/clava/api/clava.graphs.StaticCallGraph.html), with the C code in [this file](https://github.com/specs-feup/clava/blob/c4098cb700aaed008969673bda0db2105a96cb17/ClavaWeaver/resources/clava/test/api/c/src/static_call_graph.c) as example.

`StaticCallGraph` contains a static `build()` method with two optional parameters, `$jp` and `visitCalls`. `$jp` is the point in code where the static call graph will be built from and its default value is the root of the AST. `visitCalls` is a boolean that indicates if the graph construction should proceed inside functions of the calls if finds, even if they are not part of the code represented by `$jp`.

### Example 1 - Full Application Graph

To generate the static call graph for the available code of the application, we can just write the following:

```
laraImport("clava.graphs.StaticCallGraph");

var fullGraph = StaticCallGraph.build().graph;
println(Graphs.toDot(fullGraph));
```

Which will generate this graph:

[[/images/static_call_graph_1.png|Static Call Graph for the full program]]

Each node represents a function of the source code, and an edge represents a call from the source function to the target function, and the label of the edge the number of times the function was called inside the function (statically).


### Example 2 - Single Function Graph

Now consider we only want the static call graph of the code relative to a single function (e.g. `foo1`), we can write the following:

<pre><code>var functionGraph = StaticCallGraph.build(<b>Query.search("function", "foo1").first()</b>).graph;
println(Graphs.toDot(functionGraph));</code></pre>

Which will generate this graph:

[[/images/static_call_graph_2.png|Static Call Graph for the function foo1]]

In this graph we only have code related to the provided function.

### Example 3 - Full Single Function Graph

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

 
