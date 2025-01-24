<!-- !test program bash -eo pipefail -->
This tutorial covers mapping long reads to a pangenome reference with `vg giraffe`. This tutorial covers **DNA reads** from long-read sequencers like those from Oxford Nanopore or PacBio; for RNA-seq, see [[Long‐read RNA‐seq with pre‐existing pangenome]]. For short reads like Illumina or Element, see [[Mapping short reads with Giraffe]].

## Installation
Long-read support was released in **vg 1.63.0**. Make sure to [install a new enough version of vg](https://github.com/vgteam/vg?tab=readme-ov-file#installation).

## Obtaining Data

You will need a file of reads to align. For this example, we will use `longread/hifi.fq`. You will also need a pangenome to map to. For this example, we will use the "AF-Filtered VG indexes" graph from [the Human Pangenome Reference Consortium version 1.1 release](https://github.com/human-pangenomics/hpp_pangenome_resources/tree/main), based on a CHM13 linear reference. You can get it here:

 * https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/freeze/freeze1/minigraph-cactus/hprc-v1.1-mc-chm13/hprc-v1.1-mc-chm13.d9.gbz

You can also pre-download the distance index for the graph to save on indexing time:

 * https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/freeze/freeze1/minigraph-cactus/hprc-v1.1-mc-chm13/hprc-v1.1-mc-chm13.d9.dist

**Don't** download any other index files; the HPRC 1.1 graphs pre-date long-read support in Giraffe, and the other index files need to be re-generated.

<details>
<summary>
If you don't want to use the full-size graph, you can use a small test graph included with vg to follow along.
</summary>

<!-- !test check Can build example long read target graph -->
```
vg gbwt --gbz-format -g hprc-v1.1-mc-chm13.d9.gbz -G longread/graph.gfa
```

</details>

## Indexing the Graph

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

## Mapping Long Reads

To invoke `vg giraffe` in long-read mode, use the `--parameter-preset`/`-b` option to specify `hifi` (for PacBio HiFi reads) or `r10` (for Oxford Nanopore R10 chemistry reads), as appropriate for your data. Use the `--gbz-name`/`-Z` option to specify the `.gbz` graph file, and the `--fastq-in`/`-f` option to specify the input reads in FASTQ format. You can also add `--progress`/`-p` for informative progress messages, and remember to redirect the aligned reads to a GAM file.

<!-- !test check Can align long reads -->
```
vg giraffe -b hifi -Z hprc-v1.1-mc-chm13.d9.gbz -f longread/hifi.fq -p >hifi.mapped.gam
```

If you prefer standard GAF-format output, you can ask for that with the `--output-format`/`-o` option:

<!-- !test check Can align long reads to GAF -->
```
vg giraffe -b hifi -Z hprc-v1.1-mc-chm13.d9.gbz -f longread/hifi.fq -p -o GAF >hifi.mapped.gaf
```

And if you want to go straight to linear-reference BAM, that's available too. But when working with long reads, **remember to add `--prune-low-cplx`/`-P`** to the command when surjecting to BAM, to re-compute slippery parts of the alignment against the linear target reference, since with long reads you won't be able to do indel realignment later.

<!-- !test check Can align long reads to BAM -->
```
vg giraffe -b hifi -Z hprc-v1.1-mc-chm13.d9.gbz -f longread/hifi.fq -p -o BAM -P >hifi.mapped.bam
```