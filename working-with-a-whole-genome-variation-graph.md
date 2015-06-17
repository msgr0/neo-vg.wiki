These are the steps you'd require to generate and map to a variation graph based on GRCh37 and the 1000G phase 3 release.

Two files are required, the reference [`hs37d.fa`](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz) (700M) and the [p3v5a sites list from the 1000G](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5a.20130502.sites.vcf.gz) (several G). I used a slightly older version that what is now available, `ALL.wgs.phase3_shapeit2_mvncall_integrated_v5.20130502.sites.vcf.gz`, but it does not matter for the purposes of this tutorial. You'll need a system with at least 64G of RAM (more won't hurt). *Note that you must decompress the reference with gunzip before using it in vg!!*

## Construction

Construction is done by chromosome using the `-R`/`--region` flag to `vg construct`, which limits the constructed graph to a particular reference range. We need to construct by chromosome or we might use all available RAM on smaller systems. In practice we don't ever need to load the entire reference graph into memory as a `VG` object, which keeps in-memory indexes of the nodes and edges that are rather large, so it's fine to break things up like this. It also lets us run construction in parallel on a cluster.

So the basic idea is a loop over the chromosomes. We'll make a file `$i.vg` for each chromosome `$i`.

```bash
for i in $(seq 1 22; echo X; echo Y);
do
    vg construct -R $i -r ~/graphs/hs37d5.fa -v \
       ~/graphs/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5.20130502.sites.vcf.gz \
       -t 32 -m 50 >$i.vg 2>$i.err
done
```

This step should take about 5 hours when using 32 cores as we are here. If you can run it in parallel on a cluster, you'll be limited by the longest-running chromosomes, which should take about 45 minutes.

## Node ID coordination

Next, we'll need to generate a joint id space across each graph, since they were generated without coordination. The node id space that results from `vg construct` will be partially ordered based on the fact that a reference + VCF will generate a [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph). There are other ways to work around this (such as giving each graph a big node id space up front) but this seems to be the simplest solution. It will take another hour or so:

```bash
vg ids -j $(for i in $(seq 22; echo X; echo Y); do echo $i.vg; done)
```

Note that I'm passing multiple `.vg` files to `vg ids`. These are treated as if they define one big graph. You can (and often need to) pass multiple sub-graphs to `vg kmers`, `vg ids`, and `vg index`.

## Indexing

Now that the `.vg` files contain a single graph with a coherent node id system, we can convert them into a single database that contains both the graph itself and kmers of the graph. You will need about 90G of disk for this index, so make sure you have sufficient disk space. If not, you can always test with a single chromosome.

```bash
vg index -s -k 27 -e 7 -d wg.index.k27e11 -t 30 -p $(for i in $(seq 1 22; echo X; echo Y); do echo $i.vg; done)
```

This should take about 36 hours, but is obviously hugely dependent on your system setup. Performance is currently bound by a sorting step at the end of the process--- we're putting things into a big sorted string table, with keys that related to identities in the graph, such as nodes, edges, paths, and kmers.

## Alignment

With the index created, I can map reads against it index. In this case I'm using paired-end mapping based off of an interleaved fastq file. An easy way to generate one is to use `samtools sort -n` on an existing SAM/BAM/CRAM file, and then stream it into an interleaved fastq format with `samtools bam2fq`. Using 

```bash
samtools sort -@ 16 -n aln.cram -o x | samtools view -CT ~/graphs/hs37d5.fa - >aln.rnsrt.cram
samtools bam2fq aln.rnsrt.cram | vg map -if - -d /mnt/tmpfs/wg.k27e7 -t 16 -GFX 1.8 >aln.gam
```

You can obviously use as many threads as you want here. Better performance/core comes at lower levels of parallelism, but you get overall higher throughput at higher counts. I've tested up to 32 threads, which is sufficient to align a deep 150x2 X10 data set in about 50 hours _provided I have cached the index in RAM_ (see below, under "performance").

## Surjection

As nothing is yet set up to call variants directly on `vg` graphs, the output can be [surjected](https://en.wikipedia.org/wiki/Surjective_function) back into the reference space for downstream processing. This process is basically a local remapping of the reads to only the reference path.

```bash
(seq 22; echo X; echo Y) >GRCh37.path_names
vg surject -d wg.k27e7 -i GRCh37.path_names -t 8 -b aln.gam >aln.surj.bam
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

## Performance

### Putting the database in system cache (preferred)

To get the best performance out of the index, it should be on low-latency storage, such as an SSD. If you don't have an SSD, it will still work. In tests, working from networked storage results in 10x worse alignment performance. If you are running a version 3.\* linux kernel, you should be able to cache the database in memory by simply running:

```bash
cat wg.k27e7/* >/dev/null
```
This will touch the pages of the database files into memory, making access dramatically faster.

You can also use the tool [vmtouch](https://github.com/hoytech/vmtouch) to touch the files into system cache. This may take less time than `cat`ting the files to `/dev/null`, but should have the same effect:

```bash
vmtouch -t -m 1000000000 wg.k27e7/
```

### Using a tmpfs

If using a 2.6 series kernel, differences in caching behavior may require a different solution. You can make a [tmpfs](https://en.wikipedia.org/wiki/Tmpfs) big enough to hold the graph index (so about 100G should be fine for this tutorial) and then copy your index (`cp -r wg.k27e7 /mnt/tmpfs`) into it. Now, you'll just need to refer to the directory in the tmpfs after `-d` for commands that use the index, and you should see a huge improvement in performance.