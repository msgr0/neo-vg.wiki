## Background
Structural variants are large-scale changes (commonly defined as >50bp) changes in the genomic sequence. Variation graphs are well-suited for encoding, visualizing and genotyping SVs.

Genotyping SVs at scale currently requires [toil-vg](https://github.com/vgteam/toil-vg), which has [an example in its wiki](https://github.com/vgteam/toil-vg/wiki/Genotyping-Structural-Variants).

## Construct an SV graph
SVs can be encoded in a variation graph in the same manner as any other type of variant.  Large insertions and deletions can likewise be encoded in VCF in the same way as smaller variants, by specifying the relevant sequences in the REF and ALT fields.  The VCF format also contains support for "symbolic alleles" for SVs.  Of these, `vg construct` supports `<INS>, <DEL>` and `<INV>`.

Graphs with symbolic alleles can be constructed with `vg construct -S`:  
```
vg construct -f -S -I insertions.fa -a -r ref.fasta -v vars.vcf.gz > graph.vg
```
This method requires a fasta and a bgziped + tabixed VCF file. `insertions.fa` is a FASTA file containing the sequences of insertions from the VCF (i.e. the allele fields in the VCF match the FASTA identifiers of the relevant sequence).

*Symbolic SV support is very sensitive to a variety of VCF INFO fields and, in part due to the looseness of the specification, often doesn't work on a given VCF. It is therefore recommended to just convert symbolic VCFs to explicit VCFs before construction, when possible, to avoid these pitfalls.*

*Note*: The `-f` and `-a` options are important whether or not `-S` is needed.

SVAHA(https://github.com/edawson/lasso.git) is another method for constructing SV graphs (including SNPs) in the GFA format. It takes as its arguments a plain-text VCF and a fasta file:  
```          
svaha -r ref.fa -v vars.vcf > graph.vg
```

**NB:** If you want to use a svaha graph in vg, you'll need to include the `-m 128` flag in your construction to limit node size to 128 (or at least <1024) base pairs. 

**We recommend you use vg construct currently for structural variation calling.** 

## SV Genotyping with vg call

The first step is to compute read supports with `vg augment --recall`:
```
vg augment graph.vg mapped.gam -a pileup -S aug.support -Z aug.trans --recall > aug.vg 
```
The VCF (that was used to construct the graph with `vg construct -a`) can then be genotyped from the GAM as follows
```
vg call aug.vg -s aug.support -z aug.trans -f vars.vcf.gz -u -G 3 -n 0 -S <SAMPLE> -r <CHROM> > genotypes.vcf
```
If an insertion fasta file was needed to `construct` with `-I`, it must be passed to `call` with `-Z`.

## SV Genotyping with vg genotype

**Note**: The `vg call` method above as been better validated.

You'll need a RocksDB GAM index to determine to which nodes in the graph a read mas. The command you'll need to run to generate this is:

```
vg index -d mapped.gam.index -N mapped.gam
```

This will create an index (which looks like a directory) called mapped.gam.index.

VG genotype will produce SV calls if variants are labeled as alt_paths in the graph with the `-a` flag passed to construct. (`-I <insertions.fa>` can be passed below if it was used in `construct`)

```
vg genotype -V vars.vcf.gz -v graph.vg alns.gam.index > calls.vcf
```

