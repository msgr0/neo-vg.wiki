<!-- !test program bash -eo pipefail -->
This tutorial covers mapping long reads to a pangenome reference with `vg giraffe`. This tutorial covers **DNA reads** from long-read sequencers like those from Oxford Nanopore or PacBio; for RNA-seq, see [[Long‐read RNA‐seq with pre‐existing pangenome]]. For short reads like Illumina or Element, see [[Mapping short reads with Giraffe]].

## Installation
Long-read support was released in **vg 1.63.0**. Make sure to [install a new enough version of vg](https://github.com/vgteam/vg?tab=readme-ov-file#installation).

## Obtaining Data

You will need a file of reads to align. For this example, we will use `longread/hifi.fq`. You will also need a pangenome to map to. For this example, we will use the "AF-Filtered VG indexes" graph from [the Human Pangenome Reference Consortium version 1.1 release](https://github.com/human-pangenomics/hpp_pangenome_resources/tree/main), based on a CHM13 linear reference. You can get it here:

 * https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/freeze/freeze1/minigraph-cactus/hprc-v1.1-mc-chm13/hprc-v1.1-mc-chm13.d9.gbz

You can also pre-download the distance index for the graph to save on indexing time:

 * https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/freeze/freeze1/minigraph-cactus/hprc-v1.1-mc-chm13/hprc-v1.1-mc-chm13.d9.dist

<details>
<summary>
If you don't want to use the full-size graph, you can use a small test graph included with vg to follow along.
</summary>
<!-- !test check Can build example long read target graph -->
```
vg gbwt --gbz-format -g hprc-v1.1-mc-chm13.d9.gbz -G longread/graph.gfa
```
</details>

## Indexing Data

While `vg giraffe` can do its own indexing, you can pre-index the graph to prevent your first `vg giraffe` run from needign to do it (and then distribute the indexes to your cluster nodes, if operating on a cluster). You can do this with:

<!-- !test check Can build example long read target graph indexes -->
```
vg autoindex --workflow lr-giraffe --prefix hprc-v1.1-mc-chm13.d9 --gbz hprc-v1.1-mc-chm13.d9.gbz
```

This will create some index files.
<!-- !test in List graph indexes -->
```
ls hprc-v1.1-mc-chm13.d9.*
```

<!-- !test out List graph indexes -->
```
hprc-v1.1-mc-chm13.d9.dist
hprc-v1.1-mc-chm13.d9.gbz
hprc-v1.1-mc-chm13.d9.longread.withzip.min
hprc-v1.1-mc-chm13.d9.longread.zipcodes
```

The new files are:
 * `hprc-v1.1-mc-chm13.d9.dist` (the distance index, if you don't have it already)
 * `hprc-v1.1-mc-chm13.d9.longread.withzip.min` (the "minimizers" used to find seeds, with embedded "zipcodes")
 * `hprc-v1.1-mc-chm13.d9.longread.zipcodes` (the zipcodes too large to store in the minimizer file)
