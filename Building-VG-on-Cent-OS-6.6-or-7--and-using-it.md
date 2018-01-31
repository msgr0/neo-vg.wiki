#  Cent-OS 7 

Main task is to get an uptodate gcc on your platform.
You can ask a sys admin to do so but building gcc is not to bad

Once you have the new gcc just have it in your path before the existing one.
e.g. I have gcc 5.3.0 build and installed into /scratch/gcc
so my path 
is 
```export PATH="/scratch/gcc/bin:$PATH"```

Then you need to make sure VG uses the right glibc/libstc++.so

```export LD_PRELOAD="/scratch/gcc/lib64/libstdc++.so"```


# Cent-OS 6.6

Warning: this is a major hackatack, using this in production ends badly and quickly...

Cent-OS 6.6 is an old piece of code, but it is what is installed on many a cluster. The first problem is the VG does not compile with the ancient GCC version installed on it.

#Dependencies

## GCC

Install a new GCC, but not to new as VG itself is not liked by GCC 5.3.0. i.e. many tests fail on this version.

## LibRDF

We need librdf version 2 but that is not available on cent-os 6.6. So build one from source.

## Things from yum

yum install ncurses-devel zlib-devel libbsd libbsd-devel samtools jq bzip2-devel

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

## Getting rs

rs is a command that is apt-get able on ubuntu/debian but seems to miss a package on fedora/cent-os.

You can get the source at
https://www.mirbsd.org/MirOS/dist/mir/rs/
and compile it with
```bash
cd rs
gcc -lbsd -Wall -Wextra -Wformat -DUSE_LIBBSD rs.c 
```
Then your tests should passs

