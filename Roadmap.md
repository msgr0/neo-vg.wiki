This document sets out the high-level tasks which the `vg` development team hopes to accomplish in the next few versions of `vg` and beyond.

# By Time

These are the things we hope to achieve on several planning horizons:

### Next 3 Months

### Next 6 Months

### Next Year

## Running Projects

These are things we are working on, with no particular delivery date goal.

- [ ] Use of MCMC techniques in the genotyper with multipath alignments 

## Wishlist

These are things we would like to do eventually.

- Alignment
    - [ ] Easy Giraffe [#3126](https://github.com/vgteam/vg/issues/3126)
        - [ ] `vg index --giraffe`
        - [ ] Less cruft in `vg index`
        - [ ] Low-memory construction of indexes for Giraffe from extended GFA text
    - [ ] Adoption of the multipath alignment paradigm as the default
- Variant Calling
    - [ ] Implementation of an HHGA-like machine learning based variant caller
    - [ ] Integration of variant calling and assembly polishing processes
- Infrastructure
    - [ ] Instant load/memory mapping
        - [ ] For tube map, to enable interactive whole-genome use
        - [ ] For Giraffe
        - [ ] For graph access from Python via `libbdsg`
    - [ ] Revision of ID assignment logic to allow deterministic node breaking
    - [ ] Algorithms in `libbdsg`, available from Python
    - [ ] Eliminate `vg::VG`
        - [ ] Steal all the things only it can do away from it
    - [ ] Saving, loading, and using coordinate translations to/from node-coalesced, string-ID'd input GFA space
    - [ ] Improved HandleGraph API
        - [ ] Abstract away node boundaries
        - [ ] View all sequence as C++17 string_views instead of sequence-owning strings
        - [ ] O(1) reverse complement DNAStringView
    






