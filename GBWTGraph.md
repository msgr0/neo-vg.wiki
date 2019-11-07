# General

[[GBWTGraph|https://github.com/jltsiren/gbwtgraph]] is a `HandleGraph` implementation based of the graph induced by the threads stored in a GBWT index. It provides fast access to node sequences and an option to restrict graph traversals to paths supported by the indexed threads. An existing graph can be converted into GBWTGraph using the `vg gbwt` subcommand. Most construction options also require a GBWT index.

## GBWTGraph construction

```
vg gbwt [options] -g output.gg -x input-graph input.gbwt
```

The basic construction option builds GBWTGraph `output.gg` from graph `input-graph` and GBWT index `input.gbwt`.

* `-p`: Show progress information.

## Greedy path cover

```
vg gbwt [options] -g output.gg -o output.gbwt -x input-graph -P
```

This option finds a greedy (maximum) path cover of graph `input-graph`. The cover consists of N paths in each component of the input graph. For each path, we start from an arbitrary node with the lowest coverage so far and extend in both directions. When multiple extensions are possible, we consider K-node contexts and select one with the lowest coverage. The algorithm is based on the one used in the Pan-genome Seed Index (PSI); see the comments in [[the header|https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/path_cover.h]] for further details.

* `-p`: Show progress information.

## Sampling local haplotypes
