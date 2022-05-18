# Static Call Graph Example

We will be using the [clava.graphs.StaticCallGraph](https://specs-feup.github.io/clava/api/clava.graphs.StaticCallGraph.html), with the C code in [this file](https://github.com/specs-feup/clava/blob/c4098cb700aaed008969673bda0db2105a96cb17/ClavaWeaver/resources/clava/test/api/c/src/static_call_graph.c) as example.

`StaticCallGraph` contains a static `build()` method with two optional parameters, `$jp` and `visitCalls`. `$jp` is the point in code where the static call graph will be built from and its default value is the root of the AST. `visitCalls` is a boolean that indicates if the graph construction should proceed inside functions of the calls if finds, even if they are not part of the code represented by `$jp`.

## Full Application Graph

To generate the static call graph for the available code of the application, we can just write the following:

```
laraImport("clava.graphs.StaticCallGraph");

var fullGraph = StaticCallGraph.build().graph;
println(Graphs.toDot(fullGraph));
```

Which will generate this graph:



