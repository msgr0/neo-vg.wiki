# Mini-introduction to RDF

[RDF](http://www.w3.org/RDF/) is a collection of standards that are used to represent information in graph forms. There are a multitude of byte wise serializations e.g. [RDF/XML](http://www.w3.org/TR/2014/REC-rdf-syntax-grammar-20140225/), [JSON-LD](http://json-ld.org/), [Turtle](http://www.w3.org/TR/turtle/), [HDT](http://www.rdfhdt.org/), as well as a standardized graph query language called [SPARQL](http://www.w3.org/TR/sparql11-query/).

RDF talks about resources (assume a webpage) and literals (numbers, strings, booleans, datetimes etc..).
It links resources together in 3's using a subject, predicate, object syntax called a triple.
In a sound datamodel triples read like simple sentences. These sentences/triples in aggregate are used to describe your information in an explicit (if tedious) manner).

For example take the following sentence.
```
Jerven loves his wife.
```
This can be translated into RDF 

```turtle
<https://www.linkedin.com/in/jervenbolleman> <http://dictionary.reference.com/browse/love> _:1
# or using abreviations called prefix
prefix linkedin:<https://www.linkedin.com/in/>
prefix dictionary:<http://dictionary.reference.com/browse/love>

linkedin:jervenbolleman dictionary:love _:1
```

Whats that _:1 thingy
```turtle
linkedin:jervenbolleman dictionary:love _:1 ???
```

_:1 is what we in the semanticweb world call a blank node. Think of them as temporary identifiers, that can be resolved into permanent ones the moment that you have more information (my wife is internet shy ;) )
They are horribly annoying, but sometimes super useful. For now forget that they exist :) 

The triples end up describing a DAG (Directed Acyclic Graph).
```turtle
linkedin:jervenbolleman dictionary:love _:1 .
_:1 dictionary:love <http://en.christinesrecipes.com/2011/06/pandan-chiffon-cake.html> .
```
This is a graph that has 3 nodes, my wife, me and a type of cake. And one predicate/relation linking those nodes. In RDF predicate/relations are nodes just like a start (subject) or end (object) of a vertex, that can have their own further information added.

So in a classical graph drawing it looks like this
![Linear digraph showing love relationships ;)](https://chart.googleapis.com/chart?chl=digraph+example+%7B%0D%0A+++++jerven%3A%5Btype%3Dp%5D%0D%0A+++++wife%3A%5Btype%3Dp%5D%0D%0A+++++jerven-%3Ewife%5Blabel%3Dlove%5D%0D%0A++++wife-%3Epandan%5Blabel%3Dlove%5D%0D%0A++++pandan%3A%5Btype%3Dc%5D%0D%0A+%7D%0D%0A++++++++&cht=gv)

# VG as RDF.

VG seems to have two major parts, nodes and paths. Nodes make the total Variant Graph, while paths connecting Nodes are required to regenerate linear genomes that we know and love from the 90's.

## Nodes

The same concepts can also be used for VG nodes.
```
node:1 a vg:Node . # a is short for rdf:type which is short for <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>
node:1 rdf:value "actg" .
```
here all we are saying is that we have a node number 1, that has a sequence "actg" associated with it.

## Paths

a path consists out of number of steps linking nodes together in a fixed observed order.

```turtle
path:GHCR38 vg:rank step:1 , step:2, step:3,step:3 # etc...

step:1 a vg:Step ;
       vg:node node:1 ;
       vg:step 1 .

step:2 a vg:Step ;
       vg:node node:2 ;
       vg:step 2 .
```
etc...

As an image this looks like ![](https://chart.googleapis.com/chart?chl=digraph+example%7B%0D%0A%0D%0A++++path%5Btype%3Dpath%2Cshape%3Dbox%2Clabel%3D%22a+path%22%5D%0D%0A++++node1%5Btype%3D%22node%22%5D%0D%0A++++node2%5Btype%3D%22node%22%5D%0D%0A++++step1%5Bshape%3Doctagon%5D%0D%0A++++step2%5Bshape%3Doctagon%5D%0D%0A++++seq1%5Bshape%3Dplaintext%2Clabel%3D%22%27actg%27%22%5D%0D%0A++++seq2%5Bshape%3Dplaintext%2Clabel%3D%22%27gtca%27%22%5D%0D%0A++++order1%5Bshape%3Dplaintext%2Clabel%3D%221%22%2Cconstraint%3Dfalse%5D%0D%0A++++order2%5Bshape%3Dplaintext%2Clabel%3D%222%22%2Cconstraint%3Dfalse%5D%0D%0A++++path-%3Estep1%5Blabel%3D%22vg%3Arank%22%5D%0D%0A++++path-%3Estep2%5Blabel%3D%22vg%3Arank%22%5D%0D%0A++++step1-%3Enode1%5Blabel%3D%22vg%3Anode%22%5D%0D%0A++++step2-%3Enode2%5Blabel%3D%22vg%3Anode%22%5D%0D%0A++++step1-%3Eorder1%5Blabel%3D%22vg%3Astep%22%5D%0D%0A++++step2-%3Eorder2%5Blabel%3D%22vg%3Astep%22%5D%0D%0A++++node1-%3Eseq1%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0A++++node2-%3Eseq2%5Blabel%3D%22rdf%3Avalue%22%5D%0D%0A++++node1-%3Enode2%5Blabel%3D%22vg%3Abefore%22%5D%0D%0A%7B+rank%3Dsame%3B++step1+step2+order1+order2+%7D%0D%0A%7B+rank%3Dsame%3B++node1+node2+%7D%0D%0A+%7D%0D%0A%0D%0A++++++++&cht=gv)

## Querying variation graphs.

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


# Integration other datasources/annotating nodes.


