This document sets out the high-level tasks which the `vg` development team hopes to accomplish in the next few versions of `vg` and beyond.

## Future Versions

### Version 1.11
Release date: 2018-10-08

- Infrastructure
    - [ ] Deletion of extraneous/single-use Protobuf fields
- Construction
    - [ ] RNA GFF input (#1729)
- Alignment
    - [ ] New distance estimator (#1730)


### Wishlist

These features are things we would like to have, but cannot implement soon. They may be pushed up to actual releases as time permits.

#### 1.X

- Alignment
    - [ ] Adoption of the multipath alignment paradigm as the default
    - [ ] Improvement of long read alignment: replace read chunking with MEM walking
- Variant Calling
    - [ ] Use of MCMC techniques in the genotyper with multipath alignments
    - [ ] Improved `vg call`.
    - [ ] Genotyper 2.0
- Infrastructure
    - [ ] Revision of ID assignment logic to allow deterministic node breaking
    - [ ] Easier-to-use libvg

#### 2.X
Tentative release date: 2019?

- Alignment
    - [ ] Integration of libgaba to improve seed extension speed
    - [ ] Use of a kmer-index-based minimizer
- Variant Calling
    - [ ] Implementation of an HHGA-like machine learning based variant caller
    - [ ] Integration of variant calling and assembly polishing processes
- Infrastructure
    - [ ] Implementation of a lower-memory dynamic graph representation to replace vg::VG

## Past Versions

### Version 1.10
Release date: 2018-08-27

This release includes blocked-gzip compression for Protobuf files, a random-access sorted GAM index, construction and indexing speed improvements, and improvements to the aligners and to miscellaneous utilities.

### Version 1.9
Release date: 2018-07-16

This release includes a new GFA importer, better GBWT haplotype generation, fixes to Protobuf I/O, and other bugfixes. 

### Version 1.8
Releases date: 2018-06-04

This release includes improvements to haplotype-aware mapping, the `vg viz` native graph rendering tool, improvements to plotting scripts and the build system, and bugfixes.

### Version 1.7
Releases date: 2018-04-23

This release included an improved `vg genotype` and `vg mpmap`, as well as further polishing on `vg map` and `vg call`. 






