## To Do List from Bonn Meeting, September 2008

##### High Priority

- \<del\> Vex \</del\>
  - \<del\> Correlator parameters file (.cpf -- see scratch area for
    contents) (JSON, XML or flat text) ![Example JSON file from
    SFXC](n08c1.ctrl) \</del\>
  - \<del\> New vex converter (WB) \</del\>
- Geodetic requirements
  - Phase cal extraction (Bonn)
  - Translation of SWIN format to MK4 output format (Bonn) (FIXME: add
    link to documentation of MK4 output format)
  - Testing: comparisons of totals (Bonn, USNO, NRAO)
- \<del\> Audit of AIPS (Concerns: CVEL, UVFIX) (AD) \</del\>
- Regression/benchmark testing scripts (JM)
- \<del\> Fully implement `restrict` \</del\>
- Input file (WB+AD)
  - \<del\> Working group -\> new parameters \</del\>
  - Future proofing via non-prescriptive format
  - \<del\> Move to colon as field separator \</del\>
- \<del\> Upgrade time-keeping infrastructure (use femtoseconds and/or
  DifxTime class) (AD) \</del\>
  - \<del\> Support non-integer-ns frame boundary (needed for Mark5B+ @
    2048+ Mbps) \</del\>
- \<del\> Improved Mark5A/B support for eVLBI (AP) \</del\>
- \<del\> Allow correction of LO offsets (AD) \</del\>
- \<del\> Version tracking \</del\>
  - \<del\> SVN properties (HG) \</del\>
  - \<del\> Track versions in libs and apps (HG + WB) \</del\>
- \<del\> SVN tagging (AD) \</del\>
- \<del\> Makefile clean-up (AD) \</del\>
- \<del\> Mark5C/VDIF support (WB) \</del\>
- \<del\> Skip into disk files (don't read entire file if not needed)
  \</del\>
  - \<del\> LBA (AD) \</del\>
  - \<del\> Mark5 (AD) \</del\>

##### Medium Priority

- Documentation
  - Algorithms (AD)
  - SWIN format -- better explanation of channel ordering (AD)
  - nchannels+1 issue (AD)
- eVLBI (CP)
  - Reconnection/long term drop-outs
  - Real-time delay/rate adjustment for (via XML messaging?)
- \<del\> Spectral selection & filtering \</del\>
  - \<del\> Before sending from core to manager (AD) \</del\>
  - \<del\> The nchannels+1 problem \</del\>
- ~~Allow negative delays~~ (AD)
- FITS converter (WB)
  - Allow complicated configurations
  - \<del\> Write multiple FITS files \</del\>
- \<del\> Input file validation: additional tests? (AD) \</del\>
  - \<del\> Parse on master node first \</del\>
- \<del\> Encourage integration time to be multiple of subintegration
  time \</del\>
  - \<del\> mpifxcorr (AD) \</del\>
  - \<del\> vex converter (WB) \</del\>
- FITS-IDI shortcomings?
  - \<del\> Pulsar bins (AD+EG) \</del\>
  - ~~Array, correlator, versions~~ (EG)
- Test datasets
  - Mirror at several sites
  - Add large (1TB) dataset for benchmarking
  - More datasets with variety of modes & use cases
- \<del\> Exception handling in mpifxcorr (AD+WB) \</del\>
  - \<del\> Cleaner exits via MPI_Abort \</del\>
- Benchmarking
  - Maintain database of results (JM)
- \<del\> Messages \</del\>
  - \<del\> Variable verbosity level (WB) \</del\>
  - \<del\> Use difxmessage instead of most cerr & cout (WB) \</del\>
  - \<del\> Dumping to log (JM) \</del\>
- Bug fix: last integrations have less than 100% weight (early core
  shutdown)
- K5 format support

##### Low Priority

- Space VLBI support
  - Orbit model
  - Baseline dependent averaging (in FITS builder?)
- CALC9.x alternatives (VTP? CALC 10?)
- eVLBI GUI
- Tsys determination (combine with pulse calibration?)
- \<del\> Commit fixes to DiFX GUI (HG) \</del\>
