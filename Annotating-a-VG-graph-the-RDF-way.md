One approach to annotation genomic variant graphs, is to annotate nodes in the graph using the RDF serialization.
If you look at the RDF approach to serializing the VG one could even say that each path is an annotation. 
A thought that can be extended in practice.


assume a graph where there are three nodes on the reference genome.

```
(aac)->(a)->(tag)
```
```turtle
path:reference a gcr:chromsome . #path could be for example a gcr38 chromosome.

step:x_plus_1 vg:path path:reference ;
              vg:node node:x_plus_1 ;
              vg:step step:x_plus_1 .
step:x_plus_2 vg:path path:reference ;
              vg:node node:x_plus_2 ;
step:x_plus_3 vg:path path:reference ;
              vg:node node:x_plus_3 .
```

We then have 2 variants making 3 alleles.

```
      >(t)\
     /      \
(aac)->(a)->(tag)
      \     / 
       >(c)/
```

