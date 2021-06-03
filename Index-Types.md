## Graphs

### XG

XG is a space-efficient immutable graph. It is typically used in mappers and other applications that do not modify the graph.

Multiple graphs can be combined into a single XG index with `vg index -x`. By default, the variants (alt paths) created with `vg construct -a` are not stored as paths in the XG index. They can be included with option `-L`.

A single graph can be converted into XG format with `vg convert -x`. 

The usual extension for XG files is `.xg`.

### GBWTGraph / GBZ

GBWTGraph is an immutable graph induced by the threads (lightweight paths) stored in an GBWT index. It uses the GBWT for graph topology and stores the sequences in the graph itself. Nodes and edges of the original graph not used on any GBWT thread are not included in the GBWTGraph. Any changes to the GBWT index make the GBWTGraph invalid.

GBZ is a wrapper that stores a GBWT index and the corresponding GBWTGraph. While the GBWTGraph file format corresponds closely to the in-memory representation of the data, GBZ compresses the sequences and is much more space-efficient.

GBWTGraphs can be built with `vg gbwt -g` (step 5 of the pipeline). Option `--gbz-format` stores the graph in GBZ format.

The usual extensions are `.gg` for GBWTGraph and `.gbz` for GBZ.

## Indexes

### GCSA

### GBWT

### Distance index

### Minimizer index

## Workflows

### `vg map`

### `vg giraffe`

