These are the steps you'd require to generate and map to a [[variation graph]] based on GRCh37 and the 1000G phase 3 release.

Two files are required, the reference [`hs37d.fa`](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz) (700M) and the [p3v5a sites list from the 1000G](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz) (several G). I used a slightly older version that what is now available, `ALL.wgs.phase3_shapeit2_mvncall_integrated_v5.20130502.sites.vcf.gz`, but it does not matter for the purposes of this tutorial. You'll need a system with at least 64G of RAM (more won't hurt) to build the disk-backed rocksdb-based index, and 256G of RAM for the xg and GCSA2 based index.

To prepare, let's download the source files and unzip the reference:

```shell
# get the reference
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz
# and the 1000G VCF
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz
# and its index
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz.tbi
# unpack the reference
gunzip hs37d5.fa.gz
```

## Construction

In [[vg construct]], we take a VCF file and the reference sequence it was based on and generate a variation graph suitable for use by other tools in vg. In the construction process we interpret the VCF+ref combination as a [directed acyclic sequence graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph). Variants in the input are decomposed using pairwise alignment between the reference and alternate, so that the input is interpreted as if it had been passed through [vcfallelicprimitives](https://github.com/ekg/vcflib#vcfallelicprimitives).

The construction process can be distributed, as we'll construct the whole genome graph one chromosome at a time. We specify which chromosome we want to work on by giving `vg construct` the `-R`/`--region` parameter, which limits the constructed graph to a particular reference range. Any samtools-format region specifier will work, but here we'll use whole chromosomes. Presently, it's advisable to break the construction apart due to memory requirements of vg--- it is optimized for high performance mutable graphs, and stores them in memory in a very non-succinct way.

Now we make a file `$i.vg` for each chromosome `$i`:

```bash
for i in $(seq 1 22; echo X; echo Y);
do
    vg construct -R $i -r hs37d5.fa -v \
       ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz \
       -t 32 -m 50 >$i.vg 2>$i.err
done
```

This step should take about 5 hours when using 32 cores (`-t, --threads`). If you can run it in parallel on a cluster, you'll be limited by the longest-running chromosomes, which should take about 45 minutes. The result will be around 3G of `.vg` files, which are compressed [protobufv3](github.com/google/protobuf) defined by the vg [format specification](https://github.com/ekg/vg/blob/master/vg.proto) with a chunked on-disk format implemented by [stream.hpp](https://github.com/ekg/stream).

## Node ID coordination

Next, we'll need to generate a joint id space across each graph, since they were generated without coordination. The node id space that results from `vg construct` will be partially ordered based on the fact that a reference + VCF will generate a DAG. There are other ways to work around this (such as giving each graph a big node id space up front) but this seems to be the simplest solution. It will take another hour or so:

```bash
vg ids -j $(for i in $(seq 22; echo X; echo Y); do echo $i.vg; done)
```

Note that I'm passing multiple `.vg` files to `vg ids`. These are treated as if they define one big graph. You can pass multiple sub-graphs to `vg kmers`, `vg ids`, and `vg index`. Each graph will be loaded and processed serially, limiting maximum memory to the size of the largest graph in memory.

## Indexing

Now that the `.vg` files contain a single graph with a coherent node id system, we can convert them into a single database that contains both the graph itself and kmers of the graph.

There are two approaches to do so using vg. The first is based around rocksdb, and the second uses [GCSA2](https://github.com/jltsiren/gcsa2) to index the kmer space of the graph and [xg](https://github.com/ekg/xg) to store the graph and its labeled paths. If you only have a small amount of RAM on your server (64G or less) then you'll need to build the index using rocksdb. This will be disk backed and slow, but it will enable operations on the full graph. However, if you have a server with 256G of RAM or more, you'll get much better performance out of the xg/GCSA combination, and the indexes you generate can be used on any system with 20G of RAM or more. The latter is the preferred approach, and will be supported into the future, whereas the rocksdb index was constructed as a prototype and will be maintained as long as practical to provide a second implementation of this functionality for testing.

### xg/GCSA index (high-memory build; low-memory runtime; fast)

You will need 20G of disk to build this index pair. Both indexing processes will require a large amount of memory (100-220G), and you may wish to distribute parts of the GCSA indexing over a cluster to complete in a reasonable amount of wallclock time.

We build the xg index in one step:

```bash
vg index -x wg.xg $(for i in $(seq 22; echo X; echo Y); do echo $i.vg; done)
```

The resulting index is 12G, and takes up about the same amount of space on disk and in memory. It also provides near constant-time guarantees on queries.

The GCSA index requires several steps. First, we mask out high-complexity regions from the graph using `vg mod -p`, and then strip short subgraphs that might result with `vg mod -S`. We use this reduced complexity graph to generate kmers from the graph in a format suitable for the gcsa2 `build_gcsa` command.

```bash
for $chr in $(seq 1 22; echo X; echo Y)
do
    vg mod -pl 16 -t 16 -e 3 $chr.vg \
        | vg mod -S -l 100 - >$chr.k16e3l100.vg
    vg kmers -gB -k 16 -F -H 1000000000 -T 1000000001 -t 16 \
        $chr.k16e3l100.vg > $chr.k16e3l100.graph
done
```

Although it masks regions of the graph, the complexity reduction does not destroy the id space. As such we can use the new graph to build an index for the whole genome graph.

We build the index using the `build_gcsa` utility from GCSA2. (You can obtain this by running `make` in the gcsa2 submodule in vg.)

```bash
build_gcsa -d 1 -o wg $(for i in $(seq 22; echo X; echo Y); do echo $i.k16e3l100; done)
```

The resulting gcsa index will be named `wg.gcsa`. If you generate several indexes using different parameters to vg mod, you might want to provide them with different names so as to not mix them up when using them in mapping.

### RocksDB (disk-backed; low-memory; slow; legacy)

You will need about 90G of disk for this index, so make sure you have sufficient disk space. If not, you can always test with a single chromosome.

```bash
vg index -s -k 27 -e 7 -d wg.index.k27e7 -t 30 -p $(for i in $(seq 1 22; echo X; echo Y); do echo $i.vg; done)
```

This should take about 36 hours, but is obviously hugely dependent on your system setup. Performance is currently bound by a sorting step at the end of the process--- we're putting things into a big sorted string table, with keys that related to identities in the graph, such as nodes, edges, paths, and kmers.

## Alignment

With the index created, we can map reads against it index. In this case we'll use paired-end mapping based off of an interleaved fastq file. An easy way to generate one is to use `samtools sort -n` on an existing SAM/BAM/CRAM file, and then stream it into an interleaved fastq format with `samtools bam2fq`.

Assuming we use the xg/GCSA index on a 32-core machine, we can use this command line to run mapping:

```bash
# sort the CRAM file by read name so we can use the pairs in mapping
samtools sort -@ 16 -n aln.cram -o x \
    | samtools view -CT ~/graphs/hs37d5.fa - >aln.rnsrt.cram
# convert the alignments to interleaved fastq and map
samtools bam2fq aln.rnsrt.cram \
    | vg map -if - -g wg.gcsa -x wg.xg \
        -t 32 -k 27 -GFX 1.5 -T 50 -l 12 -S 5 >aln.gam
```

For the old-style rocksdb index the map command would be `vg map -if - -d wg.k27e7 -t 16 -GFX 1.8`. You'll probably want to cache this in RAM if possible via `cat wg.k27e7/* >/dev/null`, although if you have enough RAM to cache the rocksdb index you should probably build the xg/GCSA index pair.

## Surjection

As nothing is yet set up to call variants directly on `vg` graphs, the output can be [surjected](https://en.wikipedia.org/wiki/Surjective_function) back into the reference space for downstream processing. This process is basically a local remapping of the reads to only the reference path.

```bash
(seq 22; echo X; echo Y) >GRCh37.path_names
vg surject -g wg.gcsa -x wg.xg -i GRCh37.path_names -t 8 -b aln.gam >aln.surj.bam
```

[Pairing information is lost in the last step](https://github.com/ekg/vg/issues/25). Also, [there is no concept of mapping quality at this point](https://github.com/ekg/vg/issues/26), so I am just setting something reasonable so that variant callers downstream don't choke on the results. You can then use the output BAM file as if it's been produced by a regular mapper.

## Errata

If you're interested in inspecting any of the results (graphs and alignments) check out `vg view`.

```bash
vg view -a aln.gam >aln.json
vg view 1.vg >1.gfa
```
You can chain commands together, for instance grabbing only a little bit of the reference using `vg find` and then converting it into something that can be visualized with graphviz.

```bash
vg find -p 7:10000000-10001000 -d wg.k27e7 | vg view -d - >viz.dot
```