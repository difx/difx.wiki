# 5th DiFX Meeting (2011, Haystack)

The next DiFX users meeting will be held at Haystack Observatory, from
the 5th through the 9th of December. This is the fifth in a [series of
meetings](/difx/meetings) of users and developers of the [DiFX](/difx/)
software correlator. If you have any questions about this meeting,
please contact Roger Cappallo (rjc@haystack.mit.edu) or Heidi Johnson
(hjohnson@haystack.mit.edu).

![Group Photo](./media/2011_haystack_groupphoto.jpg)

## Registration

If you are interested in attending the meeting, please
[register](http://www.haystack.mit.edu/tech/vlbi/difx/).

The current list of registrants can be found
[here](http://www.haystack.mit.edu/tech/vlbi/difx/list_registered.html).

## Accommodation

Attendees should book their own accommodation. Hotel information can be
found [here](hotelinfo).

## Meeting Location

The meeting will be held at the [MIT Haystack
Observatory](http://www.haystack.mit.edu/). Directions to the site can
be found [here](http://www.haystack.mit.edu/site/directions.html).

## Transportation

Air travelers will generally fly into Logan Airport in Boston (BOS),
which is about an hour from the observatory. The Manchester airport
(MHT, in New Hampshire) is smaller and somewhat nicer, but it is
serviced by fewer airlines. It is about 45 minutes from Haystack, and
about 25 minutes from the Hotel 6 in Nashua. There is no public
transportation to the observatory, so a rental car is recommended.

## Meeting Outline

The broad outline of the meeting is as follows:

The first two days will consist of a users meeting with talks
involving:  
\* Comparison of progress to last years "to-do" list (developers)  
\* Updates on new and planned capabilities (developers)  
\* Demonstrations of difx or ancillary program usage
(users/developers)  
\* Tuning your cluster and MPI for performance (users/developers)  
\* Updates on sites/installations/production issues (users)  
\* Science results (users)  
followed by approximately 3 days of development work by the code
contributors.

If there are any specific issues you would like to see discussed at the
users meeting, please send an email to Roger with your suggestion(s) or
update the list below...

Suggested topics of discussion/development:

- VDIF support (WB)
- Amplitude calibration based on antenna beam models (WB/JM)
- DiFX 2.0.2 release (if not yet complete) (WB)
- Version numbering (WB)
- Configuration management and self-test techniques (WB)
- The "trac" bug tracking system: show everyone how to use it and go
  through existing bugs, possibly reprioritize or fix on the spot
- Infiniband - user experiences, quirks, and performance optimization

## Agenda

In the mornings we will provide a light breakfast, so if you desire
something more hearty than a few pastries and fruit, please come fed.
Each day lunch will be provided, and we plan to have coffee, tea, and
snacks at the breaks.

**Day 1: (Monday - December 5th)**

- 0900 Welcome, meeting logistics, around-the-room introductions -
  *Roger Cappallo*
- 0915 [DiFX overview](https://github.com/difx/difx/wiki/media/deller_difx_overview.pdf) - *Adam Deller*
- 1015 User site reports
  - [MPIfR](https://github.com/difx/difx/wiki/media/haystack2011agenda/rottmann_mpifr_status.pdf) -
    *Helge Rottmann*

<!-- -->

- 1045 Coffee break
- 1100 User site reports (continued)
  - [LBA](https://github.com/difx/difx/wiki/media/haystack2011agenda/phillips_lba_status.pdf) - *Chris
    Phillips*
  - [VLBA](https://github.com/difx/difx/wiki/media/haystack2011agenda/brisken_nrao_status.pdf) - *Walter
    Brisken*
  - [US Naval Observatory](https://github.com/difx/difx/wiki/media/haystack2011agenda/boboltz_usno_status.pdf) -
    *Dave Boboltz*
  - [Haystack Observatory](https://github.com/difx/difx/wiki/media/haystack2011agenda/cappallo_haystack_status.pdf) -
    *Roger Cappallo*
- 1200 Lunch
- 1300 DiFX-enabled Science
  - [mm VLBI, ALMA phasing, and the EHT](https://github.com/difx/difx/wiki/media/haystack2011agenda/doeleman_eht.pdf) - *Shep Doeleman*
  - [Fast transients](https://github.com/difx/difx/wiki/media/deller_vfastr.pdf) - *Adam Deller*
- 1430 [Using DiFX on oversampled ASKAP data](https://github.com/difx/difx/wiki/media/haystack2011agenda/phillips_askap.pdf) - *Chris Phillips*
- 1500 Tea
- 1530 New systems related to difx
  - [VLBI2010](https://github.com/difx/difx/wiki/media/haystack2011agenda/niell_vlbi2010.pdf) - *Arthur
    Niell*
  - [Mark 6](https://github.com/difx/difx/wiki/media/haystack2011agenda/whitney_mark6.pdf) - *Alan
    Whitney*
- 1630 [Amplitude calibration based on antenna beam models](https://github.com/difx/difx/wiki/media/haystack2011agenda/brisken_beams.pdf) - *Walter Brisken*
- 1700 Adjourn
- 1800 Conference dinner at the [Gibbet Hill
  Grill](http://www.gibbethillgrill.com/) in Groton

**Day 2: (Tuesday - December 6th)**

- 0900 Technical Developments
  - [Calibration with pulse cal tones](https://github.com/difx/difx/wiki/media/haystack1112.pdf) - *John
    Morgan*
  - [Calc](https://github.com/difx/difx/wiki/media/haystack2011agenda/gordon_calc.pdf) - *David Gordon*
  - [Delay models and imaging](https://github.com/difx/difx/wiki/media/haystack2011agenda/brisken_delay_model.pdf) - *Walter
    Brisken*
  - [Multi-field Correlation](https://github.com/difx/difx/wiki/media/deller_multifield.pdf) - *Adam
    Deller*
- 1030 Coffee break
- 1100 Technical developments (continued)
  - [difxdb: difx database infrastructure](https://github.com/difx/difx/wiki/media/haystack2011agenda/rottmann_difxdb.pdf) -
    *Helge Rottmann*
  - [Wideband VLBI](https://github.com/difx/difx/wiki/media/haystack2011agenda/crew_wideband.pdf) -
    *Geoff Crew*
  - [DiFX GUI development at USNO](https://github.com/difx/difx/wiki/media/haystack2011agenda/spitzak_gui.pdf) - *John Spitzak*

<!-- -->

- 1200 Lunch
- 1300 Data format discussions
  - [VDIF support](https://github.com/difx/difx/wiki/media/deller_vdif_support.pdf) - *Adam Deller*
  - [Multibit data](https://github.com/difx/difx/wiki/media/haystack2011agenda/phillips_multibit.pdf) -
    *Chris Phillips*
- 1400 Fabric discussions
  - Infiniband - *Kevin Dudevoir*
  - 10 gigabit Ethernet
- 1500 Tea
- 1530 Cluster performance & fine tuning - *open discussion*
- 1545 [HOPS developments](https://github.com/difx/difx/wiki/media/haystack2011agenda/cappallo_hops.pdf) - *Roger
  Cappallo*
- 1615 Trac bug tracking system; review of existing bugs
- 1630 Review and revision of last year's todo list
- 1700 Adjourn

<!-- -->

- *No scheduled dinner plans*

**Day 3: (Wednesday - December 7th)**

- 0900 DiFX 2.0.2 release; version numbering - *Walter Brisken*
- 0920 [Demonstration of Martin Ettl's automatic code check service](https://github.com/difx/difx/wiki/media/haystack2011agenda/brisken_ettl_eservice.pdf) - *Walter
  Brisken*
- 0945 Hack-a-thon
- 1030 Coffee break
- 1100 Hack-a-thon continues
- 1200 Lunch
- 1300 [RFI mitigation for VLBI, phased and focal plane arrays](https://github.com/difx/difx/wiki/media/haystack2011agenda/wagner_rfi.pdf) - *Jan Wagner*
- 1330 Hack-a-thon continues
- 1500 Tea
- 1530 Hack-a-thon continues
- 1700 Adjourn
- 1800 *Everyone is cordially invited over to Roger's house in Groton,
  for drinks and dinner*

**Day 4: (Thursday - December 8th)**

- 0900 Doc-a-thon
- 1030 Coffee break
- 1100 Doc-a-thon continues
- 1145 Discussion of next meeting venue, date, and content
- 1200 Lunch
- 1300 Doc-a-thon or Hack-a-thon, as needed
- 1500 Tea
- 1530 resume
- 1700 Adjourn
- *No scheduled dinner plans*

**Day 5: (Friday - December 9th)**

- 0900 Hack-a-thon
- 1030 Coffee break
- 1100 resume
- 1200 Lunch
- 1300 resume
- 1500 Tea
- 1530 resume
- 1700 End of meeting

