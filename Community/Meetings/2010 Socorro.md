## 2010 DiFX Workshop

As with previous DiFX workshops, the 2010 event will cater to both users
and developers of DiFX. General outline will be as follows:

- Day 1: Update on new DiFX features, user reports, and discussion
  session on future directions
- Day 2: Workshop on using DiFX, including demonstration of the NRAO
  setup.
- Days 3-5: Developer sandbox time. New features, bug fixing, and task
  allocation/planning

## Agenda

**Note: 8:30 AM start on Tuesday!** *Start times on Wed-Fri TBD*

We won't be able to provide breakfast, so please come fed. We'll try to
keep the coffee flowing. The Auditorium should be open by 8:00 AM with
wired and wireless internet availability. Visitors: please sign in at
the front desk when you arrive and sign out when you depart.

**Day 1:** (Monday Nov. 15)

- 9:00 AM Welcome (Walter), meeting preface, around-the-room
  introductions
- 9:15 AM DiFX architecture including DiFX 2.0 developments (Adam)
- 10:00 AM User reports part I (MPIfR (Helge), ATNF (Chris) )
- 10:30 AM Coffee break
- 11:00 AM User reports part II (USNO (David), NRAO (Walter), Curtin
  (Cormac), others?)
- 11:45 AM Real-time GUI correlation demonstration (Walter)
- 12:15 PM Group photo
- 12:20 PM Lunch break
- 1:45 PM Geodetic applications (Roger, Helge)
- 2:30 PM PCals and better accountability for Astronomy and Geodesy
  (John Morgan)
- 3:00 PM Any other contributed reports of general interest, discussion
  of user needs
- 3:30 PM Coffee break
- 4:00 PM Review of 2009 to do list and initial creation of 2010 list
- 4:30 PM Display, explain, update the suggestion box items; start
  discussion on general topics
- 5:00+ PM Disband for the day
- *No scheduled dinner plans*

**Day 2:**

- 8:30 AM Pcals and better model accountability (John Morgan)
- 9:00 AM Delay models in the widefield (John Morgan)
  - Followed by discussion about polynomial in (l,m,t) based uvw, delay
    models
- 9:40 AM Complex sampling, as implemented and some esoteric theory
  (Chris)
- 10:10 AM Coffee break
- 10:30 AM Special DiFX projects
  - eVLBI (Chris)
  - V-FASTR (Walter), followed by discussion on use of STA data for
    system temperature estimation
- 11:30 AM Future of standards (FITS, VDIF and Vex\[2\]) discussion led
  by Walter:
- 12:00 PM Hardware/Software discussion led by Adam:
  - Cluster performance/tuning, hardware/software perils,
    OS/kernel/library gotchas, Mk5 pitfalls, configuration control
- 12:30 PM Lunch at the M Mountain grill (walk up from AOC)
- 1:45 PM Tour of the VLBA correlator
- 2:15 PM Monitoring/control discussion led by Walter/Chris:
  - new performance/cpu/network info (DIFX_DIAGNOSTIC message?),
    standard logging, aggregation/summary?
  - real time monitoring of visibilities, phase cals (inc. demo by
    Chris)
  - Possibility of control of some parameters via difxmessage e.g.
    clocks; accountability
- 3:00 PM Discussion of human interaction led by Walter:
  - Source name allowed characters, length etc
  - Case sensitivity
  - Any rationalizing of parameter names in eg vex2difx
- 3:30 PM Coffee break
- 3:45 PM Discussion/investigation of bug tracking on Trac led by Cormac
- 4:00 PM Discussion of testing led by John Morgan:
  - Unit testing on svn
  - Revision testing for e.g. one reasonably large geodetic correlation
    all the way through both AIPS and fourfit, automated summaries
- 4:30 PM Discussing useful things not currently on SVN or not currently
  general, led by Adam:
  - runmpifxcorr scripts
  - splitting setup into compile and run, better generalization
  - running versioned correlations, storing old correlations
- 4:45 PM Discussion on changing band references and LSB/USB
  conventions, led by Walter:
  - Potential to change all LSB to USB at unpack stage
  - The current perils with LSB
  - Potential for shifted FFTs, totally avoiding aliasing
  - Changing reference frequencies to band center
- 5:00 PM Discussion on the problems of Mark5B, led by Walter
- 5:15 PM Review by hand to-do list, add new requests (Adam will update
  webpage later)
- //This item should be moved up as necessary to ensure it will be done
  as the last item of the day, even if some of the other discussion
  points are moved to following days //
