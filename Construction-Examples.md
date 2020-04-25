# 1000GP index construction

We assume the following directory structure:

* `${HOME}/vg` contains the VG repository.
* `${HOME}/data` constains the reference (`hs37d5.fa`) and VCF files (`chrN.vcf.gz`) with phasing information.
* `${HOME}/graphs` contains the graphs.
* `${HOME}/indexes` contains the indexes.
* `${HOME}/logs` contains the log files.
* `/large_disk/tmp` is a temporary directory with at least 1.5 TB space.

## Graph construction

```
#!/bin/bash
VG=${HOME}/vg/bin/vg
DATA=${HOME}/data
REFERENCE=${DATA}/hs37d5.fa
GRAPHS=${HOME}/graphs
MAPPING=${GRAPHS}/node_mapping

LOGS=${HOME}/logs
LOGFILE=${LOGS}/build_vg.log
rm -f $LOGFILE

START=$(date +%s)
echo "Start time: $START" >> $LOGFILE
echo >> $LOGFILE

# Build the VG graphs
(seq 1 22; echo X; echo Y) | parallel -j 24 \
    "$VG construct -r $REFERENCE -v ${DATA}/chr{}.vcf.gz -R {} -C -a > ${GRAPHS}/chr{}.vg"

STOP=$(date +%s)
echo >> $LOGFILE
echo "Checkpoint: $STOP" >> $LOGFILE
echo "Construction: $(($STOP-$START)) seconds" >> $LOGFILE

# Harmonize the node ids
$VG ids -j -m $MAPPING  $(for i in $(seq 1 22; echo X; echo Y); do echo ${GRAPHS}/chr${i}.vg; done)

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```

## GBWT construction

### Main script

```
#!/bin/bash

VG=${HOME}/vg/bin/vg
LOGS=${HOME}/logs
INDEXES=${HOME}/indexes
OUTPUT=${INDEXES}/all.gbwt
JOBS=14

LOGFILE=${LOGS}/gbwt_all.log
rm -f $LOGFILE

START=$(date +%s)
echo "Start time: $START" >> $LOGFILE
echo "Jobs: $JOBS" >> $LOGFILE
echo >> $LOGFILE

(echo X; seq 1 22; echo Y) | parallel -j $JOBS "./build_gbwt.sh {}"

MID=$(date +%s)
echo "Checkpoint: $MID" >> $LOGFILE
echo "Construction: $(($MID-$START)) seconds" >> $LOGFILE
echo >> $LOGFILE

$VG gbwt -f -o $OUTPUT -p \
    $(for i in $(seq 1 22; echo X; echo Y); do echo ${INDEXES}/chr${i}.gbwt; done) 2>> $LOGFILE

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```

### Helper script `build_gbwt.sh`

```
#!/bin/bash
# $1 - chromosome

VG=${HOME}/vg/bin/vg
DATA=${HOME}/data
GRAPHS=${HOME}/graphs
LOGS=${HOME}/logs
BASENAME=chr${1}
OUTPUT=${BASENAME}.gbwt

export TMPDIR=/large_disk/tmp

LOGFILE=${LOGS}/gbwt_${BASENAME}.log
rm -f $LOGFILE

START=$(date +%s)
echo "Start time: $START" >> $LOGFILE
echo >> $LOGFILE

$VG index -G $OUTPUT -v ${DATA}/${BASENAME}.vcf.gz \
    -P -o -B 100 -u 200 -p ${GRAPHS}/${BASENAME}.vg 2>> $LOGFILE

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```

## XG construction

```
#!/bin/bash

VG=${HOME}/vg/bin/vg
GRAPHS=${HOME}/graphs
INDEXES=${HOME}/indexes
LOGS=${HOME}/logs

export TMPDIR=/large_disk/tmp

OUTPUT=all
XG=${INDEXES}/${OUTPUT}.xg

LOGFILE=${LOGS}/xg_${OUTPUT}.log
rm -f $LOGFILE

START=$(date +%s)
echo "Start time: $START" >> $LOGFILE
echo >> $LOGFILE

$VG index -x $XG $(for i in $(seq 1 22; echo X; echo Y); do echo ${GRAPHS}/chr${i}.vg; done)

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```

## Graph pruning

```
#!/bin/bash

VG=${HOME}/vg/bin/vg
GRAPHS=${HOME}/graphs
INDEXES=${HOME}/indexes
INPUT_MAPPING=${GRAPHS}/node_mapping
OUTPUT_MAPPING=${INDEXES}/node_mapping

export TMPDIR=/large_disk/tmp

LOGS=${HOME}/logs
LOGFILE=${LOGS}/prune.log
rm -f $LOGFILE

START=$(date +%s)
echo "Start time: $START" >> $LOGFILE
echo >> $LOGFILE

# Unfold haplotypes
cp $INPUT_MAPPING $OUTPUT_MAPPING
for i in $(seq 1 22; echo X; echo Y)
  do
    INPUT=chr${i}
    $VG prune -u -g ${INDEXES}/${INPUT}.gbwt -a -m $OUTPUT_MAPPING -p \
        ${GRAPHS}/${INPUT}.vg > ${GRAPHS}/${INPUT}_unfolded.vg 2>> $LOGFILE
  done
fi

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```

## GCSA construction

```
#!/bin/bash

VG=${HOME}/vg/bin/vg
GRAPHS=${HOME}/graphs
INDEXES=${HOME}/indexes
MAPPING=${INDEXES}/node_mapping
OUTPUT=all

export TMPDIR=/large_disk/tmp

LOGS=${HOME}/logs
LOGFILE=${LOGS}/gcsa_${OUTPUT}.log
rm -f $LOGFILE

START=$(date +%s)
echo "Start time: $START" >> $LOGFILE
echo >> $LOGFILE

$VG index -g ${INDEXES}/${OUTPUT}.gcsa -f $MAPPING -p \
    $(for i in $(seq 1 22; echo X; echo Y); do echo ${GRAPHS}/chr${i}_unfolded.vg; done) 2>> $LOGFILE
rm -f ${TMPDIR}/vg-kmers-tmp-*
rm -f ${TMPDIR}/gcsa_*

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```
