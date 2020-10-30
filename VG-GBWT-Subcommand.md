# Overview

The `vg gbwt` subcommand is a pipeline for building and manipulating GBWT indexes and GBWTGraphs.

## GBWT and r-index

The [[GBWT|https://github.com/jltsiren/gbwt]] is an FM-index that can store a large number of similar threads (paths over node identifiers) space-efficiently.

The r-index is an optional structure that augments the GBWT for faster `locate()` queries. It is not currently used in the VG toolkit.

## GBWTGraph

The [[GBWTGraph|https://github.com/jltsiren/gbwtgraph]] is a `HandleGraph` implementation based of the graph induced by the threads stored in a GBWT index. It provides fast access to node sequences and an option to restrict graph traversals to paths supported by the indexed threads.

## Pipeline

There are several steps in the pipeline. Most steps require either one input GBWT or multiple input GBWTs. The input GBWTs are either loaded from the files specified in the input args or built in earlier steps.

1. Build GBWT indexes from phased VCF files, paths embedded in the graph, or alignments in GAF/GAM files.
2. Merge multiple GBWT indexes.
3. Remove a sample from the GBWT index.
4. Build, augment, or replace the GBWT index with a greedy path cover algorithm.
5. Build a GBWTGraph.
6. Build an r-index.
7. Print GBWT metadata.
8. Extract the GBWT threads.

If the pipeline produces an output GBWT, it will be written after step 4.

# GBWT construction and merging (steps 1 and 2)

## Construction from phased VCF files

## Construction from embedded paths

## Construction from GAF/GAM files

## Merging

# Path cover GBWTs (step 4)

# GBWTGraph construction (step 5)

# Other steps