- 5:30 PM End
- *Dinner at Socorro Springs, 7:00 PM (there will be a sign up sheet for
  reservations)*

**Day 3:**

- Hack-a-thon, with initial discussion covering:
  - Getting pcals into FITS
  - Potential for refactoring in difx2fits, difx2mark4
  - Allowing correctly formatted clock models and EOPs in vex file
  - Overlapped FFTs - possibilities and priority
- *Wednesday lunch in Auditorium (reconfiguration of tables needed
  12:00-1:00)*

<!-- -->

       * All workshop attendees should feel free to attend and introduce themselves
    * Hack-a-thon, with initial discussion covering:
      * Auditing/refactoring of amplitude scaling
      * Cleaning up SVN
      * Improving the runtime predictor
    * Tour of electronics lab
    * Hack-a-thon
    * //BBQ at Walter's, 6:30 PM (tentative)//

**Day 4:**

- Doc-a-thon, with focus on:
  - Getting better description of mpifxcorr internals, including buffer
    lengths and layouts, onto the wiki and easier to find
  - Getting Walter's DIFX User's Guide onto svn (versioned) and the wiki
    (latex2html?)
  - Man pages for the various DiFX programs?
  - Doxygen output for mpifxcorr (first complete all methods, then put
    somewhere useful too)
  - Plus a list made at the end of the session of the remaining
    documentation to be done
- Hack-a-thon, with initial discussion covering:
  - Dealing with IPP7
  - Completing VDIF support
  - Should we support K5
  - Should we seriously look at only reading input files at manager and
    transmitting to other nodes

**Day 5:** (Friday Nov. 19)

- Hack-a-thon
- *Colloquium in Auditorium (reconfiguration of tables needed 10:30 to
  12:15)*

<!-- -->

       * Narrowband Imaging Observations of Lyman-Continuum Radiation at z~3 (Alice Shapley)
    * Hack-a-thon
    * Discussion of next meeting

## Suggestions

Please add here any topics you would like to see discussed at the DiFX
user's meeting.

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

<!-- -->

         * Circular to Linear conversion
         * Broadcast of "useful" monitoring info
    * Case sensitivity in vex2difx (CP. WB; also applies to other places within DiFX)
    * Walter's list of long term DiFX desires / changes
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
       * So that a C++ literate student can dive in and make changes with minimal tuition
     * Unit testing (JM)
       * model accountability
       * bug tracking
     * Look for overlaps between difx2fits and difx2mark4 and move into difxio (JM&WB)
     * difx pcals into FITS (JM)

## Participants

<img src="DIFX2010-small.jpg" width="1024" height="652"
alt="DIFX2010-small.jpg" />

