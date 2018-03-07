## Installing Cactus and hal2vg
 
[hal2vg](https://github.com/ComparativeGenomicsToolkit/hal2vg/blob/master/README.md) can be used to import multiple sequence alignments into vg format.  Assuming vg has already been built, the steps for building hal2vg are as follows

1) Download and build Cactus and source its envoronment
```
git clone https://github.com/glennhickey/progressiveCactus.git --recursive
cd progressiveCactus
make
. environment
```

2) Download and build hal2vg (from within the Progressive Cactus environment)
```
cd ..
git clone https://github.com/ComparativeGenomicsToolkit/hal2vg.git --recursive
cd hal2vg
# EDIT INCLUDE.MK SO THAT VGDIR POINTS TO THE PATH OF VG ON YOUR COMPUTER
make
```

