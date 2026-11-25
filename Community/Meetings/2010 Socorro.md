**4th DiFX Meeting:** 15th - 19th November 2010 in Socorro

## Participation

**Attendees:** Adam Deller, Walter Brisken, Cormac Reynolds, Chris Phillips, John Morgan, Roger Cappallo, Geoff Crew, Helge Rottmann, Dave Boboltz, Ralph Gaume, Nicole Geiger, Stan Kurtz, Craig Walker, Amy Mioduszewski, Jayce Dowell, Miller Goss, Ken Kellermann, Carolina Acuña Escobar.

![Group photo](https://github.com/difx/difx/wiki/Community/Meetings/media/2010_socorro_groupphoto.jpg)

## Presentations

| Talk title | Presenter | Slides |
|:-----------|:----------|:--------|
| DiFX Operations at NRAO | Walter Brisken | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_WalterBrisken1.pdf) |
| V-FASTR Transient Search | Walter Brisken | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_WalterBrisken2.pdf) |
| Complex Sampling Theory | Walter Brisken | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_WalterBrisken3.pdf) |
| Mixing 32 and 64bit Cluster Members | Walter Brisken | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_WalterBrisken4.pdf) |
| DiFX at Curtin | Cormac Reynolds | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_CormacReynolds.pdf) |
| Widefield VLBI Techniques | John Morgan | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_JohnMorgan1.pdf) |
| Improving Accuracy in DiFX | John Morgan | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_JohnMorgan2.pdf) |
| The Multi-Gigabit Era | John Morgan | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_JohnMorgan3.pdf) |
| DiFX and Mark4 | Roger Cappallo | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_RogerCappallo.pdf) |
| MPIfR Correlator Status | Helge Rottmann | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_HelgeRottmann1.pdf) |
| DiFX and Mark4 (Geodetic) | Helge Rottmann | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_HelgeRottmann2.pdf) |
| USNO Prototype Correlator | Dave Boboltz | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2010_DaveBoboltz.pdf) |

## Meeting Outline

- Day 1: Update on new DiFX features, user reports, and discussion
  session on future directions
- Day 2: Workshop on using DiFX, including demonstration of the NRAO
  setup.
- Days 3-5: Developer sandbox time. New features, bug fixing, and task
  allocation/planning

### Planned for Discussion

- The status of DiFX-2.0 and advantages compared to DiFX-1.5.x (Adam
  Deller)
- Legal characters in sources (WB: i.e., slashes are bad! What else?
  What maximum length to enforce?)
- Upper/lower sideband cross correlation (WB: combine with discussion of
  shifted FFT)
- Cluster performance (benchmarking and pitfalls)
- Output file versioning (e.g., managing multiple correlation attempts
  of a single job)
- Mark5B issues
- difx/mpi setup scripts
- Monitoring (visibilities AND performance)
- (partially-)Overlapped FFTs, both for better high lag performance and
  to get an integer number of FFTs into an inconvenient subint length
  (WB)
- Semi-formal "discussion" sessions during the hackathon. Someone stands
  in fronts and directs the discussion about some new feature etc. E.g.
    * Circular to Linear conversion
    * Broadcast of "useful" monitoring info
* Case sensitivity in vex2difx (CP. WB; also applies to other places within DiFX)
* Walter's list of long term DiFX desires / changes:
    * Full VDIF support
    * Support for K5 format
    * Audit of amplitude scaling
    * Within native Mark5: ability for dual-bank playback
    * Documentation: man pages for DiFX programs?
    * Polynomial(l,m) UVW and delay model for wide field case
    * Improved run-time predictor for jobs
    * Investigate whether or not to rereference band frequencies to middle of band
    * (eventual) support for python 3
    * Possible switched-power detection based on autocorrelations
    * shifted FFTs
* Support for clock models and EOPs in Vex file (Cormac)
* Intel Performance Primitives version 7.0: adapting to new installation procedure and directory structure (WB)
* Mark5/cluster configuration (HR,WB)
* JIRA / bug tracking (WB)
* SVN cleanup (CP)
* Generalizing the NRAO system (HR)
* Documentation of mpifxcorr architecture (JM)
* Unit testing,  including model accountability, bug tracking (JM)
* Look for overlaps between difx2fits and difx2mark4 and move into difxio (JM&WB)
* difx pcals into FITS (JM)
