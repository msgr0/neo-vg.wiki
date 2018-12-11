By describing variants explicitly on VG-RDF, connecting with dbSNP and any other resources can be easy, and we can infer the relationship between nodes.

```
  / ACTG  \
 -         -
  \ AC-GG /
      \  /
       GT
```

* P1: ACTG
* P2: ACGG
* P3: ACGT

In this case, we discussed the representation like the following  (? is a draft).

```
<P3S1>     : rank 1
          ?: difference <P3S1P1S1> 
<P3S1P1S1>?: deletes <P1S1>
          ?: inserts <P3S2>, <P3S1>
<P1S1>     : rank 1
          ?: difference <P1S1P3S1>
<P1S1P3S1>?: deletes <P3S2>, <P3S1>
          ?: inserts <P1S1>
          ?: opposite <P3S1P1S1>
          A ?: MNP?
            ?: LETHAL_MUTATION?
```

We can easily associate with existing DBs like as follows.

```
dbSNP:xyz owl:SAMEAS <P1S1P3S1>
```

It is similar to the concept of edit of VG, but the "difference" representation in RDF only implies the relationship between nodes/paths, not intend to modify graphs.

Moreover, by describing multiple variants as one object on VG RDF,  we can also associate a chain of variants to annotations.
