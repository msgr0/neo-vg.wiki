This document sets out the high-level tasks which the `vg` development team hopes to accomplish in the next few versions of `vg` and beyond.

## Version 1.7
Releases date: 2018-06-04

This release included an improved `vg genotype` and `vg mpmap`, as well as further polishing on `vg map` and `vg call`. 

- Alignment
    - [X] Integration of GBWT haplotype information into aligment scoring
    - [X] Improved `vg mpmap`.
- Variant Calling
    - [ ] Improved `vg call`.
    - [ ] Genotyper 2.0
        - [X] Improved handling of nested snarls
        - [X] Dynamic-programming-based bottom-to-top ploidy calculation
- Infrastructure
    - [ ] Revision of ID assignment logic to allow deterministic node breaking

## Version 1.8
Releases date: 2018-06-04

This release includes improvements to haplotype-aware mapping, the `vg viz` native graph rendering tool, improvements to plotting scripts and the build system, and bugfixes.


## Version 1.9
Release date: 2018-07-16

- Variant Calling
    - [ ] Improved `vg call`.
    - [ ] Genotyper 2.0
- Infrastructure
    - [ ] Revision of ID assignment logic to allow deterministic node breaking

## Version 1.10
Release date: 2018-08-27

This release will include more work on `vg genotype` and `vg mpmap`, as well as work on long read alignment and an improved library for use of vg formats in other programs.

- Alignment
    - [ ] Adoption of the multipath alignment paradigm as the default
    - [ ] Improvement of long read alignment: replace read chunking with MEM walking
- Variant Calling
    - [ ] Use of MCMC techniques in the genotyper with multipath alignments
- Infrastructure
    - [ ] Deletion of extraneous/single-use Protobuf fields
    - [ ] Easier-to-use libvg

## Version 2.X
Tentative release date: 2019?

These features are things we would like to have, but cannot implement soon. They may be pushed up to earlier releases as time permits.

- Alignment
    - [ ] Integration of libgaba to improve seed extension speed
    - [ ] Use of a kmer-index-based minimizer
- Variant Calling
    - [ ] Implementation of an HHGA-like machine learning based variant caller
    - [ ] Integration of variant calling and assembly polishing processes
- Infrastructure
    - [ ] Implementation of a lower-memory dynamic graph representation to replace vg::VG
