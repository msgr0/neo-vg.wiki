## Background
Structural variants are large-scale changes (commonly defined as >50bp) changes in the genomic sequence.

## Construct an SV graph
VG and [svaha](https://github.com/edawson/lasso.git) can both create variation graphs containing structural variants, but are currently restricted to the SVTYPES {INS, INV, DEL}. Graphs can be construct with vg construct:  

          vg construct -f -S -I insertions.fa -a -r ref.fasta -v vars.vcf.gz > graph.vg

This method requires a fasta and a bgziped + tabixed VCF file. `insertions.fa` is a FASTA file containing the sequences of insertions from the VCF (i.e. the allele fields in the VCF match the FASTA identifiers of the relevant sequence).

 **We recommend you use vg construct currently for structural variation calling.** 

SVAHA is a method for constructing SV graphs (including SNPs) in the GFA format. It takes as its arguments a plain-text VCF and a fasta file:  

          svaha -r ref.fa -v vars.vcf > graph.vg

**NB:** If you want to use a svaha graph in vg, you'll need to include the `-m 128` flag in your construction to limit node size to 128 (or at least <1024) base pairs. 

## Map against the graph + tips and tricks
 NB: There are tradeoffs when choosing a correct node size (in bp). Larger nodes require less memory but tend to impair mapping performance, and there is a hard limit below 1024 bp. Smaller nodes take significantly more memory. We suggest a node size of 32 to 128 basepairs to balance these concerns.

Anyway, we'll need an xg index and a gcsa index to map reads to our graph:  

        vg index -x graph.xg -g graph.gcsa -k 11 graph.vg

NB: This will only work on small genomes. I'll move the workflow for large genomes here, but for now it's available in the Whole Genome wiki page.
Once that's done, we'll need to map our reads.  

       vg map -x graph.xg -g graph.gcsa -f reads.fq > mapped.gam

## Generate read indices
You'll need a RocksDB GAM index to determine to which nodes in the graph a read maps. The command you'll need to run to generate this is:

       vg index -d mapped.gam.index -N mapped.gam

This will create an index (which looks like a directory) called mapped.gam.index.

## Call / Type variants

You can quickly type variants in the graph using your input VCF. This process won't call any novel variants, but it should be fast and fool-proof, whereas genotype is still a bit unstable given specific inputs.
        
       vg srpe -S vars.vcf -r ref.fa -I insertion_seqs.fa mapped.gam mapped.gam.index/ graph.vg


You can try running vg genotype or vg call on either of these graphs, though for now we expect only the graph constructed with vg will return variants. VG genotype will produce SV calls if variants are labeled as alt_paths in the graph with the `-a` flag passed to construct.

          vg genotype -C -v graph.vg alns.gam.index > calls.vcf

If you used `vg construct`, you can also try a (very experimental) variant typing feature that returns a list of reads supporting a given variant stored in an alt path:  

          vg srpe -R alns.gam alns.gam.index/ graph.vg

This will return the number of reads supporting each variant in the graph (very quickly). In the future, it will return VCF output.