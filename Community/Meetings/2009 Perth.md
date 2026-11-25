**3rd DiFX Meeting:** 28th September - 2nd October 2009 in Perth

## Participation

**Attendees:** Cormac Reynolds, Jennifer Talbot, Richard Dodson, Chris Phillips, Walter Brisken, Adam Deller, Xiuzhong Zhang, Hayley Bignall, Zhong Chen, Zheng Weimin, John Morgan, Helge Rottmann, Steven Tingay, Oleg Titov, Randall Wayth, Alan Fey, Roopesh Ojha, Julia Sokolova, Aquib Moin, Roy Smits, Carl Gwinn, Tasso Tzioumis, Michael Johnson, David Thompson, Megan Argo.

![Group Photo](https://github.com/difx/difx/wiki/Community/Meetings/media/2009_perth_groupphoto.jpg)

## Presentations

| Talk title | Presenter | Slides |
|:-----------|:----------|:--------|
| DiFX history | Adam Deller | [ppt](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_AdamDeller1.ppt) |
| DiFX overview | Adam Deller | [ppt](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_AdamDeller2.ppt) |
| DiFX at the USNO | Roopesh Ojha | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_RoopeshOjha1.pdf) |
| Using DiFX and the VLBA to determine the variable rotation of the Earth | Roopesh Ojha | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_RoopeshOjha2.pdf) |
| LEAP | Roy Smits | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_RoySmits.pdf) |
| Future Operations of the Auscope Network |  Oleg Titov | [ppt](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_OlegTitov.ppt) |
| DiFX developments at Bonn - enhancements for geodesy | Helge Rottmann | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_HelgeRottman.pdf) |
| DiFX performance testing |  Chris Phillips | [ppt](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_ChrisPhillips.ppt) |
| vex2difx tutorial |  Walter Brisken | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_WalterBrisken2.pdf) |
| DiFX2.0: new features, including online uvshifting | Adam Deller | [ppt](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_AdamDeller3.ppt) |
| Suggestions for new features | Chris Phillips | [pptx](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_Discussion.pptx) |
| Widefield Imaging with DiFX | John Morgan | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2009_JohnMorgan2.pdf) |

## Users Meeting Minutes

Compiled by Hayley Bignall.


### Users Meeting Day 1

Steven Tingay welcomed the participants to CIRA.

Adam Deller presented a history and overview of DiFX. Richard Dodson asked
about RPFITS support. RPFITS output is supported in DiFX 1.5 but not DiFX 2.0.
There is little support in AIPS or other post-processing software (e.g. MIRIAD
only handles configurations specific to ATCA data) to handle unique features of
RPFITS - in particular pulsar binning. There seems to be little user demand for
RPFITS support.

