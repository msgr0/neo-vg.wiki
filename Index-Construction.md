# General

This page gives an overview of index construction with `vg index`. It assumes VG version 1.10.0 or later. Some details require pull requests that were merged after the release:
* [PR #1876](https://github.com/vgteam/vg/pull/1867) (September 10, 2018): GBWT construction for datasets larger than 1000GP.
* [PR #1883](https://github.com/vgteam/vg/pull/1883) (September 20, 2018): Complex graph with many paths.

There is a separate page for [[indexing huge datasets|Indexing Huge Datasets]] (e.g. tens of thousands of human samples).

## Index types

* XG is a space-efficient representation of the graph. It is used in operations that do not change the graph.
* GBWT is a haplotype index. It can store a large number of similar threads (paths over node identifiers; not paths over sequences) space-efficiently.
* GCSA is a kmer index used for e.g. read mapping.

## Multithreading

* XG construction is sequential.
* GBWT construction uses two parallel threads.
* Parts of GCSA construction are multithreaded using OpenMP. The number of threads defaults to the number of cores, but it can be changed with command line option `-t` or with environment variable `OMP_NUM_THREADS`.
* Parts of `vg prune` are also multithreaded using OpenMP.

## Graph/index files

These files are used by various VG subcommands. They remain valid in the long term.

* `graph.vg`: The graph itself.
* `graph.xg`: XG index.
* `graph.gbwt`: GBWT index.
* `graph.gcsa`: GCSA index.
* `graph.gcsa.lcp`: LCP array used to augment the GCSA index in some tasks.

## Helper files

These files are used internally in various workflows. They can be safely deleted once the workflow has finished. Old files are probably no longer valid.

* Node mappings: Created by `vg ids`, updated by `vg prune -u`, used in GCSA construction. When `vg prune -u` simplifies the graph, it creates duplicates of original nodes. The node mapping is used to create a GCSA index that maps kmers to the original nodes.
* Thread databases: Created by GBWT construction, used in XG construction. The database contains information on the haplotypes in the GBWT index. It is stored in the XG index.
* Kmer files: Created by `vg kmers` or as temporary files in GCSA construction (see below). In the former case, the typical extension is `.graph`.

## Temporary files

GCSA construction creates large temporary files. These files typically take hundreds of megabytes for each 1 Mbp of sequence in the graph.

If the graph is more complex than expected, the construction may use orders of magnitude more space before ultimately failing. By default, `vg index -g` is allowed to use 2048 gigabytes of temporary disk space. The limit can be changed with option `-Z`.

GBWT construction also uses temporary files to store run-length encoded phasing information. Most of the time, these files use similar space to the `.vcf.gz` file. Sometimes the files can be several times larger (e.g. human chromosome X with male and female samples in random order).

Temporary files use the following naming schemes:

* `vg-kmers-tmp-<random>`: Kmer files used as input to GCSA construction.
* `gcsa_<hostname>_<pid>_<counter>`: Temporary graphs created in GCSA construction.
* `phasing_<hostname>_<pid>_<counter>`: Phasing information used in GBWT construction.

### Temporary directory

The directory for the temporary files is chosen according to the following rules:

1. User-defined directory, e.g. from option `-b` in `vg index`.
2. Environment variable `TMPDIR`.
3. Environment variable `TMP`.
4. Environment variable `TEMP`.
5. Environment variable `TEMPDIR`.
6. Environment variable `USERPROFILE`.
7. Directory `/tmp`.

### Deleting temporary files

When VG exits or fails in a controlled way, the temporary files are deleted. If VG crashes or is interrupted, some of the temporary files may remain. It is usually a good idea to remove the temporary files after GCSA construction:

```
rm -f $TMPDIR/vg-kmers-temp-* $TMPDIR/gcsa_*
```

The same is true for GBWT construction:

```
rm -f $TMPDIR/vg-kmers-temp-* $TMPDIR/phasing_*
```

The above assumes that the temporary directory has been set using environment variable `TMPDIR`.

## Haplotype paths

### Path generation

GBWT construction (`vg index -G`) transforms a phased VCF file into a collection of haplotype paths in the graph. Every time there is a phase break, the construction starts a new path. There are two major causes of phase breaks:

* If a haplotype has alternate alleles at overlapping sites and the construction cannot resolve the overlap, there will be a phase break between the sites. There is an **experimental** option `-o` that discards the alternate allele at the second site when the overlap cannot be resolved.
* Unphased genotypes cause two phase breaks: one before the site and another after the site. There is an **experimental** option `-P` that replaces unphased genotypes with randomly phased ones.

If options `-o` and `-P` are both used, VG will typically generate chromosome-length haplotypes.

### Large datasets

The default construction parameters are suitable for 1000GP-scale data (5000 human haplotypes over 85 million variants). PR #1867 added three `vg index` options for building GBWT for larger collections of haplotypes:

* The size of the GBWT construction buffers can be changed to `N` million nodes with option `-u N` (default 100). It may be useful to increase buffer size for large chromosomes with a large number or variants, or when generating chromosome-length haplotypes. The buffers typically use 6`N` to 8`N` megabytes. For best performance, buffer size should be tens of times larger than most paths (e.g. `-N 500` or `-N 1000` if typical path length is 20 million nodes).
* By default, GBWT stores haplotype identifiers at one out of 1024 positions on each path. This can be changed with option `-n N`. In a 1000GP GBWT with the default distance, the stored identifiers take roughly as much space as the GBWT itself. If the number of haplotypes is substantially larger, the distance should also be proportionally longer. Each stored identifier typically takes 3 to 4 bytes of memory, while the time required for determining the haplotypes that contain a particular path is proportional to the distance between stored identifiers. 
* Parsing a massive VCF file can take hours or even days. Because the parse does not depend on GBWT construction parameters other than `-P`, parsing the file only once and storing the intermediate data on disk may save time when trying different parameters. By replacing the option `-G FILE` with `-e FILE`, `vg index` will write the intermediate data to files with prefix `FILE` instead of building a GBWT index. File `FILE_contig` will contain the reference path and the paths for each alternate allele for VCF contig `contig`, while files `FILE_contig_X_Y` will contain the phasing information for samples `X` to `X`+`Y`-1. These files can then be used as an input to the standalone GBWT construction tool `deps/gbwt/build_gbwt` with option `-p` (see the [GBWT wiki](https://github.com/jltsiren/gbwt/wiki/Construction-Interface)).

# Indexing a small graph

Small graphs (e.g. individual chromosomes or genomes smaller than 100 Mbp) are usually stored in a single `.vg` file. Indexing them is straightforward.

## Simple graph

If the graph does not contain complex regions (e.g. regions with many variants close to each other), we can usually index it directly.

### Without haplotypes

The following command builds both XG and GCSA indexes:

```
vg index -x graph.xg -g graph.gcsa graph.vg
```

### With haplotypes

At the moment, we can only build the GBWT index from a VCF file with phased genotypes. The construction requires that the VG graph contains paths corresponding to the variants. Such graphs can be built with the `-a` option:

```
vg construct -r reference.fa -v variants.vcf.gz -a > graph.vg
```

Once we have the graph, we can build all three indexes with a single command:

```
vg index -x graph.xg -G graph.gbwt -v variants.vcf.gz -g graph.gcsa graph.vg
```

## Complex graph

If the graph is complex, we must prune (simplify) it with `vg prune` before building the GCSA index. Pruning uses heuristics to identify complex regions and removes then completely. If we have a reference, a set of paths, or a set of haplotypes, we can replace the pruned regions with simplified versions of them.

### Without a reference or haplotypes

If there is no reference, we cannot avoid losing the complex regions completely from the index. We build the XG index for the original graph and the GCSA index for the pruned graph.

```
vg index -x graph.xg graph.vg
vg prune graph.vg > graph.pruned.vg
vg index -g graph.gcsa graph.pruned.vg
rm -f graph.pruned.vg
```

As the pruned graph is no longer needed, we can safely remove it.

### With a reference but without haplotypes

If we have a reference embedded as a path in the VG graph (e.g. from option `-r` in `vg construct`), we can restore it to the graph after pruning. The index will still lose all variation in the complex regions, but at least we have something in them.

```
vg index -x graph.xg graph.vg
vg prune -r graph.vg > graph.pruned.vg
vg index -g graph.gcsa graph.pruned.vg
rm -f graph.pruned.vg
```

Note that if the graph contains other paths in addition to the reference, they will be restored as well.

### With haplotypes

If we have a set of haplotypes, we can unfold each complex region into a set of paths corresponding to distinct haplotypes in that region. This way, we can include all observed variation in the GCSA index.

Again, we must have built the graph with option `-a`:

```
vg construct -r reference.fa -v variants.vcf.gz -a > graph.vg
```

We first build the XG index and the GBWT index. Then we prune and unfold the graph using the GBWT index. This produces a node mapping, which tells how to map the duplicated nodes on the unfolded paths to the corresponding original nodes. With the node mapping and the pruned graph, we can then build a GCSA index of the original graph.

```
vg index -x graph.xg -G graph.gbwt -v variants.vcf.gz graph.vg
vg prune -u -g graph.gbwt -m node_mapping graph.vg > graph.pruned.vg
vg index -g graph.gcsa -f node_mapping graph.pruned.vg
rm -f graph.pruned.vg node_mapping
```

### With many paths

PR #1883 added the support for unfolding paths in a graph without a GBWT index. This is primarily useful for graphs based on multiple alignment of sequences. Each of the sequences is embedded as a path in the graph, and pruning with `-r` would most likely just undo the pruning.

First we build an XG index for the original graph, storing the paths in the index. Then we prune the graph and unfold the paths, storing a node mapping as in the previous case. Finally we build a GCSA index using the node mapping.

```
vg index -x graph.xg graph.vg
vg prune -u graph.vg -m node_mapping > graph.pruned.vg
vg index -g graph.gcsa -f node_mapping graph.pruned.vg
rm -f graph.pruned.vg node_mapping
```

# Indexing a large graph

Large graphs should be stored in multiple `.vg` files, e.g. in one file per chromosome. This saves memory, and many operations can also be parallelized to save time. On the other hand, working with the graph is often more complicated.

In the following examples, we assume a genome with chromosomes 1 to 22, X, and Y. There is a shared reference file `reference.fa` and a separate VCF file (e.g. `chr12.vcf.gz`) for each chromosome.

## 1. Graph construction

We build a separate `.vg` file for each chromosome. Option `-R` selects a region of the genome, while option `-C` confirms that the region is a chromosome, disabling heuristics that could make wrong guesses. Earlier instructions limited node size to 32 bases with `-m 32` to improve GCSA performance, but that is no longer necessary.

### Without haplotypes

```
for i in $(seq 1 22; echo X; echo Y); do
    vg construct -r reference.fa -v chr${i}.vcf.gz -R $i -C > chr${i}.vg
done
```

Because graph construction uses much less memory than index construction, we can run multiple jobs in parallel. With GNU Parallel, we run all 24 jobs at once with:

```
(seq 1 22; echo X; echo Y) | parallel -j 24 "vg construct -r reference.fa -v chr{}.vcf.gz -R $i -C > chr{}.vg"
```

### With haplotypes

Again, we need option `-a`:

```
(seq 1 22; echo X; echo Y) | parallel -j 24 \
    "vg construct -r reference.fa -v chr{}.vcf.gz -R {} -C -a > chr{}.vg"
```

Note that this is much slower than graph construction without `-a`: about 6 hours for the 1000GP human graph.

## 2. Node ids

After construction, each `.vg` file has its own node id space, and node ids overlap between the files. Before continuing, we first need to transform the graphs to a shared id space with `vg ids -j`.

### Without haplotypes

```
vg ids -j $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vg; done)
```

Running `vg ids -j` multiple times is not recommended, as subsequent runs create gaps in the node id space.

### With haplotypes or with many paths

We need to produce an empty node mapping to tell `vg prune` where the ids of duplicated nodes should start from:

```
vg ids -j -m mapping $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vg; done)
cp mapping mapping.backup
```

This takes around 3 hours for the 1000GP human graph.

`vg prune` modifies the node mapping, so it is better to have a backup if we have to prune the graphs again with different parameters. It is also possible to recreate the empty mapping with `vg ids -m` (without option `-j`), but it is much slower than using a backup.

## 3. GBWT construction

### Without haplotypes

We do not need a GBWT index if we do not have haplotypes.

### With haplotypes

If we have haplotypes, the first index we need to build is the GBWT index:

```
for i in $(seq 1 22; echo X; echo Y); do
    vg index -G chr${i}.gbwt -v chr${i}.vcf.gz -F chr${i}.threads chr${i}.vg
done
```

In addition to the GBWT index, each job also produces a thread database (e.g. `chr12.threads`).

GBWT construction uses around 100 MB of memory for every 1 Mbp of sequence in the graph. Every indexing job uses two threads. If we have sufficient memory and CPU cores, we can run multiple jobs in parallel. For example, a system with 32 cores and 244 GB of memory can build the 1000GP GBWT using 14 jobs:

```
(echo X; seq 1 22; echo Y) | parallel -j 14 "vg index -G chr{}.gbwt -v chr{}.vcf.gz chr{}.vg"
```

Each job takes time proportional to the size of the chromosome. We start the job for chrX first, as we want to start long jobs early. The total time is 10-15 for the 1000GP graphs.

Finally we merge the GBWT indexes for individual chromosomes into a single file `all.gbwt`:

```
vg gbwt -m -f -o all.gbwt $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.gbwt; done)
```

This takes around 10 minutes with the 1000GP graphs.

## 4. XG construction

We build a single XG index `all.xg` for the entire genome.

### Without haplotypes

```
vg index -x all.xg $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vg; done)
```

### With haplotypes

We also store the thread databases in the XG index. Note that the order of the graphs must be the same as in the `vg gbwt` merging command:

```
vg index -x all.xg \
    $(for i in $(seq 1 22; echo X; echo Y); do echo "-F chr${i}.threads"; done) \
    $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}.vg; done)
```

The thread databases (`chr*.threads`) are no longer necessary and can be safely deleted. We may also want to keep them around if we need to rebuild the XG index.

## 5. Graph pruning

We must prune the complex regions of the graph before building a GCSA index.

### Simple graph

No pruning is necessary.

### Complex graph without a reference or haplotypes

```
for i in $(seq 1 22; echo X; echo Y); do
  vg prune chr${i}.vg > chr${i}.pruned.vg
done
```

Because pruning loads the VG graph in memory, memory usage is high: typically 100-200 MB for each 1 Mbp of sequence in the graph. Some parts are also multithreaded. Even though the pruning jobs are independent, parallelization options are limited on a single system. 

### Complex graph with a reference but without haplotypes

```
for i in $(seq 1 22; echo X; echo Y); do
  vg prune -r chr${i}.vg > chr${i}.pruned.vg
done
```

Note that if the graph contains other paths in addition to the reference, they will be restored as well.

### Complex graph with haplotypes

We start with an empty node mapping and update it with `-a -m`:

```
cp mapping.backup mapping
for i in $(seq 1 22; echo X; echo Y); do
  vg prune -u -g chr${i}.gbwt -a -m mapping chr${i}.vg > chr${i}.pruned.vg
done
```

Note that because all indexing jobs update the same node mapping, they must be run sequentially. Pruning the 1000GP graphs takes 3-4 hours.

The GBWT indexes for individual chromosomes (`chr*.gbwt`) are no longer necessary. They can be safely deleted. On the other hand, it may be useful to keep them if we want to prune the graph again with different parameters.

### Complex graph with many paths

This requires PR #1883. As with haplotypes, we start with an empty node mapping and update it with `-a -m`:

```
cp mapping.backup mapping
for i in $(seq 1 22; echo X; echo Y); do
  vg prune -u -a -m mapping chr${i}.vg > chr${i}.pruned.vg
done
```

Note that because all indexing jobs update the same node mapping, they must be run sequentially.

## 6. GCSA construction

We can finally build the GCSA index `all.gcsa` (with `all.gcsa.lcp`).

### Simple graph

```
vg index -g all.gcsa $(for i in $(seq 22; echo X; echo Y); do echo chr${i}.vg; done)
```

### Complex graph without haplotypes

```
vg index -g all.gcsa $(for i in $(seq 22; echo X; echo Y); do echo chr${i}.pruned.vg; done)
```

The pruned graphs (`chr*.pruned.vg`) are no longer necessary and can be safely deleted. On the other hand, we may want to keep them around if we need to rebuild the GCSA index.


### Complex graph with haplotypes or with many paths

We use the node mapping from `vg prune` to map the duplicate nodes to the corresponding originals:

```
vg index -g all.gcsa -f mapping $(for i in $(seq 22; echo X; echo Y); do echo chr${i}.pruned.vg; done)
```

GCSA construction takes around 35 hours for the 1000GP graphs.

The pruned graphs (`chr*.pruned.vg`) and the node mapping `mapping` are no longer necessary and can be safely deleted. On the other hand, we may want to keep them around if we need to rebuild the GCSA index.

