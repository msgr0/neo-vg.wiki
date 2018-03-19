Some of us would like to have an VG of the Ensembl E.coli bacterial genomes that so that we can see what mapped annotations from Ensembl&UniProt would look like on a VG datamodel.

# Getting started: making a VG from a bunch of E.coli genomes.

```bash
mkdir ecoli
cd ecoli
#k12
ensemblbac33fasta="ftp://ftp.ensemblgenomes.org/pub/bacteria/release-33/fasta/bacteria_9_collection"
wget "$ensemblbac33fasta/escherichia_coli_str_k_12_substr_dh10b/dna/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.dna.chromosome.Chromosome.fa.gz"
#o157
wget "$ensemblbac33fasta/escherichia_coli_o157_h7_str_sakai/dna/Escherichia_coli_o157_h7_str_sakai.ASM886v1.dna.chromosome.Chromosome.fa.gz"

#some downstream tools do not like gzipped files
gunzip Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.dna.chromosome.Chromosome.fa.gz
gunzip Escherichia_coli_o157_h7_str_sakai.ASM886v1.dna.chromosome.Chromosome.fa.gz
```

As the Ensebml fasta is a bit odd we first need to change the header to have the assembly id be the first part of the header.
e.g.
```
>ASM1942v1 C1:Chromosome dna:chromosome chromosome:ASM1942v1:Chromosome:1:4686137:1 REF
```


```bash
vg construct \
  --reference ecoli/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.dna.chromosome.Chromosome.fa \
  -m 1000 \
> ecoli/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.vg
```
We are making a reference graph from the first E.coli genome and limit the node size to 1000.

Then its time to index the E.coli VG which we started with as root path in the vg graph.
```bash 
vg index -x ecoli/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.xg \
  -g ecoli/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.gcsa \
  -k 11 \
  ecoli/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.vg
```


Then its time to align other ecoli genomes to the first one

```bash
vg msga \
  -g ecoli/Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.vg \
  -f ecoli/Escherichia_coli_o157_h7_str_sakai.ASM886v1.dna.chromosome.Chromosome.fa \
> ecoli/k12_and_o157.vg
```

This gives you a vg file with two paths. Quick sanity check is to validate that we have nodes of varying length. e.g.
```bash
for i in $(./vg view -t ../ecoli/k12_and_o157.vg | grep r:value | cut -f 2 -d '"');
do 
  echo ${#i};
done|sort -nu
```

Now the trick is to use the linear chromosomal paths and use them to find which nodes belong to which Ensembl genes. We can either do this using SPARQL update or have a look at the align methods.

# Preparing Ensembl and VG RDF

We get the Ensembl RDF from
```bash
ensembl33bac9="ftp://ftp.ensemblgenomes.org/pub/release-33/bacteria/rdf/bacteria_9_collection"
wget "$ensembl33bac9/escherichia_coli_str_k_12_substr_dh10b/escherichia_coli_str_k_12_substr_dh10b.ttl.gz"
wget "$ensembl33bac9/escherichia_coli_o157_h7_str_sakai/escherichia_coli_o157_h7_str_sakai.ttl.gz"
```

We turn the merged vg into rdf with `vg view`

```
./vg view -t ./ecoli/k12_and_o157.vg > ./ecoli/k12_and_o157.ttl
```
Compress it if you want even if its tiny
```
xz -T 4 ./ecoli/k12_and_o157.ttl
```

Assuming recent virtuoso set up loading assume data is in ${HOME}/ecoli it needs to be an absolute path.

```bash
isql $port $user $pass \ 
    exec="ld_dir('${HOME}/ecoli','k12_and_o157.ttl.xz', 'http://example.org/vg_ecoli')"
isql $port $user $pass \
    exec="ld_dir('${HOME}/ecoli','escherichia_coli_o157_h7_str_sakai.ttl.gz','http://example.org/ensembl_ecoli')"
isql $port $user $pass \
    exec="ld_dir('${HOME}/ecoli','escherichia_coli_str_k_12_substr_dh10b.ttl.gz','http://example.org/ensembl_ecoli')"
isql $port $user $pass \
    exec="rdf_loader_run(log_enable=>2);"
```
#Checking the VG and Ensembl data 

Sanity check the loaded VG data
```sparql
SELECT
  (COUNT(?forward) as ?forward_nodes)
  (COUNT(?reverse) as ?reverse_nodes) 
WHERE {
  {?forward a <http://example.org/vg/Forward>} 
    UNION
  {?reverse a <http://example.org/vg/Reverse>}
}
```