Roopesh Ojha gave a presentation on DiFX at the USNO, and another on UTC-UT1
determination: "Using DiFX and the VLBA to determine the variable rotation of
the Earth". There was some discussion of pathways into the HOPS package for
geodetic data analysis. (This was discussed in more detail later following
Helge Rottman's talk.)

Roy Smits gave a presentation on the LEAP project (Large European Array for
Pulsars). There was some discussion of how to implement the delay/rate/phase
corrections to phase up the array (from fringe-finding preferably on bright
target pulsars, or on nearby calibration sources). A concern about the possible
different formats of data from various telescope pulsar backends was also
raised. (Adam Deller discussed a possible method for phased-array
implementation on Day 2.)

Oleg Titov gave a presentation on future operations of the Auscope Network.
Adam Deller asked about plans for Auscope VLBI correlation. Recorded data will
be shipped on Mark5 disks for correlation. Steven Tingay mentioned that Curtin
will be heavily involved in the correlation, but the division of correlation
effort between Curtin and other correlators remains to be worked out.

Randall Wayth gave a presentation on correlation with GPUs, concluding that for
the case of the MWA, there are advantages to using GPUs for correlating 10-20
or more stations. With the small number of stations in the LBA, there is
probably no advantage for GPU- over CPU-based correlation. There was some
discussion about the availability of library routines (e.g. CUDA FFT)  for
GPUs, and of the upgrade path for new generations of GPU hardware. Randall
noted that although new features and improved routines are constantly being
added, so far, he had found new versions of GPUs to be backwards compatible,
and that it was trivial to set grid sizes at run time to optimise the
processing following upgrades. Helge Rottman asked how easy it is to make a
cluster of GPUs. Randall Wayth noted that it is possible to put multiple GPUs
in one machine, but there are limits to the data input speed to one machine.
Except for large N correlation, computation generally is limited by the data
input speed. There was some discussion about FPGAs versus GPUs versus CPU
correlation. Generally CPUs offer maximum flexibility, while FPGAs are most
efficient for large N correlation. GPUs occupy the middle ground.

Helge Rottmann summarised DiFX developments at Bonn - enhancements for geodesy.
Walter Brisken's code for direct access to the Mk5 StreamStor card should work
on all Mk5 systems. There was a discussion about the pathway to get data into
the HOPS package for geodetic data processing. Changing the current geodetic
processing software could be a long term goal, but not feasible on a short
timescale. A converter to produce MkIV format data from DiFX output (analogous
to DiFX2FITS) is a possibility. Adam Deller expressed concern about the
uncertain effects on the data due to small losses incurred in converting back
to the lag domain. It was suggested that Roger Capallo should be involved in
the discussion. Chris Phillips noted the usefulness of the google group
discussion forum for this sort of discussion. It is planned that pulse-cal
extraction will be included in DiFX2.0. All geodetic enhancements are in
external software and have no dependence on the correlator itself.

Chris Phillips discussed DiFX performance testing and using DiFX for eVLBI. 

*Action: Chris to include the monitor + S2plot software on SNV under
applications.
*Action: Example benchmarking scripts for standard "test" data to be made
available. 

There was some discussion of scaling of CPU efficiency and of the dependency on
number of output spectral channels. Adam Deller mentioned that the FFT for a
small number of channels (e.g. 32) is inefficient - it is better to correlate
with a larger number of spectral channels (typically 128) and average down
later.

### Users Meeting Day 2

Walter Brisken gave a presentation on vex2difx. There was some discussion on
the use of vex (versus e.g. XML). The vex standard, maintained by Alan Whitney
and Ed Himwich, is currently widely used for telescope control and hence is the
"path of least resistance" for correlator control. There were suggestions for
several extensions to vex, e.g. as required for spacecraft tracking, adding
calibrator codes, and specific data formats (Mark5B, LBA_VSOP, etc.). Steven
Tingay suggested as Chair of the Global VLBI Working Group that it could be a
job for the GVWG to commission a review of vex and its future. He will raise
this within the GVWG. From the present meeting, at least Walter Brisken, Cormac
Reynolds, Steven Tingay, and Adam Deller will be involved in putting together a
prioritised list of suggested vex enhancements. Ed Himwich and Craig Walker
would need to be involved in order to implement any changes, and
representatives from the European (Mark Kettenis from JIVE was suggested),
Japanese, Chinese, and geodetic (Walter Alef?) VLBI communities should be
included on the review panel.

Steven Tingay asked whether different versions of vex2difx/DiFX are backwards
compatible. Adam Deller replied that vex2difx is consistent within each version
of DiFX, but old versions of control files will not work with a new version of
DiFX.

Adam Deller presented an overview of the new features in DiFX2.0. The
implementation of zoom bands also makes it possible to correlate multiple
sub-bands e.g. for widely separated maser lines. Zoom bands work on a per
station basis, so for example an LO offset can be fixed. FITS requires the same
number of channels per baseline and frequency band, so separate FITS output
files may need to be produced to accommodate this. Multiple phase centres are
possible for almost no extra processing cost, with accurate delay corrections
from CALC (stored in the .IM table). Post-correlation shifting in AIPS, e.g.
using task UVFIX on data correlated with very high spectral and time
resolution, has often been found to be problematic, so the online (u,v)
shifting capability is a great enhancement for wide-field imaging. Steven
Tingay noted that the SKA will require multiple phase centres on its long
baselines.

Brief updates from DiFX user sites were given:

Bonn (Helge Rottman): running DiFX 1.5.1+ "branch" version, with a 64-bit set
up. The software is used regularly and runs fine.

NRAO VLBA (Walter Brisken): DiFX is not yet used for production. It is planned
that DiFX will be the default for correlation of user experiments from the
beginning of November. The Mark5 system is currently the limiting aspect of
correlator performance (e.g. crashes in playback). The main problem is
identifying at correlation when the correct data is not coming through. Adam
Deller commented that this could be monitored using datastream messages.
Steven Tingay asked what statistics are monitored. The data weights are plotted
during correlation. Station problems may be logged depending on the nature of
the problem. Within the next year it is hoped the VLBA will upgrade to
recording on Mark5C systems in Mark5B format. There is a GUI which is
NRAO-specific but may be of some interest to others. Walter B. will make it
available in the tagged version on SVN. 

Curtin (Cormac Reynolds): currently running the old version but will shortly
switch to DiFX 1.5.1. There were some install issues with version 1.5.1. Adam
Deller asked about the status of Mark5. Cormac and Steven Tingay replied that
Mark 5 systems are not being used yet at Curtin but should be tested within the
next 6 months. It is planned to use Walter B.'s Mk5 access software. There may
be some issues with 32 bit versus 64 bit systems. Adam commented that we should
lean on Conduant to upgrade to 64 bit. Walter B. noted that the 32-bit
dependencies are in the Mk5 libraries, the CALC server and database access.

USNO (Roopesh Ojha): Currently running version 1.5 and comparing with the
hardware correlator.

Shanghai: version 1.5 is installed for testing on a Centos system. Shanghai has
Mk5 units for testing. A problem was encountered due to calcserver needing to
be on a 32-bit machine. The CPUs being used at Shanghai have a new version of
hyper-threading. Chris Phillips noted that version 6.1 of the Intel IPP
libraries support the new CPUs. Steven Tingay asked if there were equivalent
libraries for AMD processors. Adam Deller noted that no one has tested these
yet. The method for implementing FFTs is likely to be different. John Morgan
thought that the AMD code may be open source, so somebody could look into it.

Bologna & Cagliari (John Morgan): John Morgan is leaving Bologna to go to Bonn.
There will be a mini-meeting for Italian VLBI next month, and hopefully DiFX
for Italian VLBI will be taken over by the group at Cagliari, Sardinia. Since
before the advent of Mk5 there has been no VLBI correlator in Italy. Disk-based
experiments with the Italian dishes (and others) are planned. Currently only 1
dish (Medicina) is fibre-linked but some eVLBI tests should be possible using
Chris Phillips' VLBI_FAKE program or by transmitting pre-recorded data from
Medicina and correlating with a disk from another station. For Italian eVLBI
experiments Noto and the Sardinia Radio Telescope will require fibre links.

ATNF and University of Tasmania (Chris Phillips): The 20-node APSR cluster at
Parkes is currently used for eVLBI correlation. Recently the 14-node dual
processor CAVE cluster has been installed at Narrabri. This uses SunFire RAID 6
arrays and might take over from APSR for future eVLBI correlation provided the
network to CAVE can be set up to handle 3x 1Gbps datastreams. This requires
complicated routing. UTAS has a small cluster running DiFX for disk-based
correlation of the single baseline Ceduna-Hobart interferometer. It is also
planned to be used for real-time correlation between the 26m and 12m antennas
at Mount pleasant. Chris has observed occasional mysterious problems during
eVLBI correlation on APSR using UDP transfer where the correlator "freezes" for
about 1 minute then comes back, although there has been no loss of network
connection. 

Chris Phillips led the discussion on suggestions for new features, including:

* automatic threads/machine file generation (site-specific?)

* implementing pulsar binning in FITS-IDI standard? (not given high priority;
small user pressure, hard to justify) There was brief discussion of other
data formats.

* Monitoring and diagnosis: output messages are thought to be too verbose and
"program-centric" to be useful to operators in quickly determining what is
wrong and how to fix the problem. Documentation for error codes on the wiki
would be helpful. A monitoring GUI would be useful, although may have some
site-specific requirements. There was some discussion of errormon, logs and
other performance monitoring programs (e.g. ganglia and nagios). Python
start-up scripts, and visibility plots (part of Aquib Moin's PhD project) would
also be useful.

* Documentation on installation is needed.

* Further parallelization (e.g. split IFs) - Adam Deller suggested this would
be best done outside of the correlator itself (split datastreams and run
multiple instances of DiFX).

* e-VLBI improvements: disconnect handling, unified datastream helper? Dynamic
scheduling? Could restart on a new scan when e.g. schedule changed/clocks
updated.

* Remove IPP dependencies?

* Remove MPI dependencies? (i.e. non-Di(stributed)FX!)

* Steven Tingay raised the suggestion of providing a correlation resource, e.g.
a server and web interface for low data-rate observations (data from telescope
backends would need to be in known format).

* John Morgan raised the suggestion of a FOURFIT branch (fringe-fit, phase cal
extraction, etc.) to run alongside DiFX, to be used for geodesy and perhaps
more widely.

* Cormac Reynolds asked whether DiFX should monitor the sampler statistics as
is done at other correlators. Looking at sampler stats for a subset of data (to
avoid too much overhead) on unpacking could be added to the core processing.

* Steven Tingay asked whether DiFX could extract Tsys from broadband data.
Walter Brisken mentioned that this is done at recording time for the VLBA.

## Developers Meeting Discussion

- output formats for geodetic analysis (C. Reynolds)
- easy installation for new users (Xiuzhong Zhang)
- reorganise master_tags so that it is actually useful for doing a
 release. (C. Reynolds).
- phase-cal extraction. (C. Reynolds).
- How to tune parameter settings for best performance (A. Deller)
- Potential alterations to the channelisation scheme to make frequency
 bookkeeping easier (A. Deller)
- VLBA fast transients project (R. Wayth)
- Compensating for frequency offsets at stations.
- The future of vex (W. Brisken)
 * Is it the right way to control correlation? 
 * What needs adding? 
* Correlation directly from Mark5B+ units (S. Tingay)
* Completion and submission of license agreements for all users (S. Tingay)
* Options for generation and use of alternate delay models e.g. for Space VLBI, VLBI of GPS satellites, and spacecraft tracking in general (S. Tingay)
* Tuning your cluster and MPI for performance
