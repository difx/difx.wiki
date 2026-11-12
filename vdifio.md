# VDIFIO

VDIFIO is a library to create, access and modify headers for VDIF
formatted data. Documentation for the VDIF standard is available at:

<http://www.vlbi.org/vdif/>

## VDIFIO Functions

``` C

int createVDIFHeader(vdif_header *header, int dataarraylength, int threadid, int bits, int nchan,
                     int iscomplex, const char stationid[3]);
```

Populate the values for a vdif header. Memory is assumed to have been
preallocated. All time values (e.g. Epoch) are set to zero - they need to
be set separately. Note that the dataarraylength is the size of the data
portion of the VDIF frame (ie totalframesize minus headersize) and must be
a multiple of 8. VDIFIO adds the 32 byte header size and divides by 8
internally to match the vdif specification. `nchan` must be a power of 2.
A standard (non-legacy) 32 byte header with extended data version 0 is
always created.

Returns non-zero on error.

#### Functions to return header values

``` C
int getVDIFThreadID(const vdif_header *header);
```

Return the thread ID

``` C
int getVDIFFrameBytes(const vdif_header *header);
```

Return the number of bytes occupied by the entire VDIF frame (note
internally VDIF divides this values by 8)

``` C
int getVDIFFrameNumber(const vdif_header *header);
```

Return the current VDIF frame number

``` C
int getVDIFStationID(const vdif_header *header);
```

Return the VDIF station ID

``` C
int getVDIFBitsPerSample(const vdif_header *header);
```

Return the number of bits per sample (note VDIF internally encodes this
-1)

``` C
int getVDIFNumChannels(const vdif_header *header);
```

Return the number of channels in the data array. Note VDIF encodes this
internally as a power of 2

``` C
int getVDIFComplex(const vdif_header *header);
```

Return 1 if data is complex, 0 otherwise

``` C
int getVDIFLegacy(const vdif_header *header);
```

Return 1 if header is legacy format (16byte), 0 otherwise (32byte)

``` C
int getVDIFHeaderBytes(const vdif_header *header);
```

Returns size of VDIF header in bytes (16 or 32).

``` C
int getVDIFFrameInvalid(const vdif_header *header);
```

Return the VDIF frame validity bit

``` C
int getVDIFFrameEpochSecOffset(const vdif_header *header);
```

Return the number of seconds since VDIF Epoch

``` C
int getVDIFEpoch(const vdif_header *header);
```

Return the VDIF Epoch. The Epoch is the number of half years since
1 January 2000 (ie 0 = 2000-01-01, 1 = 2000-07-01, ...). It is stored as a
7 bit field (following the 2026 amendment to the VDIF standard; previously
6 bits), so values 0-127 cover dates up to the end of 2063.

#### Functions to set just one value of a raw header

``` C
void setVDIFFrameNumber(vdif_header *header, int framenumber);
```

Set the VDIF header frame number

``` C
void setVDIFFrameInvalid(vdif_header *header, unsigned int invalid);
```

Set the header validity bit to 0 or 1.

``` C
int setVDIFFrameBytes(vdif_header *header, int bytes);
```

Set the frame size in bytes (internally VDIF stores this a number of
8byte words).

``` C
int setVDIFNumChannels(vdif_header *header, int numchannels);
```

Set the frame number of channels. Internally VDIF stores this as a power
of 2, so `numchannels` must be a power of 2 (enforced with an assert).

``` C
void setVDIFBitsPerSample(vdif_header *header, int nbits);
```

Set the number of bits per sample.

``` C
void setVDIFEpoch(vdif_header *header, int epoch);
```

Set the VDIF Epoch value directly (0-127).

``` C
void setVDIFFrameEpochSecOffset(vdif_header *header, int seconds);
```

Set the seconds since epoch directly.

``` C
int setVDIFThreadID(vdif_header *header, int threadid);
```

Set the frame thread ID.

#### Functions to set/get VDIF header times indirectly

The following functions assume the frame Epoch has already been set
(except obviously setVDIFEpochMJD and setVDIFEpochTime).

``` C
int setVDIFEpochMJD(vdif_header *header, int mjd);
```

Set the VDIF epoch to the largest value on or *before* the given MJD.
Returns an error for dates before 2000. The Epoch wraps (modulo 128)
after 2063.

``` C
int getVDIFEpochMJD(const vdif_header *header);
```

Return the MJD corresponding to the current Epoch.

``` C
int setVDIFFrameMJDSec(vdif_header *header, uint64_t mjdsec);
```

Set the frame time based on the passed "mjd seconds" (seconds since MJD
0, ignoring leapseconds). Does not change the header fraction of a
seconds value (frame number).

``` C
uint64_t getVDIFFrameMJDSec(const vdif_header *header);
```

Returns the frame time in "mjd seconds" (seconds since MJD 0, ignoring
leapseconds). Does not return the fraction of a second value (frame
number).

``` C
int setVDIFFrameMJD(vdif_header *header, int framemjd);
```

Sets the MJD portion of the current frame header. Does *not* set the
current fraction of a day value.

``` C
int setVDIFFrameSecond(vdif_header *header, int seconds);
```

Sets the time of the VDIF header to be `seconds` from UTC 00:00 of the
current header time (ie sets the fraction of a day value of the time and
does not change the day number).

``` C
int getVDIFFrameMJD(const vdif_header *header);
```

Return the MJD day number of the current VDIF frame (incorporating the
current Epoch plus seconds of offset from Epoch).

``` C
int getVDIFFrameSecond(const vdif_header *header);
```

Return the current number of seconds since 00:00UT for the current VDIF
frame time (essentially seconds%86400)

``` C
double getVDIFFrameDMJD(const vdif_header *header, int framepersec);
```

Return the MJD day number and fraction of day current VDIF frame as a
double. Incorporates the current fraction of a second (ie frame number).
Note the precision of storing a MJD as a double gives an accuracy in the
order of 1usec.

``` C
int setVDIFEpochTime(vdif_header *header, time_t time);
```

Set the VDIF Epoch to the largest value on or *before* `time` (in Unix
Epoch). Returns an error for times before 2000. The Epoch wraps (modulo
128) after 2063.

``` C
int setVDIFFrameTime(vdif_header *header, time_t time);
```

Set the VDIF time to the passed *time* (in Unix Epoch). Assume the Epoch
has been set appropriately. Does not change the fraction of a second
value.

``` C
int nextVDIFHeader(vdif_header *header, int framepersec);
```

Increment the VDIF frame number, incrementing seconds since Epoch as
appropriate. `framepersec` needs to be passed to correctly wrap the
frame counter.

``` C
int incrementVDIFHeader(vdif_header *header, int framepersec, int64_t inc);
```

Increment the VDIF frame number by "inc" frames incrementing seconds
since Epoch as appropriate. inc can be negative and the frames will be
reduced by that many frames. `inc` can be larger than a second
(arbitrarily large). No check is done to check the increment does not
overflow the 30bit "seconds" field in the VDIF header. A check is made
to ensure the header is not set to a value before the set Epoch.
`framepersec` needs to be passed to correctly wrap the frame counter.
