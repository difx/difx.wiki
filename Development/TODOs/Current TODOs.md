
## From 2011 List

### High Priority

- Cluster configuration file standard definition
  - Adapting various clients (genmachines / threads) to make use of
    cluster definition file
- Add large (~1 TB) dataset with variety of modes on Data Fabric (CR)
  - Synchronize data fabric test datasets at several sites. (Bonn,
    Curtin, NRAO)
  - Regression testing scripts (AD)
- Amplitude correction for primary beam effects for multifield projects
- IPP alternatives

### Medium Priority

- Choose framework for unit testing. Implement test cases (JM)
- Add DiFX diagnostics
- Storing the original pointing source somewhere in the FITS file (plus
  the attendant AIPS changes)
- Add per-IF phase polynomial in the calc file (and delay polynomial,
  too?)
- Documentation
  - Doxygen of mpifxcorr source 
  - mirror to a webserver
- Documentation Algorithms
  - ~~parameter optimisation (AD)~~
  - monitoring, etc - (list of error codes) (AD) => LOW
  - ~~setting up native Mark5 access (WB+)~~
- eVLBI
  - reconnection/long term drop-outs (CP)
  - real-time delay/rate adjustment (CP)
- Maintain database of benchmarking results (JM)
- Phased array (RS, CR).
- visplot (CP, JS)
- Investigate sampler stats monitoring (AD/WB/CP)
- subband distribution/parallelisation (with VDIF) (AD/CP)
  - replumbing/refactoring vex2difx setup
- Transition to using band centres instead of band edges (WB)
- Baseband data generator for producting test datasets. (WB)
- Parallelised calc server / Efficiency gains in CALC (same time,
  different sources etc)
- Store polynomial tau(l, m) generalized delay model in FITS (WB,JM)
- Chase up and eliminate the cause of occasional "Somehow Visibility X
  ended up with Y+1 subintegrations - was expecting only Y" errors
- Mixed module and file list on one station

### Low Priority

- Play back from both Mk5 banks in parallel (WB)
- vex2difx to create an input file setup to be used with vlbi_fake
- Complete Support for VDIF on module directories
- Refactoring the mpifxcorr/mk5daemon libraries and merging
  functionality
- Move to a binary format for pcal files and name by datastream not by
  antenna name
- vex2 support (relies on vex2 finalization and some support from field
  systems)
- On-the-fly application of calibration (bandpasses etc) with
  appropriate accountability
- Modernize sniffer
- cleanup of DiFX error messages
- K5 format support (CP)
- Space VLBI
  - Baseline dependent averaging
- eVLBI gui
- Generic startup scripts (CR)
  - Documentation of startup philosophy
- Shifted FT (moving channel boundary to edge of band) (AD)
- DiFX2fits uv shifting in trunk (JM/AD)
- Auditing / refactoring the amplitude scaling
- Pulsar predictor support in "polyco"
- Get rid of printing to screen in mark5access (change to be called and
  printed from elsewhere)
- Get Eric to improve AIPS PCAL (multi tone)
- Improve the runtime predictor (make better use of the new cluster
  configuration file, better estimate true load)
- Restitching contiguous zoom bands into wider bands (e.g. for ALMA)

## From 2010 List

### High Priority

- Cluster configuration file standard definition
  - Adapting various clients (genmachines / threads) to make use of
    cluster definition file
- Add large (~1 TB) dataset with variety of modes on Data Fabric (CR)
  - Regression testing scripts
- Make general version of NRAO Monitoring GUI (HR)
- Choose framework for unit testing. Implement test cases (JM)

### Medium Priority

- Add DiFX diagnostics
- Documentation
  - Doxygen of mpifxcorr source
  - Documentation of mpifxcorr internals (buffers etc.)
- Documentation Algorithms
  - parameter optimisation (AD)
  - monitoring, etc - (list of error codes) (AD)
  - setting up native Mark5 access (WB+)
- evlbi
  - reconnection/long term drop-outs (CP)
  - real-time delay/rate adjustment (CP)
- vex2difx to create an input file setup to be used with vlbi_fake
- Synchronize data fabric test datasets at several sites. (Bonn, Curtin,
  NRAO)
- Maintain database of benchmarking results (JM)
- Phased array (RS, CR).
- visplot (Aquib)
- Investigate sampler stats monitoring (AD/WB/CP)
- subband distribution/parallelisation (with VDIF) (AD/CP)
  - replumbing/refactoring vex2difx setup
