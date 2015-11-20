# Mini-introduction to RDF

[RDF](http://www.w3.org/RDF/) is a collection of standards that are used to represent information in graph forms. There are a multitude of byte wise serializations e.g. [RDF/XML](http://www.w3.org/TR/2014/REC-rdf-syntax-grammar-20140225/), [JSON-LD](http://json-ld.org/), [Turtle](http://www.w3.org/TR/turtle/), [HDT](http://www.rdfhdt.org/), as well as a standardized graph query language called [SPARQL](http://www.w3.org/TR/sparql11-query/).

RDF talks about resources (assume a webpage) and literals (numbers, strings, booleans, datetimes etc..).
It links resources together in 3's using a subject, predicate, object syntax called a triple.
In a sound datamodel triples read like simple sentences. These sentences/triples in aggregate are used to describe your information in an explicit (if tedious) manner).

For example take the following sentence.
```
Jerven loves his wife.
```
This can be translated into RDF in the turtle syntax.

```turtle
<https://www.linkedin.com/in/jervenbolleman> <http://dictionary.reference.com/browse/love> _:1 .
```
Like good English one finishes a triple with a dot.
or using abbreviations called prefix. Which like in a good paper you define before first use.
```turtle
prefix linkedin:<https://www.linkedin.com/in/>
prefix dictionary:<http://dictionary.reference.com/browse/love> 

linkedin:jervenbolleman dictionary:love _:1 .
```

Whats that ```_:1``` thingy:
```_:1``` is what we in the semanticweb world call a blank node. Think of them as temporary identifiers, that can be resolved into permanent ones the moment that you have more information (my wife is internet shy ;) )
They are horribly annoying, but sometimes super useful. They show up a lot in examples and complaints about semtech being difficult, but are relatively rare in large databases (but it keeps the philosophical computer science academics busy enough...)

The triples end up describing a DAG (Directed Acyclic Graph).
```turtle
linkedin:jervenbolleman dictionary:love _:1 .
_:1 dictionary:love <http://en.christinesrecipes.com/2011/06/pandan-chiffon-cake.html> .
```
This is a graph that has 3 nodes, my wife, me and a type of cake. And one predicate/relation linking those nodes. In RDF predicate/relations are nodes just like a start (subject) or end (object) of a vertex, that can have their own further information added.