```sparql
SELECT
  DISTINCT ?path
WHERE {
  ?node <http://example.org/vg/path> ?path
}
```

linking up the `faldo:reference` set in Ensembl RDF and the `vg:path`
```sparql
PREFIX vg:<http://example.org/vg/>
PREFIX faldo:<http://biohackathon.org/resource/faldo#>
SELECT 
  DISTINCT ?path  
WHERE {
  ?node vg:path|faldo:reference ?path 
}
```
Gives the chromosomes, plasmids and paths as in the db.

We are now going to insert new triples to state that the path in the vg graph are the same logical thing as the related linear references as known in the Ensembl RDF.

```sparql
PREFIX path:<http://example.org/vg//path/>
INSERT {
  GRAPH<http://example.org/vg_ecoli_edits> 
  {
    path:ASM1942v1 <http://www.w3.org/2002/07/owl#sameAs>  <http://rdf.ebi.ac.uk/resource/ensembl/33/escherichia_coli_str_k_12_substr_dh10b/ASM1942v1/Chromosome> .
    path:ASM886v1 <http://www.w3.org/2002/07/owl#sameAs>  <http://rdf.ebi.ac.uk/resource/ensembl/33/escherichia_coli_o157_h7_str_sakai/ASM886v1/Chromosome>
  }
} 
```

Get the start and end positions of all protein coding genes on the Ecoli sakai chromosome that is a path in our VG graph.

```sparql
PREFIX owl:<http://www.w3.org/2002/07/owl#> 
PREFIX faldo:<http://biohackathon.org/resource/faldo#> 
SELECT 
  ?s ?bp ?ep
WHERE {
 ?s a <http://purl.obolibrary.org/obo/SO_0001217>; 
   faldo:location ?l . 
 ?l faldo:end ?e ; faldo:begin ?b .
 ?e faldo:position ?ep ; faldo:reference ?chromo . 
 ?b faldo:position ?bp ; faldo:reference ?chromo . 
 <http://example.org/vg//path/ASM886v1> owl:sameAs ?chromo 
}
```

#Matching a gene to a set of nodes.

The first gene on the ecoli sakai genome is BAB33424, starting at 190 and ending at 273.
We will be using it in our work.

Lets first turn every step along a path into a region on the path. Mostly, so that we get linear integer begin and end values for each step.

This is a super pain full query for the engine as is. Probably, faster to just script something, but I have other work to do so I will just have a look at it tomorrow.

```sparql
PREFIX vg:<http://example.org/vg/>
PREFIX faldo:<http://biohackathon.org/resource/faldo#> 
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
CONSTRUCT { ?step a faldo:region . 
           ?step faldo:begin ?biri . 
           ?step faldo:end ?eiri .
           ?eiri a faldo:ExactPosition .
           ?biri a faldo:ExactPosition .
           ?beri faldo:position ?begin .
           ?eeri faldo:position ?end .
}
WHERE {
 {
    SELECT ?step (SUM(?bl) as ?begin) ((SUM(?bl)+?v) as ?end) {
    ?stepBefore   vg:node/rdf:value ?valueBefore ;
             vg:path  <http://example.org/vg//path/ASM886v1> ;
             vg:rank ?rankBefore .
    ?step   vg:node/rdf:value ?value ;
           vg:path  <http://example.org/vg//path/ASM886v1> ;
           vg:rank ?rank 
    FILTER (?rankBefore < ?rank)
    BIND(STRLEN(?valueBefore) as ?bl)
    BIND(STRLEN(?value) as ?v)
   }GROUP BY ?step ?v ORDER BY ?step
 }
  BIND(IRI(CONCAT(STR(?step),'#begin')) as ?biri)
  BIND(IRI(CONCAT(STR(?step),'#end')) as ?eiri)
}
```

The faster hack attack is to pipe the following in to a file

```sparql
PREFIX vg:<http://example.org/vg/>
PREFIX faldo:<http://biohackathon.org/resource/faldo#>
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT
  ?step ?rank ?len
WHERE {
  ?step vg:node/rdf:value ?value ; 
        vg:path <http://example.org/vg//path/ASM886v1> ; 
        vg:rank ?rank . 
  BIND(STRLEN(?value) as ?len)
} GROUP BY ?step ?rank ?len 
  ORDER BY ?rank
```

Then do the same for http://example.org/vg//path/ASM1942v1.
e.g. I piped them to ${HOME}/ecoli/ASM1942v1.steps and ${HOME}/ecoli/ASM886v1.steps