- Play back from both Mk5 banks in parallel (WB)
- Transition to using band centres instead of band edges (WB)
- Baseband data generator for producting test datasets. (WB)
- Parallelised calc server
- Store polynomial tau(l, m) generalized delay model in FITS (WB,JM)
- Standard way of setting up environment (JM)
- Have different environments for building and operation (GC)

### Low Priority

- cleanup of DiFX error messages
- Single process multi-threaded non-mpi program for DiFX-specific CPU
  benchmarking.
- Future proofing via non-prescriptive format (AD)
- K5 format support (CP)
- Space VLBI
  - Orbit model
  - Baseline dependent averaging
- eVLBI gui
- IPP alternatives
- Generic startup scripts (CR)
  - Documentation of startup philosophy
- Shifted FT (moving channel boundary to edge of band) (AD)
- Migrating to python3.0 (ensure current compatibility with python2.6)
  (everyone)
- Add support for crosscorrelation of non matching sample rates
- Support for zoom band in vex2difx, difx2fits, difxio (WB)
- SVN cleanup
- Auditing / refactoring the amplitude scaling
- pulsar predictor support in "polyco"
- Get rid of printing to screen in mark5access (change to be called and
  printed from elsewhere)
- Get Eric to improve AIPS PCAL (multi tone)
- Improve the runtime predictor (make better use of the new cluster
  configuration file, better estimate true load)
- Review DiFX installation (SCONS, autotools etc.) (JM)

## From 2009 List

### High Priority

- Regression/benchmark testing scripts
- Mk5C/VDIF support (AD,CP)
- Migrating to python3.0 (ensure current compatibility with python2.6)
  (everyone)
- DiFX2fits uv shifting in trunk (JM/AD)

### Medium Priority

* Documentation Algorithms
  * parameter optimisation (AD)
  * monitoring, etc - (list of error codes) (AD)
  * setting up native Mark5 access (WB+)
* eVLBI
  * reconnection/long term drop-outs (CP)
  * real-time delay/rate adjustment (CP)
* FITS converter
* Test datasets:
  * Add large (~1 TB) dataset with variety of modes (NRAO)
  * Mirror at several sites. (Bonn, Curtin, NRAO)
* Maintain database of benchmarking results (JM)
* Phased array (RS, CR).
* Benchmarking scripts (CP,JM,CZ)
* Auto machine/thread file creation - genmachines (CR)
* Explore general version of NRAO Monitoring GUI (HR)
* visplot (Aquib)
* Investigate sampler stats monitoring (AD/WB/CP)
* subband distribution/parallelisation (with VDIF) (AD/CP)
* Play back from both Mk5 banks in parallel (WB)
* Transition to using band centres instead of band edges (WB)
* Baseband data generator for producting test datasets. (WB)
* Parallelised calc server
* Store polynomial tau(l, m) generalized delay model in FITS (WB,JM)

### Low Priority

- Single process multi-threaded non-mpi program for DiFX-specific CPU
  benchmarking.
- Future proofing via non-prescriptive format (AD)
- K5 format support
- Space VLBI
  - Orbit model
  - Baseline dependent averaging
- eVLBI gui
- Tsys determination
- IPP alternatives
- Generic startup scripts (CR)
  - Documentation of startup philosophy
- Shifted FT (moving channel boundary to edge of band) (AD)

## From 2008 List


### High Priority

- Geodetic requirements
  - Phase cal extraction (Bonn)
  - Translation of SWIN format to MK4 output format (Bonn) (FIXME: add link to documentation of MK4 output format)
  - Testing: comparisons of totals (Bonn, USNO, NRAO)
- Regression/benchmark testing scripts (JM)
- Input file (WB+AD)
  - Future proofing via non-prescriptive format

### Medium Priority

- Documentation
  - Algorithms (AD)
  - SWIN format -- better explanation of channel ordering (AD)
  - nchannels+1 issue (AD)
- eVLBI (CP)
  - Reconnection/long term drop-outs
  - Real-time delay/rate adjustment for (via XML messaging?)
- FITS converter (WB)
  - Allow complicated configurations
- FITS-IDI shortcomings?
- Test datasets
  - Mirror at several sites
  - Add large (1TB) dataset for benchmarking
  - More datasets with variety of modes & use cases
- Benchmarking
  - Maintain database of results (JM)
- Bug fix: last integrations have less than 100% weight (early core shutdown)
- K5 format support

### Low Priority

- Space VLBI support
  - Orbit model
  - Baseline dependent averaging (in FITS builder?)
- CALC9.x alternatives (VTP? CALC 10?)
- eVLBI GUI
- Tsys determination (combine with pulse calibration?)