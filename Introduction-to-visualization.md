<!-- !test program bash -eo pipefail -->

<!-- Tutorial / Explanation -->

`vg` allows you to visualize graphs by generating a graphviz-formatted output stream. Here, I'll show you some techniques that are available for the visualization of various elements in the `vg` universe.

## Visualization example

Basic visualization in `vg` can be accomplished by processing the graphviz output from `nvg view`. For example, starting in the `test/` directory, we can use the following to visualize the graph:

<!-- !test check Run a small visualization -->
```shell
nvg construct -v tiny/tiny.vcf.gz -r tiny/tiny.fa \
    | nvg view -d - \
    | dot -Tsvg -o x.svg
```

![pangenome graph with a few sites of variation](https://cloud.githubusercontent.com/assets/145425/10789042/0534eac2-7d73-11e5-92bd-310d4f1d9f24.png)

You will need to install graphviz tools (such as via `sudo apt-get install graphviz` on linux).

## Understand bidirectional sequence graph representation

Variation graphs in `vg` are "train track graphs"--- 

<img src="https://cloud.githubusercontent.com/assets/145425/10789288/5eb6071a-7d74-11e5-8783-0015f69a4391.png" width=50%>

They implicitly include their reverse complement, and also edges can "reverse" and go from the forward to reverse strand, akin to the way that two rails on a [train track](https://cloud.githubusercontent.com/assets/145425/10789301/7bcf2ed0-7d74-11e5-9e40-54bbf1f669f8.png) work.

This lets us represent inversions without duplicating the inverted sequence, which achieves one of the goals of using variation graphs: that annotations and information about variation can be represented with minimal duplication. Similarly, it means we can avoid the multiple mapping problem that might result if there were two disparate positions in the graph that encode a particular sequence. Finally, this is a standard way of modeling graphs and exactly matches the model encoded in [GFA](https://github.com/pmelsted/GFA-spec), so this ensures we can use graphs from any source that produces GFA.

If we refer to the two sides of our nodes as "start" and "end", if we go from the start to the end in the forward direction and from the end to the start in the reverse, and if we allow edges to connect either of the two ways then we get four types of edges.

We record the edge type in protobuf/json by indicating which ends are in the non-standard orientation using the `from_start` and `to_end` flags.

The default goes "from the end to the start", or `"from_start": false, "to_end": false` in our serialization format:

<img src="https://cloud.githubusercontent.com/assets/145425/10790623/45d073e0-7d7c-11e5-8782-adfdf4e29738.png" width=25%>

Where if we want to express an transition from the forward strand of one node to the reverse of the next, we'd say `"from_start": false, "to_end": true`:

<img src="https://cloud.githubusercontent.com/assets/145425/10790624/45d0be4a-7d7c-11e5-81cc-44e875b809c2.png" width=25%>

And a transition from the reverse strand of one node to the forward of the next, would be `"from_start": true, "to_end": false`:

<img src="https://cloud.githubusercontent.com/assets/145425/10790622/45cef92a-7d7c-11e5-9d3c-6a900e8a7c3b.png" width=25%>

We render the reverse strand version of the default (`"from_start": true, "to_end": true`) the same way as the forward strand, as it doesn't provide any additional information. It's just an alternative way of saying the same thing.

<img src="https://cloud.githubusercontent.com/assets/145425/10790625/45d4a32a-7d7c-11e5-9d7b-9b9c17cdffe3.png" width=25%>

These edge types can all be represented in vg format, in GFA, and also in the graphviz output which was used to render these images. In the graphviz output, the different types of edges are modeled using [graphviz ports](http://graphviz.org/category/tags/port), which let us attach an edge to a particular corner of a node.

Note that in practice we don't usually need to render the node arrows, although this can sometimes help with ambiguous visualizations as in the preceding examples. You can add them back in by piping the graphviz output from vg through `sed s/arrowhead=none/arrowhead=normal/g`.

## Some complex examples

Now that you've learned what these graph representations mean, you can understand these examples. There are a few test cases which we've used during the extension of `vg` to handle cyclic graphs and bidirectional edges. They exhibit a mixture of cases that were initially problematic, and here can provide an example of what's possible to express and visualize with `vg`:

<img src="https://cloud.githubusercontent.com/assets/145425/10791789/d71e899a-7d81-11e5-850b-72e55beedc94.png" width=50%>

![weird looking twisty graph](https://cloud.githubusercontent.com/assets/145425/10791790/d71f143c-7d81-11e5-8438-f6c3f88c6903.png)

<img src="https://cloud.githubusercontent.com/assets/145425/10791788/d71af096-7d81-11e5-97b4-fea95093fa32.png" width=50%>