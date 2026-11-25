# 17th DiFX Meeting (2026, Perth)

<!-- TODO Mars go through this -->

The 17th DiFX Users and Developers meeting was held on 9th - 13th November 2026 in Perth, Australia. The first two days were targeted at users of DiFX, with structured presentations giving updates for DiFX and related software and methods. The next three days were more of an unstructured development sprint with the core team. 

The host was CSIRO, who supported the event at their Kensington site. A smaller number of attendees joined via Zoom for various parts.

## Attendees

![Group Photo](https://github.com/difx/difx/wiki/Community/Meetings/media/2026_perth_groupphoto.jpg)

## Presentations

|**Session**|**Presenter(s)**|**Slides**|
|:--|:--|:--|
| Introduction | Cormac Reynolds, Adam Deller ||
| DiFX Overview | Adam Deller ||
| DiFX Demo | Cormac Reynolds ||
| DiFX at NRAO | Walter Brisken ||
| DiFX at ATNF | Cormac Reynolds ||
| DiFX User Reports |||
| CASSOWARIES: Developing an Automated Workflow for Commensal Wide-field VLBI with the LBA | Emmy Escott ||
| Radiotelescopes in China: Current Developments and Perspectives for VLBI Correlation | Quan Guo ||
| Data correlation in the Lunar Orbit VLBI Experiment | Juan Zhang ||
| RADIOBLOCKS for Accelerated Data Transport and Correlation | Mark Kettenis ||
| RADIOBLOCKS: What Does 10M Euro in EU funding do for Radio Astronomy | Marjolein Verkouter ||
| GPU DiFX | Adam Deller ||
| SFXGPU | Aard Keimpema ||
| BIGCAT | Chris Phillips ||
| GPU DiFX Demo | Adam Deller ||
| Spacecraft Tracking Experiments Using the LBA | Dongjin Kim ||
| Contributing to DiFX: A Practical Git Workflow from Local Development to Pull Requests | Shaoguong Guo ||

## Meeting summary

Below is a synopsis of the major meeting outcomes.  Views expressed are those of Walter Brisken, but with input taken from a few others.


This usually-annual gathering was hosted by CSIRO in Perth, Australia, Nov 9-13, 2026.  20 folks attended in person and 13 attended remotely, possibly the largest DiFX gathering to date.  Following recent tradition the first two days largely consisted of presentations and discussions of interest to both users and developers, while the final 3 days were largely dedicated to developer activities.  In addition to die-hard DiFX folks, three hardy developers of JIVE's SFXC software correlator were also present.  Increasingly, the DiFX and SFXC folks have worked together to share ideas and pool resources where relevant.

The workshop program can be found at https://www.atnf.csiro.au/events/meeting/17th-difx-users-and-developers-meeting-2026-program/ .  Presentation material for most or all of these presentations will be made available.

Below are some specific outcomes and more general themes that I observed at the meeting:

* Porting of both DiFX and SFXC code to run on GPUs is making excellent progress with both becoming viable for a wide range of use cases in the near future.  There was considerable sharing of ideas of optimizations as well as convergent thinking.  A bit aspect of GPU programming is "fusing of kernels", meaning combining multiple logical functions into one, and doing so with minimal use of conditional (e.g., "if") statements.  Arising from some of this work are plans to refactor some of the CPU code to be more GPU like.  In addition to aiding the GPU integration this will be an opportunity to simplify the CPU code base.  A specific case of this is more streamlined handling of lower sideband data.
* A set of static analysis tools has been set up to run on the DiFX code base.  This has found hundreds of issues.  Just one or two of the issues ended up being something that realistically could affect the outcome and none of those would have affected science data.  The vast majority were in the following categories: warnings about not checking if memory allocation succeeded, some performance related issues (in portions of code that are not performance critical), spelling errors, unused variables, and similar things.  While most of these are non critical, some effort was made to resolve some of them.
* AI code review has become a very useful tool.  Beyond the static analysis tools, the AI tools seem can report on deviations against intent and inconsistencies across disparate parts of the code base.  While fewer total issues were found, the ones that were are more likely to be worth investigating.  Follow-up on these issues will be a continuing effort.
* AI code generation has been demonstratably powerful.  It was used in two ways during the DiFX meeting: help with merging of development branches and translating code from one language (FORTRAN) to another (Python).  I had first hand view at the later and it was quite remarkable.  With a fairly simple prompt and a request to make a minor change to the program at the same time, a single python file was created that worked the first time.  The number of source lines of code was reduced and two old libraries are no longer needed. 
* Advanced DSP algorithms within DiFX were discussed a bit.  In particular zero-padded FFTs and overlapped FFT windows are now slated for development as time permits.  These options can increase sensitivity of the correlator for correlated signals with large relative delay.  The SFXC correlator has some of these features implemented already.  Having the SFXC developers in the room made these conversations more useful.
* During the meeting some code that allows for processing of VGOS data to be merged into the DiFX development branch.  This clears the way for VGOS users to use a non-ancient version of DiFX and for the same version of DiFX to be used by all DiFX users.
* At this meeting it was decided that certain features would be removed from the DiFX software suite.  In particular, support for three baseband data formats was removed (none of these were ever fully implemented), support for the long retired V-FASTR program was removed, and removal of support for correlation off of Mark5 units was started.
* Due to the large number of changes, especially support for GPUs, it was determined that the next major released version will be dubbed DiFX 3.0.  The pacing item for this release will be completion of some GPU code.  Because of the large number of new features, removed features, and analysis-based issue identification, this release will need to go through significant testing before release.
* In support of testing, the DiFX (and SFXC) developers will be curating test data sets.  Some of this will be real data spanning a range of arrays and configurations, and some will be synthetic data with well understood properties.  Given that a major release is likely coming soon that will demand significant testing, this collection of test data is more important than ever.
* Significant effort was made to clean up the project wiki and sort through documentation of various degrees of completeness and currency.