So in a classical graph drawing it looks like this
![Linear digraph showing love relationships ;)](https://chart.googleapis.com/chart?chl=digraph+example+%7B%0D%0A+++++jerven%3A%5Btype%3Dp%5D%0D%0A+++++wife%3A%5Btype%3Dp%5D%0D%0A+++++jerven-%3Ewife%5Blabel%3Dlove%5D%0D%0A++++wife-%3Epandan%5Blabel%3Dlove%5D%0D%0A++++pandan%3A%5Btype%3Dc%5D%0D%0A+%7D%0D%0A++++++++&cht=gv)

# VG as RDF

VG seems to have two major parts, nodes and paths. Nodes make the total Variant Graph, while paths connecting Nodes are required to regenerate linear genomes that we know and love from the 90's ;)

The examples below depend on http://github.com/ekg/vg/issues/109 for resolution.

## Nodes

The same concepts can also be used for VG nodes.
```
node:1 a vg:Node . # a is short for rdf:type which is short for <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>
node:1 rdf:value "g" .

node:2 a vg:Node ; # a semi-colon means repeat a subject on the next line.
        rdf:value "a" .
```
here all we are saying is that we have a node number 1, that has a nucleotide "a" associated with it.

## Paths

a path consists out of number of steps linking nodes together in a fixed observed order.

```turtle
path:GHCR38.p2/Chr11 a vg:Path ;
      rdfs:comment "This path represents the linear reference sequence GRCh38.p2 of Human chromosome 11" .    

step:44067802 a vg:Step ;
       vg:node node:1 ;
       vg:path path:GHCR38.p2/Chr11 ;
       vg:step 1 .

step:44067803 a vg:Step ;
       vg:node node:2 ;
       vg:path path:GHCR38.p2/Chr11 ;
       vg:step 2 .
```
etc...

![As an image this looks like ](https://chart.googleapis.com/chart?chl=digraph+example%7B%0D%0A%0D%0A++++path%5Btype%3Dpath%2Cshape%3Dbox%2Clabel%3D%22path%3AGHCR38.p2%2FChr11%22%5D%0D%0A++++node1%5Btype%3D%22node%22%5D%0D%0A++++node2%5Btype%3D%22node%22%5D%0D%0A++++step1%5Bshape%3Doctagon%2Clabel%3D%22step%3A44067802%22%5D%0D%0A++++step2%5Bshape%3Doctagon%2Clabel%3D%22step%3A44067803%22%5D%0D%0A++++seq1%5Bshape%3Dplaintext%2Clabel%3D%22%27g%27%22%5D%0D%0A++++seq2%5Bshape%3Dplaintext%2Clabel%3D%22%27a%27%22%5D%0D%0A++++order1%5Bshape%3Dplaintext%2Clabel%3D%221%22%2Cconstraint%3Dfalse%5D%0D%0A++++order2%5Bshape%3Dplaintext%2Clabel%3D%222%22%2Cconstraint%3Dfalse%5D%0D%0A++++path-%3Estep1%5Blabel%3D%22vg%3Apath%22%2Cdir%3Dback%5D%0D%0A++++path-%3Estep2%5Blabel%3D%22vg%3Apath%22%2Cdir%3Dback%5D%0D%0A++++step1-%3Enode1%5Blabel%3D%22vg%3Anode%22%5D%0D%0A++++step2-%3Enode2%5Blabel%3D%22vg%3Anode%22%5D%0D%0A++++step1-%3Eorder1%5Blabel%3D%22vg%3Astep%22%5D%0D%0A++++step2-%3Eorder2%5Blabel%3D%22vg%3Astep%22%5D%0D%0A++++node1-%3Eseq1%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0A++++node2-%3Eseq2%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0A++++node1-%3Enode2%5Blabel%3D%22vg%3Abefore%22%5D%0D%0A%7B+rank%3Dsame%3B++step1+step2+order1+order2+%7D%0D%0A%7B+rank%3Dsame%3B++node1+node2+%7D%0D%0A+%7D&cht=gv)

## Querying variation graphs

One of the many questions that will be asked is reconstructing a linear sequence.
The following sparql example query will rebuild a "sequence string" for each path by grouping the 
steps with a sequence fragment into an ordered concatenation giving one long "sequence string" as output.

```sparql
PREFIX vg:<http://ekg.github.io/whatever/TO BE DETERMINED> 
PREFIX rdf:<ttp://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT 
  ?path (group_concat(?sequence; separator='') as ?pathSeq)
WHERE {?step vg:path ?path; 
             vg:node ?node ;
             vg:step ?order.
       ?node rdf:value ?sequence} 
GROUP BY ?path 
ORDER BY ?order"
```

Using the example data from above this will generate the following output (as it is a select query you get back tab delimited data or in XML or JSON format as you want)

```
path                   pathSeq
path:GHCR38.p2/Chr11   "ga"
```

Finding a nodes near a specific position in a path is also possible.
For ease of reading the query (and probably performance we add an integer denoting the start of the step along the linear sequence)
The following example asks for any node that is near the positions 44067802 to 44067820 of the path:GHCR38.p2/Chr11. This uses only standard SPARQL functionality.
```sparql
PREFIX vg:<http://ekg.github.io/whatever/TO BE DETERMINED> 
PREFIX rdf:<ttp://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT 
  ?nearNode ?sequence
WHERE {
      ?step vg:path path:GHCR38.p2/Chr11; 
             vg:node ?node ;
             vg:position ?position ; #The offset from the start of the path.
             vg:step ?order.
       ?node rdf:value ?sequence .
       FILTER(?position > 44067802 && ?position < 44067820)
       ?node vg:before|^vg:before ?nearNode . #ask for before or the inverse of before aka after
 }
```
There are different ways of asking this query and some of the sparql extensions for graph algorithms can really help here. 


# Prefixes and identifiers of nodes

The examples above use ```step:1``` and ```vg:step``` etc... like in the earlier turtle examples these are prefixes. However, they are undefined, which is not allowed (per standard, for convenience many sparql databases allow you to set default well known prefixes). This is because the real resolution of these depends on https://github.com/ekg/vg/issues/112.

As you might have noticed all node identifiers consist out of well formed URLs. In the pure sense that means for each node in a VG there should be a web page. This is not a hard requirement, but is very useful.

These URLs ensure that one can get more context about a node and also avoids most common identifier clashes. Enabling people to merge and link graphs on demand into one data store or file.

# Integration other datasources/annotating nodes

This shows a small variant graph showing an extract from http://www.ncbi.nlm.nih.gov/SNP/snp_ref.cgi?type=rs&rs=33952257 and http://www.uniprot.org/uniprot/Q96QU6#VAR_048227.
 ![VG showing a variant from dbsnp which affects a gene product as annotated in UniProt](https://chart.googleapis.com/chart?chl=digraph+example%7B%0D%0Asubgraph+vg+%7B%0D%0Apath%5Btype%3Dpath%2Cshape%3Dbox%2Clabel%3D%22path%3AGHCR38.p2%2FChr11%22%5D%0D%0Anode1%5Btype%3D%22node%22%2Clabel%3D%22GHCR38.p2%2FChr11%3A44067802%22%5D%0D%0Anode2%5Btype%3D%22node%22%2Clabel%3D%22GHCR38.p2%2FChr11%3A44067803%22%5D+%0D%0Anode3%5Btype%3D%22node%22%2Clabel%3D%22dbsnp%3Ars33952257%22%5D%0D%0Astep1%5Bshape%3Doctagon%2Clabel%3D%22step%3A44067802%22%5D%0D%0Astep2%5Bshape%3Doctagon%2Clabel%3D%22step%3A44067803%22%5D%0D%0Aseq1%5Bshape%3Dplaintext%2Clabel%3D%22%27g%27%22%5D%0D%0Aseq2%5Bshape%3Dplaintext%2Clabel%3D%22%27a%27%22%5D%0D%0Aseq3%5Bshape%3Dplaintext%2Clabel%3D%22%27g%27%22%5D%0D%0Aorder1%5Bshape%3Dplaintext%2Clabel%3D%221%22%2Cconstraint%3Dfalse%5D%0D%0Aorder2%5Bshape%3Dplaintext%2Clabel%3D%222%22%2Cconstraint%3Dfalse%5D%0D%0Apath-%3Estep1%5Blabel%3D%22vg%3Apath%22%2Cdir%3Dback%5D%0D%0Apath-%3Estep2%5Blabel%3D%22vg%3Apath%22%2Cdir%3Dback%5D%0D%0Astep1-%3Enode1%5Blabel%3D%22vg%3Anode%22%5D%0D%0Astep2-%3Enode2%5Blabel%3D%22vg%3Anode%22%5D%0D%0Astep1-%3Eorder1%5Blabel%3D%22vg%3Astep%22%5D%0D%0Astep2-%3Eorder2%5Blabel%3D%22vg%3Astep%22%5D%0D%0Anode1-%3Eseq1%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0Anode2-%3Eseq2%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0Anode3-%3Eseq3%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0Anode1-%3Enode2%5Blabel%3D%22vg%3Abefore%22%5D%0D%0Anode3-%3Enode2%5Blabel%3D%22vg%3Abefore%22%5D%0D%0Anode3-%3Enode1%5Blabel%3D%22variant+of%22%2Cstyle%3D%22dotted%22%2Ccolor%3D%22blue%22%5D%0D%0A%7D%0D%0Asubgraph+uniprot+%7B%0D%0Aannotation%5Blabel%3D%22annotation%3AVAR_048227%22%5D%0D%0Aannotation-%3ENatural_Variant_Annotation%5Blabel%3D%22rdf%3Atype%22%5D%0D%0ANatural_Variant_Annotation%5Blabel%3D%22Natural_Variant_Annotation%22%5D%0D%0Aannotation-%3Enode3%5Blabel%3D%22rdfs%3AseeAlso%22%5D%0D%0Aannotation-%3EN%5Blabel%3D%22up%3Asubstitution%22%5D%0D%0AN%5Bshape%3D%22plaintext%22%5D%0D%0A%7D%0D%0A%7D&cht=gv)


Showing that in an RDF representation one can combine data from very disparate sources, in this case genomic and proteomic information that has been mapped via dbSNP identifiers.

# Storage in existing RDF/SPARQL/GRAPH databases

Advantages of RDF is that it has a number of interesting serialisations but one information domain.
Databases that should be very interesting for VG graphs are for example.
* [Virtuoso](github.com/openlink/virtuoso-opensource) a columnar relational+rdf database (GPL+Commercial)
* [Oracle 12C Semnet](https://docs.oracle.com/database/121/RDFRM/toc.htm) all of Oracle including data guard, inmemory and labeled security, suitable for clinical settings.
* [BlazeGraph](https://www.blazegraph.com/product/gpu-accelerated/) GPU accelerated, clustered graph database (GPL+Commercial)
* [urika](http://www.yarcdata.com/) super computer based tech for extreme in memory graph sizes.

There are also concepts like [linked data fragments](http://linkeddatafragments.org/) a pure REST solution. Allowing client side access to complicated data (especially interesting to merge on demand some of the small data).

There is also the [R2RML standard](http://www.w3.org/TR/r2rml/) that has multiple implementations and allows one pretend a relational database is a SPARQL database.

# Named graphs

While we talk a lot about triples, the RDF world also has quads. These are triples with a fourth URL/Resource associated, which group triples into sets. This is useful for provenance, data management, security, query selectively etc...

For example on can put all nodes in the reference assembly in a named graph that reflects that fact, then put the nodes introduced by 1000Genomes UK into another named graph etc... This makes it easy to query your combined VG in different subsets from source.


# Custom DNA/Bioinformatics functions
SPARQL comes with a small set of functions, mostly from XPATH and XML world. But all production stores allow one to add custom domain specific functions for agregates and in filters.

e.g.
```sparql
SELECT ?reversecomplement
WHERE
   ?node rdf:value ?dnasequence .
   BIND(bio:reverseComplement(?dnasequence) AS ?reversecomplement)
```
This means that all these existing databases can be extended for most common bioinformatics query needs.


# What about file size??

There are extremely verbose RDF formats. For example the n-quads format is just fat. With genomics we are already having issues with file storage so n-quads is not a good format there.
However there are serialisations such as [RDF/Thrift](http://afs.github.io/rdf-thrift/) and HDT that are more condensed. 
There is also the possibilty of running SPARQL queries against existing datasources. For example the proof of concept code at [https://github.com/JervenBolleman/sparql-vcf] shows that one can query VCF files with SPARQL using translation on demand.
Such approaches could also be build into VG view.
Which means that the RDF solution does not need to take more space than a custom solution. While I admit an off the shelf RDF solution probably will be more verbose than a tightly packed binary data-structure.

In the first experiments the gzipped RDF/Turtle files are 20% larger than the VG files. This can be improved upon by reducing unneeded white-space as well as grouping related concepts closer to each other.



