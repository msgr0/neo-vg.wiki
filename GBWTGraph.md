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

This option finds a greedy path cover of graph `input-graph`. The cover consists of N paths in each component of the input graph. For each path, we start from an arbitrary node with the lowest coverage so far and extend in both directions. When multiple extensions are possible, we consider K-node contexts and select one with the lowest coverage. The algorithm is based on the one used in the Pan-genome Seed Index (PSI); see the comments in [[the header|https://github.com/jltsiren/gbwtgraph/blob/master/include/gbwtgraph/path_cover.h]] for further details.

Note that this is a greedy algorithm for a maximum coverage problem. We try to cover as many nodes as possible with the N paths, but some nodes may not be covered.

Once the path cover has been found, we store it in GBWT index `output.gbwt`. We then build the GBWTGraph and store it in `output.gg`.

* `-p`: Show progress information.
* `-n N`: Find a `N`-path cover (default 16).
* `-k N`: Use `N`-node contexts (default 4).
* `-b N`: Use `N`-million node GBWT construction buffers (default 100). This should be at least an order of magnitude larger than the length of the paths.
* `-i N`: Store thread identifiers at one out of `N` nodes (default 1024). This functionality is not really used in VG at the moment.

## Sampling local haplotypes
