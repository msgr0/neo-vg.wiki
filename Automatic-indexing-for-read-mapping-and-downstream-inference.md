# Preamble

The VG toolkit consists of many different tools, but one of the tasks it is most known for is read mapping. Indeed, VG contains three separate mapping algorithms.

1. [`vg map`](https://www.nature.com/articles/nbt.4227): the original, highly accurate mapping algorithm
2. [`vg mpmap`](https://www.biorxiv.org/content/10.1101/2021.03.26.437240v1): a splice-aware mapping algorithm that can produce [[multipath alignments|Multipath alignments and vg mpmap]]
3. [`vg giraffe`](https://www.biorxiv.org/content/10.1101/2020.12.04.412486v1): the fast and accurate haplotype-based mapping algorithm

Each of these mapping tools depends on a sizeable body of specialized research in data structures and algorithms. As a result, they each require a different set of indexes to be built before mapping. In the past, navigating the indexing process has been a pain point for our users. The indexing algorithms and their documentation are spread across several `vg` subcommands, and the steps need to be applied in a specific order to produce valid, usable results.

The `vg autoindex` subcommand is designed to alleviate the pain involved in this process. Rather than having an interface based on which index you want to produce, it has an interface based on which mapping tool you want to run. The inputs are all common interchange formats like FASTA, VCF, and GFA. Internally, `vg autoindex` has the logic of our best practice indexing pipelines built in. Power users might still find need for the individual indexing subcommands, but our goal is to produce indexes for all common use cases in a single command.

# Examples

Most invocations for `vg autoindex` require very little configuration. The primary arguments are the `--workflow`, which indicates which mapper you want to run, and a set of interchange data formats.

### Indexing for `vg map`

```
vg autoindex --workflow map --prefix /path/to/output --ref-fasta reference.fasta --vcf variants.vcf.gz
```

### Indexing for `vg mpmap` and downstream inference using [`rpvg`](https://github.com/jonassibbesen/rpvg)

```
vg autoindex --workflow mpmap --prefix /path/to/output --ref-fasta reference.fasta --vcf variants.vcf.gz \
       --tx-gff transcripts.gff
```

