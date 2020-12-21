This document sets out the high-level tasks which the `vg` development team hopes to accomplish in the next few versions of `vg` and beyond.

# By Time

These are the things we hope to achieve on several planning horizons:

### Next 3 Months

- [ ] Easy Giraffe [#3126](https://github.com/vgteam/vg/issues/3126)
    - [ ] `vg index --giraffe`
    - [ ] `vg index --mpmap`
    - [ ] `vg index --map`
    - [ ] Less cruft in `vg index`
    - [ ] Low-memory construction of indexes for Giraffe from extended GFA text (with translation saving)
- [ ] GFA compatibility improvement push
    - [ ] Refer people to [GetBlunted](https://github.com/vgteam/GetBlunted) for non-blunt GFA import.
    - [ ] Accept non-numeric ids in GFA import (bonus points for preserving minigraph `s<ID>` as `<ID>` internally).
    - [ ] Convert rGFA tags (SN SO SR...) into paths, for at least rank-0 (the primary reference)
    - [ ] Check if text GFA is feasible at HPRC scale
    - [ ] Accept GFA-style paths that contain sample and haplotype ids instead of names for haplotype import.
    - [ ] Accept extended GFA haplotypes
        - [ ] Basic subpath support in vg
- [ ] Translations
    - [ ] Define and emit translation from chopped graph back to input GFA coordinates, for manual import
    - [ ] Saving, loading, and using coordinate translations to/from node-coalesced, string-ID'd input GFA space
    - [ ] Implicit node chopping on GFA input

### Next 6 Months

- [ ] Full subpath support in vg
- [ ] Implement Distance Index 2, which also works as a snarl manager
- [ ] Drop Cactus-library-based snarl finder
- [ ] Adapt all snarl usage to go through new handle-based API
- [ ] Transparently load GFA into `HashGraph` for any tool that reads a handle graph.
    - Probably better than a mapped GFA file backed graph

### Next Year

- [ ] Instant load/memory mapping
    - [ ] For tube map, to enable interactive whole-genome use
    - [ ] For Giraffe
    - [ ] For graph access from Python via `libbdsg`
- [ ] Algorithms in `libbdsg`, available from Python

## Running Projects

These are things we are working on, with no particular delivery date goal.

- [ ] Use of MCMC techniques in the genotyper with multipath alignments 

## Wishlist

These are things we would like to do eventually.

- Alignment
    - [ ] Adoption of the multipath alignment paradigm as the default
- Variant Calling
    - [ ] Implementation of an HHGA-like machine learning based variant caller
    - [ ] Integration of variant calling and assembly polishing processes
    - [ ] Prune the zoo of TraversalFinders, and expose the useful ones to Python
- Infrastructure
    - [ ] Destructively modernize and unify IO
        - [ ] Eliminate VPKG framing if possible in favor of magic numbers everywhere
            - [ ] Resolve ensuing questions about GAM format
        - [ ] Just save from the object; no more `save_handle_graph`
        - [ ] Magic format registration for `libvgio` magic numbers for loading
        - [ ] Depend on `libvgio` in `libbdsg` to do the IO there and pick the right handle graph implementation
    - [ ] Replace Protobuf internal formats with faster ones
    - [ ] Revision of ID assignment logic to allow deterministic node breaking
    - [ ] Eliminate `vg::VG`
        - [ ] Steal all the things only it can do away from it
    - [ ] Accept gzipped GFA if practical (can't mmap)
    - [ ] Improved HandleGraph API
        - [ ] Abstract away node boundaries
        - [ ] View all sequence as C++17 string_views instead of sequence-owning strings
        - [ ] O(1) reverse complement DNAStringView
    - [ ] CMake-ify the main vg build
    - [ ] Eliminate old systems and their associated submodules, or factor them out into their own projects
        - [ ] `vg vectorize` could be its own project
            - [ ] Update `vg vectorize` to modern, system Vowpal Wabbit
            - [ ] Or pull it out into its own submodule and remove Vowpal Wabbit dependency from vg
        - [ ] Eliminate RocksDB from vg; everybody using `vg map` uses GCSA indexes now.
    - [ ] More cross-language support
        - [ ] Interoperate with Rust handle graph users/providers
        - [ ] Interoperate with Java handle graph users/providers
        

    








