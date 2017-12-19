# `vg` Development Roadmap

This document sets out the high-level tasks which the `vg` development team hopes to accomplish in the next few versions of `vg` and beyond.

## Version 1.7
Tentative releases date: Spring 2018

This release will include an improved `vg genotype` and `vg mpmap`, as well as further polishing on `vg map` and `vg call`. 

- Alignment
    - [ ] Integration of GBWT haplotype information into aligment scoring
    - Improved `vg mpmap`.
- Variant Calling
    - [ ] Improved `vg call`.
    - [ ] Genotyper 2.0
        - [ ] Improved handling of nested snarls
        - [ ] Dynamic-programming-based bottom-to-top ploidy calculation
- Infrastructure
    - [ ] Revision of ID assignment logic to allow deterministic node breaking

## Version 1.8
Tentative release date: Fall 2018

This release will include more work on `vg genotype` and `vg mpmap`, as well as work on long read alignment and an improved library for use of vg formats in other programs.

- Alignment
    - [ ] Adoption of the multipath alignment paradigm as the default
    - [ ] Improvement of long read alignment: replace read chunking with MEM walking
- Variant Calling
    - [ ] Use of MCMC techniques in the genotyper with multipath alignments
- Infrastructure
    - [ ] Deletion of extraneous/single-use Protobuf fields
    - [ ] Easier-to-use libvg

## Version 1.9+?
Further 1.X releases will be planned when 1.7 is released.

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
