# General

This page will ultimately discuss the various indexes and their construction.

## Index types

* XG is a space-efficient representation of the graph. It is used in operations that do not make changes to the graph.
* GBWT is a haplotype index. It can store a large number of similar threads (paths over node identifiers; not paths over sequences) space-efficiently.
* GCSA2 (or simply GCSA) is a kmer index used for e.g. read mapping.

## Multithreading

* XG construction is sequential.
* GBWT construction uses two threads.
* GCSA construction is multithreaded using OpenMP. The number of threads defaults to the number of CPU cores. It can be changed with option `-t` in `vg index` or by setting environment variable `OMP_NUM_THREADS`.

## Files and filenames

### Primary files

These files are used by various VG subcommands. They remain valid in the long term.

* `graph.vg`: The graph itself.
* `graph.xg`: XG index.
* `graph.gbwt`: GBWT index.
* `graph.gcsa`: GCSA index.
* `graph.gcsa.lcp`: LCP array used to augment the GCSA index in some tasks.

### Secondary files

These files are used internally in various workflows. They can be safely deleted once the workflow has finished. Old files are probably no longer valid.

* Node mappings: Created by `vg ids`, updated by `vg prune -u`, used in GCSA construction. When `vg prune -u` simplifies the graph, it creates duplicates of original nodes. The node mapping is used to create a GCSA index that maps kmers to the original nodes.
* Thread databases: Created by GBWT construction, used in XG construction. The database contains information on the haplotypes in the GBWT index. It is stored in the XG index.
* Kmer files: Created by `vg kmers` or as temporary files in GCSA construction (see below). In the former case, the typical extension is `.graph`.

### Temporary files

Some index construction options create large temporary files. The directory for the temporary files is chosen according to the following rules:

1. User-defined directory, e.g. using option `-b` in `vg index`.
2. Environment variable `TMPDIR`.
3. Environment variable `TMP`.
4. Environment variable `TEMP`.
5. Environment variable `TEMPDIR`.
6. Environment variable `USERPROFILE`.
7. Directory `/tmp`.

Temporary files use the following naming schemes:

* `vg-kmers-tmp-<random>`: Temporary kmer files used in GCSA construction.
* `gcsa_<hostname>_<pid>_<counter>`: Temporary graph files used in GCSA construction.

When VG exits or fails in a controlled way, the temporary files are deleted. If VG crashes or is interrupted, some of the temporary files may remain.

# Indexing a small graph

If the graph is small, it should be stored in a single `.vg` file.

## Simple graph

No need to prune.

## Complex graph

### Without a reference

### With a reference

### With haplotypes

# Indexing a large graph

Large graphs should be stored in multiple `.vg` files, e.g. in one file per chromosome. This saves memory, and many operations can also be parallelized to save time.

## Simple graph

No need to prune.

## Complex graph

### Without a reference

### With a reference

### With haplotypes

