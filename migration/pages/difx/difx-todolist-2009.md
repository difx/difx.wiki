## To Do List from Perth Meeting, September 2009

##### High Priority

- ~~phase cal extraction (nearly done) (Bonn)~~
- ~~DiFX to HOPS converter (HR,JM,RO)~~
- Regression/benchmark testing scripts
- Mk5C/VDIF support (AD,CP)
- ~~VEX review (WB et al.)~~
- \<del\> MPIFxCORR to alert whether difxmessage is being used (AD)
  \</del\>
- ~~calcserver running on a 32 bit VM (CR)~~
- Migrating to python3.0 (ensure current compatibility with python2.6)
  (everyone)
- \<del\> Commenting in setup.bash about IPP library mess. (AD) \</del\>
- DiFX2fits uv shifting in trunk (JM/AD)

##### Medium Priority

- \<del\> DiFX internal buffer monitoring (difxmessage sends about once
  per second or so) (AD) \</del\> //done in DiFX2.0 only //
- \<del\> "Neutered" version of DiFX (runtime? compile time?) that does
  no processing at the Core (AD) \</del\> // done in DiFX2.0 only //
- \<del\> Monitoring at the FxManager of how many subints have arrived
  from each Core, difxmessage that every integration (AD)

<!-- -->

    </del> //done in DiFX2.0 only // 
    * Documentation Algorithms
      * <del> SWIN format (channel ordering) (AD) </del> //see http://cira.ivec.org/dokuwiki/doku.php/difx/files, at the bottom //
      * <del> Nchannel+1 issue (AD) </del> //see http://cira.ivec.org/dokuwiki/doku.php/difx/channelisation //
      * parameter optimisation (AD)
      * monitoring, etc - (list of error codes) (AD)
      * setting up native Mark5 access (WB+)
    * evlbi
      * reconnection/long term drop-outs (CP)
      * real-time delay/rate adjustment (CP)
    * FITS converter
      * <del>Deal with complicated configurations in a more optimal way (WB)</del>
    * <del> Input file parse errors to be returned only from the master node (AD) </del> //(Done in DiFX2.0 only)//
    * Test datasets:
      * Add large (~1 TB) dataset with variety of modes (NRAO)
      * Mirror at several sites. (Bonn, Curtin, NRAO)
    * Maintain database of benchmarking results (JM)
    * <del> Bug fix: last integrations have less than 100% weight (early core shutdown) (AD) </del> // Fixed in DiFX2.0? //
    * Phased array (RS, CR).
    * <del>Input file: </del> //Done (in DiFX2.0 only obviously) //
      * <del>Phased array (AD) </del>
      * <del>phasecal specifications (AD) </del>
    * Benchmarking scripts (CP,JM,CZ)
    * Auto machine/thread file creation - genmachines (CR)
    * <del>Improvements to errormon filtering (HR)</del>
    * Explore general version of NRAO Monitoring GUI (HR)
    * <del> Rationalize setup.bash (remove NRAO specifics)  (CP) </del> // Done - ATD //
    * visplot (Aquib)
    * Investigate sampler stats monitoring (AD/WB/CP)
    * subband distribution/parallelisation (with VDIF) (AD/CP)
    * Play back from both Mk5 banks in parallel (WB)
    * Transition to using band centres instead of band edges (WB)
    * Baseband data generator for producting test datasets. (WB)
    * Parallelised calc server
    * Store polynomial tau(l, m) generalized delay model in FITS (WB,JM)

##### Low Priority

- Single process multi-threaded non-mpi program for DiFX-specific CPU
  benchmarking.
- Future proofing via non-prescriptive format (AD)
- K5 format support
- Space VLBI
  - Orbit model
  - Baseline dependent averaging
- eVLBI gui
- Tsys determination
- \<del\> Compare infiniband and 1G-E performance (HR, CP) \</del\>
- IPP alternatives
- Generic startup scripts (CR)
  - Documentation of startup philosophy
- Shifted FT (moving channel boundary to edge of band) (AD)
- ~~RFI mitigation in correlator (AD)~~