Then with some bash magic
```bash
for path in ASM886v1 ASM1942v1 
do
  echo "PREFIX faldo:<http://biohackathon.org/resource/faldo#> ." > $path.steps.ttl; 
  begin=0;
  IFS=' ';
  while read -ra i;
  do 
    length=${i[2]};
    step=${i[0]};
    end=$((begin+length));
    echo "<$step> faldo:begin <${step}_begin> ; a faldo:Region . <${step}_begin> faldo:position $begin ; a faldo:ExactPosition . <$step> faldo:end <${step}_end> . <${step}_end> faldo:position $end ; a faldo:ExactPosition .";
    begin=$end;
  done < ${HOME}/ecoli/$path.steps >> ${HOME}/ecoli/$path.steps.ttl
done
```

Load these into your virtuoso as well

```bash
isql $port $user $pass \
    exec="ld_dir('${HOME}/ecoli','ASM886v1.ttl','//example.org/ensembl_ecoli')"
isql $port $user $pass \
    exec="ld_dir('${HOME}/ecoli','ASM1942v1.ttl','//example.org/ensembl_ecoli')"
isql $port $user $pass \
    exec="rdf_loader_run(log_enable=>2);"
```

Then we can start to find nodes that overlap with protein coding genes.

```sparql
PREFIX  vg:   <http://example.org/vg/>
PREFIX  ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  faldo: <http://biohackathon.org/resource/faldo#>

SELECT  (substr(str(?gene), 39) AS ?geneId) ?geneBegin ?geneEnd ?stepBegin ?stepEnd
WHERE
  { ?gene     a                     <http://purl.obolibrary.org/obo/SO_0001217> ;
              faldo:location        ?genelocation .
    ?genelocation
              faldo:reference       ?chromo .
    ?genelocation faldo:begin/faldo:position ?geneBegin .
    ?genelocation faldo:end/faldo:position ?geneEnd .
    ?path  owl:sameAs  ?chromo .
    ?step  vg:path     ?path .
    ?step faldo:begin/faldo:position ?stepBegin .
    ?step faldo:end/faldo:position ?stepEnd
    FILTER ( ( ( ( ?geneBegin <= ?stepBegin ) && ( ?geneEnd >= ?stepEnd ) ) || 
                ( ( ?geneBegin >= ?stepBegin ) && ( ?geneBegin <= ?stepEnd ) ) ) || 
              ( ( ?geneEnd >= ?stepBegin ) && ( ?geneEnd <= ?stepEnd ) ) )
  }
ORDER BY ?gene ?stepBegin
```

Then we can start to find genes which are in O157, but have not a single node that is in O157


```sparql
PREFIX  vg:   <http://example.org/vg/>
PREFIX  ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  faldo: <http://biohackathon.org/resource/faldo#>

SELECT  (substr(str(?gene), 39) AS ?geneId)
WHERE
  { 
    BIND (<http://rdf.ebi.ac.uk/resource/ensembl/33/escherichia_coli_o157_h7_str_sakai/ASM886v1/Chromosome> AS ?chromo)
    ?gene     a                     <http://purl.obolibrary.org/obo/SO_0001217> ;
              faldo:location        ?genelocation .
    ?genelocation
              faldo:reference       ?chromo .
    ?genelocation faldo:begin/faldo:position ?geneBegin .
    ?genelocation faldo:end/faldo:position ?geneEnd .
    ?path  owl:sameAs  ?chromo .
    ?step  vg:path     ?path .
    ?step  vg:node ?node .
    FILTER (NOT EXISTS{?step2 vg:node ?node . ?step2 vg:path/owl:sameAs <http://rdf.ebi.ac.uk/resource/ensembl/33/escherichia_coli_str_k_12_substr_dh10b/ASM1942v1/Chromosome> } 
  }
ORDER BY ?gene
```


## Getting Ensembl gene's into 

Get BED file from [Ensembl Genomes (click export button)](http://bacteria.ensembl.org/Escherichia_coli_str_k_12_substr_dh10b/Location/Overview?r=Chromosome:1283257-1283991)

Then the BED file first column needs to correspond with your VG paths, you can check the paths in your vg file with this command

```bash
vg paths -L k12_and_o157.vg 
```
We then use the VG annotate command to make a new file in VG speak a "GAM file".

```bash
vg annotate -p -x k12_and_o157.xg -b Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.bed.fixed
```
This is merged back into a new vg file using the command `vg mod`

```
vg mod -i Escherichia_coli_str_k_12_substr_dh10b.ASM1942v1.gam k12_and_o157.vg > k12_and_o157_v2.vg
```

