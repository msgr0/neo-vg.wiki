**N.B.**: This guide won't work for a large whole genomes (like human), but peruse it before heading to [[working-with-a-whole-genome-variation-graph]].


            ## Check out all the cool things vg can do!
            ./bin/nvg

            ## see detailed usage instructions for
            ## any command by typing its name w/ no arguments
            ./bin/nvg construct
            
            ## Construct - take a reference genome and a VCF and build a graph
            ## VCF must be bgzip'ed and tabix-indexed
            ./bin/nvg construct -r reference.fa -v variants.vcf.gz > graph.vg

            ## Maybe you want to see what it looks like?
            ## Better have graphtools installed though.
            ./bin/nvg view -d graph.vg | dot -Tpdf -o graph.pdf

            ## Want to map reads? We need two kinds of index first
            ./bin/nvg index -x graph.xg -g graph.gcsa -k 11 graph.vg

            ## Ok, now that we have graph.xg and graph.gcsa we can map some reads.
            ## for single end reads:
            ./bin/nvg map -x graph.xg -g graph.gcsa -f se_reads.fq > se_reads.gam

            ## For paired-end reads, put your forward reads first and just
            ## use a second -f for your reverse reads
            ./bin/nvg map -x graph.xg -g graph.gcsa -f pe_reads_1.fq -f pe_reads_2.fq > pe_reads.gam

            ## Want to call some variants in those reads? Try nvg pack and nvg call.
            ./bin/nvg pack -x graph.xg -g pe_reads.gam -o pe_reads.pack
            ./bin/nvg call graph.xg -k pe_reads.pack > calls.vcf