| Name | Contact | Institute | Arrival ABQ | Days Attending | Depart ABQ | Comments | Talk Title |
|:-----------------------|:---------------------------------------------------------|:-----------------------------------|:--------------------|----------------|---------------------|----------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Adam Deller | [adeller@nrao.edu](adeller@nrao.edu) | NRAO | 14 Nov 16:55 DL4814 | 1-5 | 20 Nov 17:50 SW2040 | | DiFX developments|
| Walter Brisken | [wbrisken@nrao.edu](wbrisken@nrao.edu) | NRAO | | 1-5 | | | ![DiFX operations at NRAO](20101115_DiFX_Socorro.pdf), ![V-FASTR transient search](20101116_DiFX_VFASTR.pdf), Native Mark5, ![complex sampling theory](20101109_Complex_Sampling.pdf), and ![mixing 32 and 64 bit cluster members](20101116_DiFX_Multiversions.pdf) |
| Cormac Reynolds | [c.reynolds@curtin.edu.au](c.reynolds@curtin.edu.au) | ICRAR | 14 Nov 18:27 UA6416 | 1-5 | 20 Nov 11:31 UA7489 | | <embed src="difx_at_curtin.pdf" class="align-left" /> |
| Chris Phillips | [Chris.Phillips@csiro.au](Chris.Phillips@csiro.au) | CSIRO | 13 Nov 14:29 US2707 | 1-5 | 19 Nov 18:55 UA6462 | | |
| John Morgan | [john.morgan@icrar.org](john.morgan@icrar.org) | ICRAR | | 1-5 | | | <embed src="JMWideField.pdf" class="align-left" /> <embed src="JMGeodesy.pdf" class="align-left" /> <embed src="JMTalk.pdf" class="align-left" /> |
| Roger Cappallo | [rjc@haystack.mit.edu](rjc@haystack.mit.edu) | MIT Haystack | 14 Nov 1640 AA1521 | 1-4 | 18 Nov 1545 AA494 | | <embed src="difx_mk4_marriage_rjc.pdf" class="align-left" /> |
| Geoff Crew | [gbc@haystack.mit.edu](gbc@haystack.mit.edu) | MIT Haystack | 14 Nov 1640 AA1521 | 1-4 | 18 Nov 1545 AA494 | | |
| Helge Rottmann | [rottmann@mpifr-bonn.mpg.de](rottmann@mpifr-bonn.mpg.de) | MPIfR | 9 Nov | 1-5 | 20 Nov | | <embed src="statusreportmpifr.pdf" class="align-left" />,<embed src="socorro_difx.pdf" class="align-left" /> |
| Dave Boboltz | [dboboltz@usno.navy.mil](dboboltz@usno.navy.mil) | USNO | 14 Nov | 1-4 | 19 Nov | | <embed src="DiFX_meeting_Nov2011_dab.pdf" class="align-left" /> |
| Ralph Gaume | [rgaume@usno.navy.mil](rgaume@usno.navy.mil) | USNO | 14 Nov | 1 | 16 Nov | | |
| Nicole Geiger | [ngeiger@usno.navy.mil](ngeiger@usno.navy.mil) | USNO | 14 Nov | 1-4 | 19 Nov | | |
| Stan Kurtz | [s.kurtz@crya.unam.mx](s.kurtz@crya.unam.mx) | UNAM | | 1-2 | | | |
| Craig Walker | [cwalker@nrao.edu](cwalker@nrao.edu) | NRAO | | 1 | | | |
| Amy Mioduszewski | [amiodusz@nrao.edu](amiodusz@nrao.edu) | NRAO | | 1-2 | | | |
| Jayce Dowell | [jdowell@unm.edu](jdowell@unm.edu) | UNM | | 1-5 | | | |
| Miller Goss | [mgoss@nrao.edu](mgoss@nrao.edu) | NRAO | | 1-2 | | | |
| Ken Kellermann | [kkellerm@nrao.edu](kkellerm@nrao.edu) | NRAO | | 1-2 | | | |
| Carolina Acuña Escobar | [anacaros@gmail.com](anacaros@gmail.com) | Universidad Tecnológica de Pereira | 13 Nov 1611 CO2025 | 1-5 | 21 Nov | | |

## Logistics

The 4th developers workshop will be held in [Socorro,
NM](http://www.socorro.com), home of the Domenici Science Operations
Center which runs the VLBA and (e)VLA. Socorro is at high elevation
(4600 ft/1400 m) and can get cold in the winter. Expect high
temperatures around 60F/16C and lows of 20F/-7C. Bring a good jacket.

**This workshop will overlap** with the annual festival of the
[cranes](http://www.friendsofthebosque.org/crane/) at the Bosque del
Apache Wildlife Refuge 20 miles south of Socorro. This means that hotels
will fill up more than usual. If you are a bird fanatic you can take
advantage of this coincidence. Bring binoculars, a really good jacket,
gloves and a hat if you want to enjoy the Bosque!

### VLA tour

Depending on demand we can arrange a tour of the VLA site. I suggest
having this on the Sunday prior to the meeting to provide jet lagged
travelers a means to stay awake.

### Hotels

You might look at the following hotels. I cannot vouch much for quality
and/or price, but I haven't heard terrible things about the following
options:

- [Best Western](http://www.bestwesternnewmexico.com/socorro-hotels/)
  (about 0.8 miles/1.3 km from NRAO)
- [Holiday Inn
  Express](http://www.hiexpress.com/hotels/us/en/socnm/hoteldetail)
  (about 0.8 miles/1.3 km from NRAO)
- [Super
  8](http://www.super8.com/Super8/control/Booking/property_info?propertyId=03975)
  (about 1.2 miles/1.9 km from NRAO)
- NRAO guest house (contact nmreserv@nrao.edu)

### Meals

Several options will be available for eating in Socorro; most will
require driving from the NRAO building to a restaurant. All three listed
hotels above are quite close to [Socorro Springs
Brewery](http://www.socorrosprings.com) and El Sombrero. The hotels
should all provide simple breakfast. A [coffee
shop](http://www.socorrocoffee.com) or
[diner](http://local.yahoo.com/info-20227893-el-camino-restaurant-lounge-socorro)
may be a preferred alternative. My default suggestion for lunches would
be to walk over to the New Mexico Tech cafeteria or up to the M Mountain
Grill. We will probably organize one or two group dinners during the
week. A grocery store is on the way from the hotels to the NRAO building
in case you want more control over your eating.

