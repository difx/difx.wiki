# Mpifxcorr code layout

There are three basic blocks to mpifxcorr; FxManager, Datastream and
Core. The blocks are connected as shown:

[[/media/correlator_architecture.jpg]]

A more detailed description of each of the blocks is given below.

* [FxManager](#fxmanager)
* [Datastream](#datastream)
* [Core](#core)

## FxManager

This shows you the execution of the code from the FxManager's point of
view, and also the memory layout of the main Visibility buffer used by
the FxManager.

<img src="/difx/fxmanager_workflow.png" width="700"
alt="fxmanager_workflow.png" />

<img src="/difx/fxmanager_visbuffer.png" width="700"
alt="fxmanager_visbuffer.png" />

### Buffer information

The FxManager has one buffer of consequence: the Visibility buffer. The
length of this buffer can be set in vex2difx with "visBufferLength = XX"
in the global settings; it appears in the .input file in the line "VIS
BUFFER LENGTH" in the COMMON table at the top of the file.

The depth of the visibility buffer becomes important in jobs with very
large numbers of Core processes. As can be seen in the visbuffer
illustration above, the FxManager can only lock and access a finite
window of time in order to accumulate subintegrations into the correct
Visibility slot. This is constrained to be at most (visBufferLength - 3)
Visibilities, to prevent deadlocking with the thread which writes the
visibilities out. When the FxManager receives a new subintegration, it
first tries to accumulate it into the correct Visibility, if the main
thread already "owns" this Visibility. If the subintegration comes from
a future time (relative to the most recent Visibility locked by the
FxManager main thread), then the main thread will attempt to lock the
following Visibility, until it 1) finds the correct Visibility to
accumulate into, or 2) already owns (visBufferLength-3) Visibilities.

In the latter situation, the main thread has a dilemma. It must either
throw away this latest subintegration, or abandon the oldest Visibility
(which is obviously not yet completely populated with all of its
subintegrations). It chooses the latter, releasing (at least) its oldest
Visibility for the write thread to write out. (It is possible that the
second oldest, third oldest etc Visibility were already complete, in
which case releasing the oldest Visibility actually frees up 2, 3 or
even more slots). When this happens, the following message will appear
in the log:

`Error - data was received which is too recent (scan X, YY sec + ZZZZZZZ ns)! Will force existing data to be dropped until we have caught up`

Later, when the tardy subintegration finally arrives, there will be no
place to put it, since the old Visibility has already been released and
written out. Thus, the FxManager will simply discard it, and the
following message will be seen:

`Error - stale data was received from core XX regarding scan Y, time Z.ZZ seconds - it will be ignored!!!`

Under what circumstances does this problem occur? If the depth of the
Visibility buffer at the FxManager is too small in relation to the
number of Core nodes. Subintegrations are distributed in a round robin
fashion amongst Core nodes, but the time at which they arrive back at
the FxManager is subject to small random variations. An example is
probably useful:

If a correlation has an integration time of 1 second, and a
subintegration time of 100ms, then there will be 10 subintegrations per
integration. Say the visBufferLength is 32. This means that the main
thread of the FxManager can lock at most 32-3 = 29 Visibilities,
corresponding to 290 subintegrations. If a job is run with 100 Core
nodes (each of which has a buffer with 4 subintegrations - this is a
fixed value, see the [core](#core) documentation)
then there are 400 subintegrations sloshing around the processing nodes
at any given time. If one node is a little slow, and has not yet sent a
subintegration from time X seconds, and a different node is already up
to time X + 30 seconds, the manager will run out of buffer space in the
way described above.

## Datastream

The datastream process loads baseband data from a source (file, mark5
module, or network socket) into a big ring buffer. The length of this
buffer is an integer number of "subintegration" lengths (which is itself
an integer number of FFTs). This ring buffer is divided into segments.
There are 3 relevant variables controlling the size and slicing of this
buffer:

SUBINT_NS: The length of a subintegration in nanoseconds (must be an
integer number of FFTs)  
DATA_BUFFER_FACTOR: The number of subintegrations in the data buffer  
NUM_DATA_SEGMENTS: The number of segments which the data buffer is
sliced into  
If the correlation has more than one configuration, the one which would
create the largest data buffer is used.

The ring buffer is shown in more detail as a picture below:

<img src="difx/layout/datastream_databuffer.png" width="700"
alt="difx/layout/datastream_databuffer.png" />

### Controlling the buffer size

The Datastream process has one buffer of consequence; the databuffer
shown in the image above. There are a number of conflicting requirements
which influence a good size for this buffer:

1.  It must fit in memory (obviously)
2.  It should be large enough to allow for some latency as the segments
    are filled
3.  The time duration of an individual segment must be an integer number
    of nanoseconds
    1.  Thus for funny sampling rates, the segment size must be
        carefully chosen
    2.  And for low data rates the segment size cannot be too large,
        otherwise its duration in nanoseconds would not fit in a 32 bit
        int
4.  The size of a segment should be such that the filling method
    (reading from a file, network stream or module) is efficient; this
    typically means not too small, at least ~10 MB
5.  But some limitations with the Mark5 system can conflict with this;
    on certain linux kernels, a read size \>8 MB from a Mark5 module
    will lead to corrupted data

If you start with an appropriate subintegration size, then choosing an
appropriate databufferfactor to match the requirements above is usually
not too hard. However, figuring out a subint size that is also
well-matched to the requirements of the
[core](#core) process can make this
procedure somewhat iterative and challenging.

## Core

A Core has space for 4 complete subintegrations (including baseband data
from all of the telescopes, space for visibilities, metadata including
the time tag, scan number etc). It also has one or more processing
threads which correlate the baseband data and produce the visibilities.
If there are N threads, each thread will process 1/N of the data for
each subintegration.

The Core process sits in a loop, with the main thread receiving
instructions from the FxManager on the timerange it should correlate,
then receiving the baseband data from the Datastreams, then releasing
the subintegration slot to the processing threads to be processed. This
continues until it receives a terminate message from the FxManager. The
processing threads just keep looping through the available
subintegrations, processing their segment and moving on to the next as
fast as they can.

The plot below shows all of the elements of Core:

<img src="difx/layout/core_internals.png" width="700"
alt="difx/layout/core_internals.png" />

Finally, its probably useful to zoom in on the big long "coreresult"
buffer and show the ordering of its contents, which is where the
spectrally averaged auto and cross correlations, weights, calculated "uv
shift" decorrelations, and pcals are accumulated. The processing threads
copy from their local buffer (threadresultbuffer) into this
coreresultbuffer. This coreresultbuffer is accumulated verbatim by the
Visibility object.

<img src="difx/layout/coreresultlayout.png" width="700"
alt="difx/layout/coreresultlayout.png" />
