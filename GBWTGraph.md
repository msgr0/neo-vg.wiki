# General

[[GBWTGraph|https://github.com/jltsiren/gbwtgraph]] is a `HandleGraph` implementation based of the graph induced by the threads stored in a GBWT index. It provides fast access to node sequences and an option to restrict graph traversals to paths supported by the indexed threads. An existing graph can be converted into GBWTGraph using the `vg gbwt` subcommand. Most construction options also require a GBWT index.

## GBWTGraph construction

```
vg gbwt [options] -g output.gg -x input-graph input.gbwt
```

This builds GBWTGraph `output.gg` from graph `input-graph` and GBWT index `input.gbwt`.

* `-p`: Show progress information.


## Greedy path cover

## Sampling local haplotypes
