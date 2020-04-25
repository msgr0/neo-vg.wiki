# 1000GP index construction

We assume the following directory structure:

* `${HOME}/vg` contains the VG repository.
* `${HOME}/data` constains the reference (`hs37d5.fa`) and VCF files (`chrN.vcf.gz`) with phasing information.
* `${HOME}/graphs` contains the graphs.
* `${HOME}/indexes` contains the indexes.
* `${HOME}/logs` contains the log files.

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
cp $MAPPING ${MAPPING}.backup

STOP=$(date +%s)
echo >> $LOGFILE
echo "Finish time: $STOP" >> $LOGFILE
echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
```