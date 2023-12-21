# DiFX 2.8.1 Planning Page

## Release timescale

Current release schedule as of Jan 5, 2023:

- ~~Create 2.8 branch from trunk Nov 4, 2022~~
- \<del\> Update difxbuild by Nov 8, 2022 (support 2.8 branch and 2.8.1
  tag)\</del\>
- ~~Update installdifx by Nov 8, 2022 (support 2.8 branch and 2.8.1
  tag)~~
- ~~Announce branch to difx-users list by Nov 9, 2022~~
- ~~Wide range of testing through Mar 20, 2023~~
- ~~Documentation updates and bug fixes through Mar 22, 2023~~
- ~~Tag 2.8.1 from 2.8 branch Mar 22, 2023~~
- ~~Major developers verify build process~~
- ~~Announce release Mar 29, 2023~~

## Features and bug fixes wanted or in progress for 2.8.1

- ~~Update antenna_db.c with new antennas~~
- ~~update polconvert to rev 2.0.3~~ (or 2.0.4)
- ~~update m6support to rev 0.40 (or later)~~
- ~~update hops to 3.24~~ (includes new msg library)
- vex2difx "onlyZoom" option (defer to later version)
- ~~difx2mark4 fix for mixed sidebands~~
- mpifxcorr / checkmpifxcorr : warn if record frequencies or bandwidths
  are non-integer Hz (defer to later version)

## High importance testing targets

- Pulsar gating
- Multiple phase centers
- Pulse cal: ensure correctness of tone data
- Performance: ensure no serious speed decrease
- Complex VDIF
- non 2^n VDIF channels

## Major new features and bug fixes

The following are improvements major enough to warrant explicit mention.
Please see the change logs for individual DiFX modules for a more
complete list.

- Complete conversion to Python 3
- Improved support for more than 2 bits per sample (see
  <https://library.nrao.edu/public/memos/vlba/up/VLBASU_52.pdf>)
- Initial support for vex2
- Support for CODIF format
- Several new VDIF decoders and corner turners introduced to widen range
  of support
- In subarray cases difx2fits could provide incorrect pulse cal values;
  fixed.
- difx2mark4: fix a parallactic angle calculation bug
- difx2mark4: fix operation on mixed sidebands
- Add a few more stations to ocean loading tables within difxcalc
- mark5access programs: error output to stderr to allow piping
- mark5access bug fix to prevent crash
- vdifmux() function had some logic errors causing bad performance in
  gappy data; fixed.
- Mark6: support for larger number of expansion units
- mpifxcorr could end early due to bug in receiving a DifxParameter
  message; fixed.
- Support for IPP 2019 series
- Experimental support for Vienna Mapping Functions in calcif2
- Some features (within mpifxcorr and vex2difx) that provide additional
  options for real-time correlation
- Espresso modification to work with singularity (or docker) image
- Support for appending contiguous subbands together to create
  outputbands
- Fix for weights of cross-polar autocorrelations (mpifxcorr)

## Caveats

- Outputbands support can only work on one frequency setup at a time.
- The DiFX 2.8 series may be last to support Mark5 units
- For vex 1.5 files, every format, including VDIF, now requires
  appropriate `fanout_def` entries in the TRACKS table. See [this
  page](fanoutdef) for details.
