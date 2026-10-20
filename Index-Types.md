<!-- Reference -->

The following assumes vg **version 1.41.0** or later unless otherwise noted.

This page provides further information on the indexes discussed in [[Index Construction]].
Some file types not listed here are described at [[File Types]].

## Graphs

### XG

XG is a space-efficient immutable graph. It is typically used in **mappers** and other applications that do not modify the graph. Multiple graphs can be combined into a single XG index with `nvg index -x`. By default, the variants (alt paths) created with `nvg construct -a` are not stored as paths in the XG index. They can be included with option `-L`. A single graph can be converted into XG format with `nvg convert -x`. 

The usual extension for XG files is `.xg`.

### GBWTGraph / GBZ

GBWTGraph is an immutable graph induced by the paths stored in an GBWT index. It uses the GBWT for graph topology and stores the sequences in the graph itself. Nodes and edges of the original graph not used on any GBWT path are not included in the GBWTGraph. Because any changes to the GBWT index make the GBWTGraph invalid, **standalone GBWTGraph files are no longer supported**.

GBZ is a wrapper that stores a GBWT index and the corresponding GBWTGraph. While the GBWTGraph file format corresponds closely to the in-memory representation of the data, GBZ compresses the sequences and is much more space-efficient. GBZs can be built with `nvg gbwt -g` (step 5 of the [`nvg gbwt` pipeline](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand)).

A GBWTGraph often contains many haplotypes. Since the introduction of path senses in version 1.41.0, `nvg convert` will include the haplotypes when converting a GBWTGraph / GBZ graph to other graph types. This can make the resulting graph excessively large. To avoid including the haplotypes, use `nvg convert` with option `-H` / `--drop-haplotypes`.

The usual extension for a GBZ graph is `.gbz`.

## Indexes

### GCSA

GCSA (sometimes called GCSA2) is an FM-index of a pruned de Bruijn graph that approximates the original graph. Queries up to a certain length (typically 256 bp) map perfectly to the original graph (or its subgraph if the graph was complex and had to be pruned). Longer queries may yield false positives. In most applications, **GCSA also needs the LCP array** for additional functionality. A GCSA index can be built with `nvg index -g`. The inputs are typically pruned single-chromosome graphs.

The usual extensions are `.gcsa` for GCSA and `.gcsa.lcp` for the LCP array.

### GBWT

The GBWT is an FM-index that stores similar paths space-efficiently. In most applications, it is used for storing (real or artificial) **haplotypes**. A GBWT index may also contain metadata with structured (sample, contig, haplotype, fragment) names for each path. Paths with sample name `_gbwt_ref` are often interpreted as generic paths.

Steps 1-2 of the [`nvg gbwt` pipeline](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand) build a GBWT index from several input types, including phased VCF (`-v`), GFA (`-G`), GBZ (`-Z`), embedded paths in a graph (`-E`), and GAM/GAF (`-A` / `-A --gam-format`).

The usual extension for a GBWT index is `.gbwt`.

**Note:** Older materials may refer to the paths stored in a GBWT index as threads, which can easily be confused with computational threads. This separation between full paths and lightweight threads existed, because GBWT paths have more limited functionality and often cannot be used in places that expect a proper path. This distinction has been obsolete since the introduction of the [[Path Metadata Model]].

### Distance index

A distance index stores a hierarchical snarl decomposition of the graph and uses it for computing shortest distances between positions in the graph. The index is built with `nvg index -j`.

The typical extension for a distance index is `.dist`.

### Zipcodes file

A zipcodes file stores "zipcode" information for seed kmers in the graph, when that information is too long to embed directly in the minimizer index (see below). The zipcodes file is built with `nvg minimizer` at the same time as the minimizer index, by using the `-z`/`--zipcode-name` option.

The usual extension for a minimizer index is `.zipcodes`.

### Minimizer index

A minimizer index stores a subset of kmers from the haplotypes and the corresponding graph positions in a hash table. The positions must be annotated with distance information for faster distance index queries. Minimizer indexes are built with `nvg minimizer`. The construction requires a GBZ graph.

The usual extension for a minimizer index is `.withzip.min`; the `.withzip` part indicates that the minimizer index has embedded zipcode information and is paired with a zipcodes file (see above).

## Workflows

Most users should produce their index files by using the streamlined [`nvg autoindex` command](https://github.com/vgteam/vg/wiki/Automatic-indexing-for-read-mapping-and-downstream-inference).

### `nvg map` and `nvg mpmap`

The `nvg map` and `nvg mpmap` workflows require a graph (usually XG index) and a GCSA index with the LCP array. They may also uses a GBWT index with haplotypes for (potentially) more accurate alignment scores.

### `nvg giraffe`

Giraffe requires the following indexes:

* A GBZ graph containing:
  * GBWT index with haplotypes. The GBWT should be augmented with artificial haplotypes for decoys etc (`nvg gbwt -a`). If the number of haplotypes is large (hundreds or more), it is usually better to downsample them (`nvg gbwt -l`; also augments the result).
  * The corresponding GBWTGraph.
* A distance index.
* A minimizer index annotated with information from the distance index.

Note that the zipcode/minimizer indexes area different for the short read and long read modes due to different values of `k`. The long-read indexes will be named `.longread.zipcodes` and `.longread.withzip.min`, with short read ones named similarly.
