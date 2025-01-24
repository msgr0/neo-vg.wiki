This tutorial supplements ["Transcriptomic analyses"](https://github.com/vgteam/vg/wiki/Transcriptomic-analyses) by providing complete steps for long-read RNA-seq (e.g. [Kinnex](https://www.pacb.com/technology/kinnex/)) quantification with a pan-transcriptome made from a `.gbz` pangenome.

All example files here are assumed to be in the working directory. Input files provided by the user are called `graph.gbz`, `annotations.ref.gff3`, and `reads.fastq`.

## Installation

Install `vg` following its [README](https://github.com/vgteam/vg/blob/master/README.md). Version 1.63.0 or later is required for long-read mapping. Also install `rpvg` following its [README](https://github.com/jonassibbesen/rpvg/blob/master/README.md).

## Pan-transcriptome creation

A spliced pangenome simply adds splice junction edges between exons and thus is reference-based. By contrast, for a pan-transcriptome, splice junctions are projected onto the non-reference haplotypes. Thus, a pan-transcriptome has paths for all haplotype transcripts.

Some considerations for the annotation file:

* Chromosome names in the annotations must match the pangenome’s reference haplotype’s contigs. Check the graph’s chromosome names with `vg paths --list --reference-paths -x graph.gbz`. Some paths in the graph might have modified [PanSN](https://github.com/pangenome/PanSN-spec) (`sample#haplotype#contig#offset`) names; it’s OK if the graph has names with offsets and the annotations don’t..  
* Choose `--transcript-tag` to be the tag that connects exons to their parent transcript. Make sure it distinguishes between chrX/Y annotations for **pseudoautosomal** genes.
* Annotations must correspond to the correct reference genome. For example, [CHM13’s first version](https://doi.org/10.1126/science.abj6987) lacked a Y chromosome, and graphs built from it often use GRCh38’s Y, so the chrY genes in a [CHM13 v2 annotation file](https://s3-us-west-2.amazonaws.com/human-pangenomics/T2T/CHM13/assemblies/annotation/chm13v2.0_RefSeq_Liftoff_v5.2.gff3.gz) may need to be swapped out for [GRCh38’s chrY annotations](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/).

The [“Construction” section of the "Transcriptomic analyses"](https://github.com/vgteam/vg/wiki/Transcriptomic-analyses#construction-1) has an alternative more efficient three-step process for pan-transcriptome creation. This [process needs a VCF file](https://github.com/vgteam/vg/wiki/VG-GBWT-Subcommand#construction-from-phased-vcf-files) (which is used for GBWT creation). It cannot be used when starting from a `.gbz` pangenome, which [already includes a GBWT](https://github.com/vgteam/vg/wiki/File-Types).

**Graph creation requires large amounts of time and memory**. With a [HPRC v1.1 pangenome](https://www.nature.com/articles/s41586-023-05896-x) (90 haplotypes, 3.4G GBZ), 10k valid transcripts on CHM13, and 16 cores, it takes two hours and 140GB even without projection. With projection it was still running after a week. With pre-made annotations for other haplotypes (without projection), and a total of 13 million transcripts, it took two hours and 230GB.

### Using projection (only reference annotations)

If annotations are only available for the reference haplotype, they can be projected onto the pangenome’s other haplotypes via the `--proj-embed-paths` option:

```
vg rna --progress --proj-embed-paths --gbz-format graph.gbz \
    --transcripts annotations.ref.gff3 --transcript-tag Parent \
    --write-info info.tsv --write-gbwt transcripts.gbwt > pantran.pg
```

### Without projection (annotations for all haplotypes)

If annotations are available for all haplotypes, such as for [HPRC v1.1](https://projects.ensembl.org/hprc/), simply use multiple `--transcripts/-n` options. **All annotation files must have the same `--transcript-tag`.** [Disable projection](https://github.com/vgteam/vg/issues/4411#issuecomment-2379722984) via `--use-hap-ref`. This option is significantly more efficient.

```
vg rna --progress --use-hap-ref --gbz-format graph.gbz \
    --transcripts annotations.ref.gff3 --transcript-tag Parent \
    -n annotations.sample1.gff3 -n annotations.sample2.gff3 \
    # ...more sample annotations...
    --write-info info.tsv --write-gbwt transcripts.gbwt > pantran.pg
```

## Read alignment

`vg giraffe` requires a lot of indexes, which it can make for itself. Creating indexes in a step separate from read alignment has the major advantage of breaking up the job into self-contained pieces. To do this, use the `--discard` option, which prevents alignment output, but still creates indexes. This example uses a read file shipped with `vg` to create the indexes.

```
# Build .gbz from .gbwt and .pg
vg gbwt -x pantran.pg --gbz-format -g pantran.gbz transcripts.gbwt
# Build indexes# Use preset "-b hifi" for Kinnex
vg autoindex --workflow lr-giraffe --prefix pantran --gbz giraffe --progress -b hifi --gbz-name pantran.gbz \
    --fastq-in vg/test/reads/x.match.fq --discard
vg giraffe --progress -b hifi --gbz-name pantran.gbz \
    --fastq-in reads.fastq --mapq-score-scale 0.01 > giraffe.gam
```

The resulting alignments may be QC’ed by `vg stats -a giraffe.gam`. Note the `--mapq-score-scale 0.01` option. Long reads’ scores are penalized by `vg giraffe`’s mapping quality logic using this scaling factor, which must be set to bring the alignment scores down to an appropriate range for the mapping quality heuristics. The value used here empirically moves the median MAPQ of Kinnex reads from \~10 to 60\.

## Transcript quantification

The GAMs produced by `vg giraffe` have [metadata incompatible with rpvg](https://github.com/jonassibbesen/rpvg/pull/66). **Either use the linked PR, or remove metadata** with `vg convert --gam-to-gaf` and `--gaf-to-gam`.

This step requires a GBWT with transcripts; use the one from `vg rna`. Additionally, as the `vg giraffe -b hifi` command did not use quality-adjusted scores, use `--score-not-qual`.

```
# rpvg requires .xg, not the .pg or .gbz from previous steps
vg convert --xg-out pantran.pg > pantran.xg
# Sanitize the GAM
vg convert --gam-to-gaf giraffe.gam > giraffe.gaf
vg convert --gaf-to-gam giraffe.gaf > giraffe.gaf.gam

rpvg --long-reads --score-not-qual --single-path \
    -a giraffe.gaf.gam -g pantran.xg -p transcripts.gbwt \
    --path-info info.tsv -i haplotype-transcripts -o quantification
```

