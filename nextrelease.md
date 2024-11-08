# The current version of DiFX is 2.8.1.

# Plans for the next release

### The next new-feature version of DiFX will be 2.9.0

[Next Release of DiFX](https://github.com/difx/difx/discussions/45)

**To Do Before Branching**

- Fixes that should be considered for inclusion:
  - difx2mark4 for VGOS (Jan, John, ...)
  - vdifsim double sideband complex (Walter)
  - mpifxcorr: non-power-of-two channels / exposemultiplexedframebytes (Mike, Walter, Adam, ...) COMPLETE? but not yet merged
- Tests to be done:
  - amplitude when correlating real vs. complex data (Walter, Mike, ...)  MOSTLY DONE
  - three channel test for vdifsim and mpifxcorr (exposemultiplexedframebytes)  TEST SUCCESSFUL
- New code to be considered for inclusion:
  - mk6daemon (Helge): Comment from Helge: this will not go into the 2.9 release. 
  - mark6meta (Helge): code changes done in feature/mark6meta. Issued a pull request to Walter B.
- Other updates as appropriate:
  - install-difx (change VERSION from "trunk" to "dev") and setup.bash (remove 'trunk' avoid confusion)
  - wiki : change layout for better experience
  - documentation : can co-exist in doc/userguide and doc/sources for a while, I can synchronize the content with the readthedoc before our group familiarize ourselves with the current document hosting process
- Update Changelogs (all developers)
- Document release process  MOSTLY DONE
- Re-release a couple of real data test sets with updated reference results and descriptions of how to correlate
  - maybe we need one more repo named difx/difx-test which will import as a submodule in difx
  - the raw data maybe can store in https://zenodo.org/ (50GB)
- Prepare the announcement
  - Major changes
  - Migration to git ; were to find old releases
  - Use the github issues system
  - Move to just difx-users list (stop the difx-developers list)

**Release Process**
1. Email difx-developers to note pending release with proposed timescale
2. Merge remaining changes into dev
3. Update version numbers and dependency version numbers in configure.ac files
4. Fork dev to create release branch
5. Email difx-developers and difx-users to request testing
6. Perform testing and bug fixing on release branch
7. Merge release branch changes to dev
8. Merge release branch changes to main
9. Tag main (which should equal dev) as the release (Target date: Oct 31, 2024)
10. Delete the release branch
11. Update version numbers in configure.ac files and start new entries in ChangeLog files
12. Email difx-developers and difx-users to notify release

**New Features**

**Timeline**

**User-requested features to consider for development**

- onlyZoom option (do not correlate any non-zoom-bands)
- mpifxcorr/checkmpifxcorr : check and warn if frequencies are not
  integer Hz
- difxcalc : verify supplied EOPs bracket the observation

## Recent Releases

### DiFX 2.8 series

**Timeline**

- DiFX 2.8 was branched on Nov 4, 2022
- DiFX 2.8.1 was tagged on Mar 22, 2022 and announced on Mar 29, 2022

**Significant Changes**

- Output bands
- Python3
- vex2 support
- See [DiFX 2.8.1](/difx/changelog) for more details

### DiFX 2.6 series

**Timeline**

- Branching was performed on Mar 8, 2019
- DiFX 2.6.1 was tagged on July 29, 2019
- DiFX 2.6.2 was tagged on Sep 11, 2020

**Significant Changes**

- Much improved Mark6 support
- Improved support for various VDIF data varieties
- See [DiFX 2.6.1](/difx/changelog) for more details
- See [DiFX 2.6.2](/difx/changelog) for bugs fixed since 2.6.1

### DiFX 2.5 series

**Timeline**

- DiFX-2.5 branch date: Tue May 16, 2017 (completed)
- install-difx tool, genipppc, setup\* updated for 2.5 Branch: ?
- Draft release notes completed on wiki: mid June
- Proposed release (tag as 2.5.1, email difx-users): mid July, 2017,
  pending no problems
- DiFX 2.5.2 was tagged on Mar 23, 2018 and released Mar 26, 2018
- Work is underway for a 2.5.4 tag to support certain VGOS needs (Mar
  22, 2021).

**Process**

"To keep things moving I propose to set May 16 as the date of branching
DiFX 2.5. I'd be happy to do the initial branching using the same
approach used previously. However, I'd like to move to using a more
traditional Branch/Tag approach than we've used in the past when we come
to generating the released version. The DiFX-2.5 branch would be exactly
that -- a living branch with a hopefully small level of activity (bug
fixes primarily). This is where testing of the branch prior to release
would occur. Then when we are happy with the state we tag the current
DiFX-2.5 branch, immediately calling the result DiFX-2.5.1. A future
DiFX-2.5.2 would come from a separate tag on the DiFX-2.5 branch after
further fixing." (email from Walter, 20170427)

**Branching status (20170516)**

The master tag area in SVN is:
<https://svn.atnf.csiro.au/difx/master_tags/DiFX-2.5/>

There are a few things maybe not yet complete:

1\. A couple scripts probably need updates. These were copied straight
from the DiFX-2.4 master tag. The scripts are: genipppc install-difx
setup.bash setup.csh . I'm not sure who is maintaining these scripts
these days. Perhaps coordiate via reply to this message if you are
willing to step up and do it. Specifically, install-difx will need to
support some new modules (see below).

2\. The difxbuild script (used by NRAO/LBO and USNO) needs updates
still. I'll get to that and start testing a full check out shortly.

3\. Several new modules are in 2.5 that were not in 2.4. These are:
difxcalc11, dirlist, mark6sg, mark6meta, polconvert, datasim, autozoom .
I've put these into the appropriate area in the 2.5 release. It is
possible there are other modules that should be included in DiFX 2.5.
Have I missed any?

4\. There still might be an issue with difx2fits that needs fixing. I'll
look into that sooner rather than later.

Note that in theory the trunk repository is open for new development. It
might make sense to avoid making radical changes to trunk until the
2.5.1 release actually happens just to simplify keeping the 2.5 branch
and trunk in sync. When development resumes on trunk, please take the
opportunity to update ChangeLogs and the version in configure.ac as
appropriate.
