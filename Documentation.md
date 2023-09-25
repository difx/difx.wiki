#  The DiFX Documentation Pages # 

##  Getting Started with DiFX ## 

If you have not already, please join the DiFX-Users mailing list - to do this, go to [[https://listmgr.nrao.edu/mailman/listinfo/difx-users|https://listmgr.nrao.edu/mailman/listinfo/difx-users]] and sign up.

The code itself can be accessed on github: [https://github.com/difx/difx](https://github.com/difx/difx). 

Read the [Reference Manual](https://www.atnf.csiro.au/vlbi/dokuwiki/lib/exe/fetch.php/difx/difxuserguide.pdf) which has a lot of detail about the NRAO installation of DiFX and a lot of information about the helper programs for configuring the correlator and managing the output.

The (now-defunct) forum on the old DiFX-users Google Groups page ([[https://groups.google.com/forum/#!forum/difx-users|https://groups.google.com/forum/#!forum/difx-users]]) might also have useful information, so feel free to swing past there and search old threads for answers to questions you might have.

##  Installing and running DiFX ## 

[[Installation]]

[[difx_run|Instructions for running DiFX]]

[[Troubleshooting]]

[[Benchmarking]]

##  Advanced considerations for running DIFX ## 

[[mixingarchitectures|How to correlate using different binaries on different cluster members]]

[[nativemk5|How to correlate directly off a Mark5 unit]]

[[highspecres|How to achieve very high spectral resolution]]

[[spacecraft|How to correlate targets which are near-field objects such as spacecraft]]

[[benchmarking | Description of how to run benchmarking of DiFX ]]

[[pulsar | A description of running pulsar observations with DiFX ]]

##  Descriptions of individual packages and libraries ## 

[[mpifxcorr]] documentation

[[vex2difx]] documentation

[[difx2fits]] documentation

[[difx2mark4]] and [[hops]] documentation

[[difxfilterbank]] documentation

[[difx_monitor]] documentation

[[utils|Utilities]] documentation

[[logging|difxmessage]] logging information

[[vdifio]] vdif access libraries

[[espresso]] (scripts for managing file based correlation) documentation

[[difxdb]] (database extension of difx)

[[startdifx]] documentation

[[polconvert]] documentation

[Automatically generated documentation](http://www.haystack.mit.edu/tech/vlbi/difx/index.html)

##  Other useful collections of information ## 

[[ Subversion ]] tips and tricks

[[AmplitudeScaling|Description of correlator amplitude scaling]]

[[complexsamplingvex|Complex-sampled signals and vex files]] - an explanation of how to configure DiFX input when using complex-sampled data.

[[difx2.0doco|DiFX2.0 explained]] - the differences between DiFX1.5 and DiFX2.0

[[files|File Descriptions]]

[[clusterdef|Description of the cluster definition file]]

[[channelisation|A description of the way channelisation works for upper and lower sideband data]]

[[difxmpi|MPI related issues]]

[[bugs|Known bugs]]

[[Tip_and_Tricks|Tips and Tricks]]

[[Notes on optimizing the machine file]]

[[pcal | Phase-cal extraction in DiFX]]

[[difxdft | Using DiFX with non-power of two FFTs (beta!)]]

[[release | The DiFX release process (how to tag)]]

[[DIFX call sequence | Chris' summary of routine call sequence ]]

[[PLplot | Using plplot and installation instructions ]]

[[VDIF | Current status of VDIF support in DiFX]]

[[plotpcal | Plot DiFX extracted pulse cal data]]

[[ivs2016 | Material for DiFX exercises at the IVS school 2016]]

[[vfastr | List of steps to take for VFASTR when a DiFX version is bumped ]]

[[diskspace | How much disk space do I need? ]]
##  Auxilliary documentation  ## 

[[http://www.haystack.mit.edu/tech/vlbi/mark5/vex.html|vex documentation]]

[[http://www.aoc.nrao.edu/~egreisen/|FITS documentation]]

[[http://www.haystack.mit.edu/tech/vlbi/mark5/index.html|Mark5 documentation]]

[[fuseMK5|fuseMK5 installation recipe]]

##  Out of date documentation ## 

[[calculator|The DiFX memory size/datarate calculator]] (now available as a C program in the difxio library)

[[whiteboard|Photos of the DiFX layout, drawn on a whiteboard in Bonn]]
