Warning: this is a major hackatack, using this in production ends badly and quickly...

Cent-OS 6.6 is an old piece of code, but it is what is installed on many a cluster. The first problem is the VG does not compile with the ancient GCC version installed on it.

#Dependencies

## GCC

Install a new GCC, but not to new as VG itself is not liked by GCC 5.3.0. i.e. many tests fail on this version.

## LibRDF

We need librdf version 2 but that is not available on cent-os 6.6. So build one from source.

## Things from yum

yum install ncurses-devel zlib-devel 

# Compiling VG

Use your new gcc, by making sure its first in the path.
Make sure the build lib64 is first in your LD_LIBRARY_PATH env.
Do the same for raptor2 adding it after GCC libs.
Make sure raptor2 is included correctly or just be evil and copy the things into vg/lib and vg/include if you can't be bothered.

## XG
XG now depends on DYNAMIC make sure you get it. Also do not build it static. Your base system does not have static pthread or zlib. You will waste hours trying to figure out why libz.so can't be found when its there. Well XG want libz.a.... Hack the makefile to not build static things.

## VG
```bash
. ./source_me.sh; make && make test
```

Cry for all the failing tests...

