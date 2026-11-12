# The DiFX Documentation Pages

## Getting Started with DiFX

If you have not already, please join the DiFX-Users mailing list - to do
this, go to <https://listmgr.nrao.edu/mailman/listinfo/difx-users> and
sign up.

You might find it enlightening to [browse the git source
tree](https://github.com/difx/difx/tree/dev).

Read the [Reference Manual](https://github.com/difx/difx/wiki/media/difxuserguide.pdf) which has a lot of
detail about the NRAO installation of DiFX and a lot of information
about the helper programs for configuring the correlator and managing
the output.

The (now-defunct) forum on the old DiFX-users Google Groups page
(<https://groups.google.com/forum/#!forum/difx-users>) might also have
useful information, so feel free to swing past there and search old
threads for answers to questions you might have.

## Installing and running DiFX

[Installation](difx-installation)

[Instructions for running DiFX](difx_run)

[Troubleshooting](Troubleshooting)

[Benchmarking](Benchmarking)

## Advanced considerations for running DIFX

[How to correlate using different binaries on different cluster
members](mixingarchitectures)

[How to correlate directly off a Mark5 unit](nativemk5)

[How to achieve very high spectral resolution](highspecres)

[How to correlate targets which are near-field objects such as
spacecraft](spacecraft)

[Description of how to run benchmarking of DiFX](benchmarking)

[A description of running pulsar observations with DiFX](pulsar)

## Descriptions of individual packages and libraries

[mpifxcorr](mpifxcorr) documentation

[vex2difx](vex2difx) documentation

[difx2fits](difx2fits) documentation

[difx2mark4](difx2mark4) and [hops](hops) documentation

[difxfilterbank](difxfilterbank) documentation

[difx_monitor](difx_monitor) documentation

[Utilities](utils) documentation

[difxmessage](logging) logging information

[vdifio](vdifio) vdif access libraries

[codifio](codifio) codif access libraries

[espresso](espresso) (scripts for managing file based correlation)
documentation

[difxdb](difxdb) (database extension of difx)

[startdifx](startdifx) documentation

[polconvert](polconvert) documentation

[Difxtest.py](Difxtest.py) documentation

[Automatically generated
documentation](http://www.haystack.mit.edu/tech/vlbi/difx/index.html)

## Other useful collections of information

[Subversion](Subversion) tips and tricks

[Description of correlator amplitude scaling](AmplitudeScaling)

[Complex-sampled signals and vex files](complexsamplingvex) - an
explanation of how to configure DiFX input when using complex-sampled
data.

[DiFX2.0 explained](difx2.0doco) - the differences between DiFX1.5 and
DiFX2.0

[File Descriptions](files)

[Description of the cluster definition file](clusterdef)

[A description of the way channelisation works for upper and lower
sideband data](channelisation)

[MPI related issues](difxmpi)

[Known bugs](bugs)

[Tips and Tricks](Tip_and_Tricks)

[Notes on optimizing the machine file](Notes on optimizing the machine file)

[Phase-cal extraction in DiFX](pcal)

[Using DiFX with non-power of two FFTs (beta!)](difxdft)

[The DiFX release process (how to tag)](release)

[Chris' summary of routine call sequence](DIFX call sequence)

[Using plplot and installation instructions](PLplot)

[Current status of VDIF support in DiFX](VDIF)

[Plot DiFX extracted pulse cal data](plotpcal)

[Material for DiFX exercises at the IVS school 2016](difx-ivs2016)

[List of steps to take for VFASTR when a DiFX version is bumped](vfastr)

[How much disk space do I need?](diskspace)

## Auxilliary documentation

[vex
documentation](http://www.haystack.mit.edu/tech/vlbi/mark5/vex.html)

[FITS documentation](http://www.aoc.nrao.edu/~egreisen/)

[Mark5
documentation](http://www.haystack.mit.edu/tech/vlbi/mark5/index.html)

[fuseMK5 installation recipe](fuseMK5)

## Out of date documentation

[The DiFX memory size/datarate calculator](calculator) (now available as
a C program in the difxio library)

[Photos of the DiFX layout, drawn on a whiteboard in Bonn](whiteboard)
