## Graphs

### XG

XG is a space-efficient immutable graph. It is typically used in mappers and other applications that do not modify the graph.

Multiple graphs can be combined into a single XG index with `vg index -x`. By default, the variants (alt paths) created with `vg construct -a` are not stored as paths in the XG index. They can be included with option `-L`.

A single graph can be converted into XG format with `vg convert -x`. 

The usual extension for XG files is `.xg`.

### GBWTGraph

## Indexes

### GCSA

### GBWT

### Distance index

### Minimizer index
