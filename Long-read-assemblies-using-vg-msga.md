## long read assembly

`vg` can be use to combine long sequences into a single graph. A typical use case would be where we want to make a graph from homologous chromosomes or sequences assembled into finished sequences. We can then use functions provided by `vg` to construct a graph from these sequences. The process is the fundamental one in `vg`; we align, edit, and index the developing graph repeatedly to build out an assembly. We can execute these operations using `vg msga`.

We start with a graph, either read as input or generated from the first sequence we want to use in the assembly.

1. From there, we progressively build out the assembly by adding a single long read at a time using the banded alignment functionality provided by the `vg::Mapper`.
2. After each alignment is made, we edit the graph to include it using `vg::VG::edit()`,
3. cut the nodes so they are under a maximum length (say 32 or 64 bases),
4. ensure the editing process produces a valid graph and the sequence we've aligned was correctly embedded in the graph,
5. rebuild the XG and GCSA2 indexes, and continue the process with the next sequence.

## example

Using the [HGVM pilot regions](http://hgwdev.sdsc.edu/~anovak/hgvm/), we can make an assembly of the GRCh38 alternate haplotypes for the MHC.

```bash
wget http://hgwdev.sdsc.edu/~anovak/hgvm/hgvm.tar.gz
tar xzvf hgvm.tar.gz
cd hgvm/MHC
cat ref.fa G*fa >MHC.fa
```

Now, you will need a large-RAM machine. At least 20G should be safe, but 16G may work.

Unfortunately, MSGA is sensitive to parameters, and they are not easy to dynamically determine. I have also not set the most sensible default parameters for generating assemblies from very long sequences. So, as of e2e92c2f, here is how I've been able to make a graph from the MHC region in reasonable time:

```bash
vg msga -f MHC.fa \ # use MHC.fa as our input
    -b ref \        # the >ref sequence is our basis
    -B 128 \        # align 128-mer bands of the sequences
    -K 16 \         # use 16-mers as the basis for our indexing
    -X 2 \          # double twice in GCSA2, generating 128-mers
    -E 4 \          # remove edges from the graph that would allow us to cross 4 bifurcations in 16bp
    -G -S 0.95 \    # greedily accept alignments when they match at 95% of our maximum alignment score
    -H 5 \          # ignore MEMs which have more than 5 hits
    -D \            # basic debugging output, describing progression through the process
    >MHC.vg         # write the output to MHC.vg
```

This takes about 1.5 hours on my system, and makes a graph that's 24M and includes about 10.6M of sequence:

```bash
vg stats -lz MHC.vg
#nodes   723122  
#edges   908825  
#length  10619171
```

I can also tell that much of the graph is in strongly connected (cyclic) components:

```bash
vg stats -c MHC.vg | wc -l
# many fewer components than nodes
```

I'm exploring other assemblies in the project now. I find that decreasing the kmer size used by the GCSA indexing can really speed things up. For instance:

```bash
vg msga -f MHC.fa -b ref -B 128 -K 11 -X 2 -E 3 -D -G -S 0.95 -H 5 -D >MHC.vg
```