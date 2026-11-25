## The Pandemic Years Mini-Workshops

In view of the pandemic, a "mini-series" of virtual short workshops ran in place of a physical DiFX workshop in 2020.

## Individual Workshop Notes

1. **16 Nov 2020:** Migrating from SVN to git: challenges and opportunities ([notes](#workshop1))
2. **01 Dec 2020:** Mixed-polarisation correlation and post-correlation in DiFX ([notes](#workshop2))
3. **28 Jan 2021:** Outputbands: a new way to slice and dice DiFX visibilities ([notes](#workshop3))
4. **19 Feb 2021:** Real-time correlation with DiFX ([notes](#workshop4))

## Workshop 1

Workshop discussed the topic of SVN to GitHub migration, both what could be achieved through automated processes and what could not. It was mostly practical advice for the current efforts which have now passed, so there are no slides provided here.

### Notes

*Compiled by Adam Deller.*

- The DiFX codebase could use a clean-up in conjunction with the
  transition to git.
  - This should involve minimally removing a few large files that are
    used for testing (placing them in a different repo)
  - Another option is to split out a couple of packages that are used
    more widely beyond DiFX itself (potentially mark5access, vdifio,
    codifio)
- It is highly desirable that we retain the email notifications of
  commits after transitioning to git (Greg noted that this is possible,
  but would need to look into how.)
- Documentation of the git workflow to be used will be essential. Greg
  suggests that a 1-page "cookbook" should be provided on the github
  site, for developers to follow.
- Where should we store the binary data for running continuous
  integration tests?
  - Small datasets can test most functionality and could be hosted on
    github.
  - Hosting in a place physically close to where the CI will run
    (california) would be advantageous
  - GPU tests would be done in a more ad hoc way
  - It would be possible to host larger datasets for a more lengthy
    comparison at an individual correlator site and have those (larger)
    tests be run locally in a non-continuous way (at release time, say).
    *Adam's post-meeting note: It would be good to have each of Bonn,
    NRAO, Haystack, and Swinburne (plus of course any other interested
    sites) commit to hosting one larger dataset for infrequent testing.*
- The one-way conversion and history preservation from SVN to git that
  Greg has provided means that it is not necessarily essential to have a
  hard date to work towards for a jump to git. As long as people don't
  habitually have lots of unchecked-in code, anyway. The following
  should be a minimum for a "go-live" making git the primary repo:
  - Testing datasets have been created and are available
  - Documentation on how to check in / push / merge on git is available.
    Ideally this would be on the github page itself.
  - Continuous integration is live
- The SVN site should stay available, read-only, after the transition to
  git is complete. Obviously with a big warning to direct people to the
  new site.
- There should probably be at least one more minor DiFX release prior to
  the transition to git, which would include bugfixes for VGOS complex
  LSB modes, and Jan's outputbands capabilities.
- Propose to have a working group for git transition that identifies
  final structure for git repo, which would report back a proposal at
  one of the future mini-workshops (and via email) for endorsement.
  Proposed members: Greg L. (chair), Adam D., Shaoguang, Chris P. or
  Cormac R., Mark W., Geoff C., a representative from Bonn. Others
  welcome.
- Github accessibility is not consistent in China. Is this a roadblock?

#### Action Items

- All difx-developers to provide Greg L. with github usernames
- Working group membership should be finalised and tasks allocated.
- Adam to follow up with Shaoguang about potential barriers to using
  github in China.

## Workshop 2

| Talk title | Presenter | Slides |
|:-----------|:----------|:-------|
| PolConvert Update | Geoff Crew | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2020_GeoffCrew.pdf) |
| Polarisations in FITS-IDI | Leonid Petrov | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2020_LeonidPetrov.pdf) |
| VGOS Network Issues | John Barrett | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2020_JohnBarrett.pdf) |

### Notes

* drivepolconvert provides simplified interface to underlying polconvert. Should be operator friendly. converting polconvert to python3 in progress and almost complete.

* Some discussion around difference between XY and HV only being important for long baselines - hence not properly distinguished in most connected element arrays or software packages. Also, aan FITS-IDI be modified to allow proper description of mixed pol cases using POLTYP[AB] fields already available in standard? Consult with Eric Greisen.

#### Recommendations arising from discussion

* create a 2.5.4 tag
* then 2.6.2\[3?\]; potential changes might help?
* try using zoom bands
* change the RDBE-G/R2DBE-G (probably the real fix, and is perhaps a config flag change only)

Some discussion on how to get the 4th bullet into the field system... Should capture 2.5.4 for Bonn and USNO to capture state, at least? Then investigate zoom and verify. DiFX 2.6.3 is (testing aside) ready to go, go ahead and put changes into 2.6. Then test that with zoom Then work on the config fix.

How to fix this in the future? Obviously a set of test data. DiFXdiff should be run on captured data. (Do this at Bonn.) Synthetic data generation for testing. GPU program should provide us with some automated tests.

## Workshop 3

| Talk title | Presenter | Slides |
|:-----------|:----------|:-------|
| DiFX Outputbands | Jan Wagner | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2021_JanWagner.pdf) |

### Notes

Integration from outputbands branch into something else (one of: DiFX 2.6, Trunk, 2.7, ALMA-EHT branch) an unresolved question, more exchange later over Slack or other. Further documentation of Outputbands is available [here](https://doi.org/10.5281/zenodo.4319257).

## Workshop 4

| Talk title | Presenter | Slides |
|:-----------|:----------|:-------|
| Real time correlation with the VLBA | Walter Brisken | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2021_WalterBrisken.pdf) |
| Real time correlation with the EVN | Mark Kettenis | [pdf](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/2021_MarkKettenis.pdf) |

### Notes

#### Questions About LBA Talk

* **What about switch routing timeouts caused by one-way streams?** From the sounds of it, some ethernet switches will see L2 routing timeouts if a server never talks (other than responding to ARP requests.) If the switch doesn't know where a MAC addr is, it sends the packet out on all ports. Ouch for high-bandwidth streams. This will happen if the switch L2 routing timeout is less than the sending server's ARP cache timeout. The solution is for the receiving server (recorder) to occasionally send some packets. For a discussion of this issue in general see [Cisco Documentation](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6000-series-switches/23563-143.html)—our problem isn't directly covered, but it's related to the "asymmetric routing" case. Here's a brief VGOS mention of this problem, on slide 28: [2015 VGOS Presentation by Chet Ruszczyk](https://github.com/difx/difx/wiki/Community/Meetings/media/presentations/assets/2015_ChetRuszczyk_Ref.pdf)

* **What's the loss for IP fragmentation of large packets vs sending small packets which are not fragmented?** 10%+ loss for fragmentation (one fragment lost = entire packet lost) vs 0.1% to 0.01% for small packets.

* **What if an antenna fails during the run?** After 1s there is an EOF from vlitebuf, which causes a restart of that antenna at the next scan boundary.

* **Does vlitebuf fill in lost packets with fake invalid packets?** No, difx is OK with jumps in time

* **Why not generate fill packets, then an antenna that fails can return before the end of the scan?** DiFX does need to see an EOF or a packet at the end time or it will hang and not move to the next job. One alternative is to tell vlitebuf what time the end of scan is, so it could EOF at the correct time.

* **Could vlitebuf insert fill pattern rather than an EOF?** EOF is used to let know that scan has ended. But could insert fill pattern up to the end of a file.

* **FUSE file system does support seek, and there is a valid use case for seeking within the circular buffer. So it would be nice to support that.** It's better to not support seek at all than a half-working seek!

#### Questions About EVN Talk

* **MTU?** Don't fragment, that amplifies packet loss. Many networks are actually jumbo-packet clean (!) and if not, the problem is often close to the sender or receiver. JIVE has been using jumbo everywhere for a long time. Jay Blanchard: the VLBA has some tunneling that limits them to 13xx bytes.

#### Notes from LBA Talk

* LBA not really doing eVLBI anymore (after doing quite a bit 10-15 years ago)
* Direct connections from the telescope to the correlator (no intermediary) - wouldn't do that given our time over
* Coped excellently when packet loss was negligible, did not work well at all with moderate to severe packet loss (no robustness)
* Did experiment with hybrid VLBI (recording at the same time as sending and doing real time eVLBI); the lack of robustness at the correlator was an impediment.
* Do use remote recording.
