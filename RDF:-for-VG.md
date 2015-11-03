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

```
<https://www.linkedin.com/in/jervenbolleman> <http://dictionary.reference.com/browse/love> _:1
# or using abreviations called prefix
prefix linkedin:<https://www.linkedin.com/in/>
prefix dictionary:<http://dictionary.reference.com/browse/love>

linkedin:jervenbolleman dictionary:love _:1
```

Whats that _:1 thingy
```
linkedin:jervenbolleman dictionary:love _:1 ???
```

_:1 is what we in the semanticweb world call a blank node. Think of them as temporary identifiers, that can be resolved into permanent ones the moment that you have more information (my wife is internet shy ;) )
They are horribly annoying, but sometimes super useful. For now forget that they exist :) 

The triples end up describing a DAG (Directed Acyclic Graph).
```
linkedin:jervenbolleman dictionary:love _:1 .
_:1 dictionary:love <http://en.christinesrecipes.com/2011/06/pandan-chiffon-cake.html> .
```
This is a graph that has 3 nodes, my wife, me and a type of cake. And one predicate/relation linking those nodes. In RDF predicate/relations are nodes just like a start (subject) or end (object) of a vertex, that can have their own further information added.

# VG as RDF.

VG seems to have two major parts, nodes and paths. Nodes make the total Variant Graph, while paths connecting Nodes are required to regenerate linear genomes that we know and love from the 90's.

## Nodes

The same concepts can also be used for VG nodes.
```
node:1 a vg:Node . # a is short for rdf:type which is short for <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>
node:1 vg:sequence "actg" .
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

# Integration other datasources/annotating nodes.

