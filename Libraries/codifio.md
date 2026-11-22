# CODIFIO

CODIFIO is a library to create, access and modify headers for CODIF
formatted data. It was derived from [VDIFIO](vdifio) and follows the same
style of interface; however, note that many of the "tricks" used in VDIF headers are not used (2^N, N-1 etc). Documentation for the CODIF standard is available at:

*Placeholder: link to the CODIF specification.*

This page documents the header functions declared in codifio.h. The
utility programs distributed with the library are listed at the end but are
not yet documented.

## Usage

```c
#include <codifio.h>
```

Compile and link using pkg-config:

```sh
cc myprog.c $(pkg-config --cflags --libs codifio)
```

**Return values:** functions returning int that set or modify a header
return CODIF_NOERROR (0) on success and CODIF_ERROR (1) on failure.
Functions that read a header field return the field value.

> **Note:** the time functions (other than setCODIFEpochMJD and
> setCODIFEpochTime) assume the header Epoch has already been set.

> **Note:** unlike VDIF, the CODIF frame length stored in the header
> *excludes* the 64-byte header. getCODIFFrameBytes and setCODIFFrameBytes
> work with the size of the data portion only.

### Constants

| Constant | Value | Description |
|---|---|---|
| CODIF_HEADER_BYTES | 64 | Size of a CODIF header in bytes. |
| CODIF_SYNC | 0xFEEDCAFE | CODIF sync word. |
| CODIF_MAX_THREAD_ID | 65535 | Largest thread ID. |
| CODIF_NOERROR | 0 | Success return value. |
| CODIF_ERROR | 1 | Failure return value. |

## Header layout

The header is 64 bytes, made up of eight 64-bit words, and is defined as
the codif_header struct.

| Word | Field | Bits | Description |
|---|---|---|---|
| 0 | frame | 32 | Frame number within the current period. |
| 0 | seconds | 32 | Seconds since the Epoch. |
| 1 | epoch | 8 | Epoch, in half years since 1 January 2000 (see below). |
| 1 | nbits | 8 | Bits per sample (per complex component for complex). |
| 1 | power | 1 | (Atypical) - data not voltage. Usually total power. |
| 1 | invalid | 1 | Set if data in frame is invalid. |
| 1 | iscomplex | 1 | Set if the data are complex. |
| 1 | calEnabled | 1 | Noise diode enabled during frame|
| 1 | representation | 4 | Sample representation. 0 offset-binary, 1 2's complement, 2 IEEE floating point|
| 1 | version | 5 | CODIF version (currently 3 supported) |
| 1 | protocol | 3 | Always 7 - aligns with VDIF version number |
| 1 | reserved | 16 | Reserved. |
| 1 | period | 16 | Period in seconds over which an integer number of frames occurs. |
| 2 | threadid | 16 | Thread ID. |
| 2 | groupid | 16 | Group ID. |
| 2 | secondaryid | 16 | Secondary ID. |
| 2 | stationid | 16 | Station ID (2-character code). |
| 3 | nchan | 16 | Number of channels. |
| 3 | blocklength | 16 | Sample block length (units of 8 bytes) |
| 3 | framelength8 | 32 | Size of the data portion of the frame (excluding the header) divided by 8. |
| 4 | totalsamples | 64 | Total number of time samples per period. |
| 5 | sync | 32 | Sync word (CODIF_SYNC). |
| 5 | metaid | 16 | Metadata ID |
| 5 | meta1 | 16 | Metadata. |
| 6 | meta2 | 64 | Metadata. |
| 7 | meta3 | 64 | Metadata. |

The Epoch is the number of 6 month blocks since 1 January 2000
(i.e. 0 = 2000-01-01, 1 = 2000-07-01, …). It is stored as an 8-bit field,
so values 0–255 cover dates up to the end of 2127.

## Creating a header

### createCODIFHeader

```c
int createCODIFHeader(codif_header *header, uint32_t dataarraylength, uint16_t threadid,
                       uint16_t groupid, uint8_t bits, uint16_t nchan, 
                       uint16_t sampleblocklength, uint16_t period, uint64_t totalsamples,
                       int iscomplex, char stationid[3], uint16_t secondaryid);
```

Populates all the values of a CODIF header. Memory is assumed to have been
preallocated. All time values (Epoch, seconds and frame number) are set to
zero and need to be set separately. The sync word is set to CODIF_SYNC, the
version to 3 and the representation to 1. 

- header — header to fill
- dataarraylength — size of the data portion of the frame in bytes
  (excluding the header); must be a multiple of 8
- threadid — thread ID
- groupid — group ID
- bits — bits per sample
- nchan — number of channels; must not be 0
- sampleblocklength — sample block length
- period — period in seconds
- totalsamples — total number of time samples per period
- iscomplex — non-zero for complex data, 0 for real
- stationid — 2-character station code
- secondaryid — secondary ID

Returns CODIF_ERROR if dataarraylength is not a multiple of 8 or nchan is 0.

## Reading header fields

| Function | Returns |
|---|---|
| uint16_t getCODIFThreadID(const codif_header *header) | Thread ID. |
| uint16_t getCODIFGroupID(const codif_header *header) | Group ID. |
| uint16_t getCODIFSecondaryID(const codif_header *header) | Secondary ID. |
| uint16_t getCODIFStationID(const codif_header *header) | Station ID. |
| uint64_t getCODIFFrameBytes(const codif_header *header) | Size of the data portion of the frame in bytes, excluding the header. |
| uint8_t getCODIFHeaderBytes(const codif_header *header) | Header size in bytes (always 64). |
| uint32_t getCODIFFrameNumber(const codif_header *header) | Frame number within the current period. |
| uint8_t getCODIFBitsPerSample(const codif_header *header) | Bits per sample. |
| uint16_t getCODIFNumChannels(const codif_header *header) | Number of channels. |
| uint16_t getCODIFSampleblockLength(const codif_header *header) | Sample block length. |
| uint16_t getCODIFPeriod(const codif_header *header) | Period in seconds. |
| uint64_t getCODIFTotalSamples(const codif_header *header) | Total number of samples per period. |
| int getCODIFComplex(const codif_header *header) | 1 if the data are complex, 0 otherwise. |
| int getCODIFFrameInvalid(const codif_header *header) | The frame invalid bit. |
| int getCODIFIsPower(const codif_header *header) | The power (atypical) bit. |
| int getCODIFCalEnabled(const codif_header *header) | The cal enabled bit. |
| uint8_t getCODIFRepresentation(const codif_header *header) | Sample representation. |
| uint8_t getCODIFProtocol(const codif_header *header) | Protocol - always 7. |
| uint8_t getCODIFVersion(const codif_header *header) | CODIF version. |
| uint32_t getCODIFSync(const codif_header *header) | Sync word. |
| uint32_t getCODIFFrameEpochSecOffset(const codif_header *header) | Seconds since the Epoch. |
| uint8_t getCODIFEpoch(const codif_header *header) | The Epoch. |

### Frame rate

These calculate the frame rate from the header fields (frame size, bits per
sample, number of channels, complex flag, total samples and period).

| Function | Returns |
|---|---|
| uint32_t getCODIFFramesPerPeriod(const codif_header *header) | Number of frames per period. |
| int getCODIFFrameperperiod(const codif_header *header) | Older name for getCODIFFramesPerPeriod, kept for compatibility. |
| double getCODIFFramepersec(const codif_header *header) | Number of frames per second (frames per period divided by the period). |

## Setting header fields

These set a single field of a raw header.

| Function | Description |
|---|---|
| void setCODIFFrameNumber(codif_header *header, int framenumber) | Sets the frame number. |
| void setCODIFFrameInvalid(codif_header *header, unsigned int invalid) | Sets the invalid bit to 0 or 1. |
| void setCODIFCalEnabled(codif_header *header, unsigned int calEnabled) | Sets the cal enabled bit. |
| void setCODIFIsPower(codif_header *header, unsigned int power) | Sets the power bit. |
| int setCODIFFrameBytes(codif_header *header, int bytes) | Sets the size of the data portion of the frame in bytes, excluding the header (stored internally as a number of 8-byte words). |
| int setCODIFNumChannels(codif_header *header, int numchannels) | Sets the number of channels. |
| void setCODIFBitsPerSample(codif_header *header, int nbits) | Sets the number of bits per sample. |
| void setCODIFRepresentation(codif_header *header, int representation) | Sets the sample representation. |
| void setCODIFSampleblockLength(codif_header *header, int sampleblock) | Sets the sample block length. |
| void setCODIFPeriod(codif_header *header, uint32_t period) | Sets the period in seconds. |
| void setCODIFVersion(codif_header *header, int version) | Sets the CODIF version. |
| int setCODIFThreadID(codif_header *header, int threadid) | Sets the thread ID. |
| int setCODIFGroupID(codif_header *header, int groupid) | Sets the group ID. |
| void setCODIFEpoch(codif_header *header, int epoch) | Sets the Epoch directly (0–255). |
| void setCODIFFrameEpochSecOffset(codif_header *header, int seconds) | Sets the seconds since the Epoch directly. |

## Time functions

### Epoch

#### setCODIFEpochMJD

```c
int setCODIFEpochMJD(codif_header *header, int mjd);
```

Sets the Epoch to the largest value on or *before* the given MJD. Returns
CODIF_ERROR for dates before 2000. The Epoch wraps (modulo 256) after 2127.

#### setCODIFEpochTime

```c
int setCODIFEpochTime(codif_header *header, time_t time);
```

Sets the Epoch to the largest value on or *before* the given time (Unix
time). Returns CODIF_ERROR for times before 2000. The Epoch wraps (modulo
256) after 2127.

#### getCODIFEpochMJD

```c
int getCODIFEpochMJD(const codif_header *header);
```

Returns the MJD corresponding to the start of the current Epoch.

### Frame time

#### setCODIFFrameMJD

```c
int setCODIFFrameMJD(codif_header *header, int framemjd);
```

Sets the MJD (day number) of the frame. Does *not* change the time of day.

#### getCODIFFrameMJD

```c
int getCODIFFrameMJD(const codif_header *header);
```

Returns the MJD day number of the frame (the Epoch plus the seconds
since the Epoch).

#### setCODIFFrameMJDSec

```c
int setCODIFFrameMJDSec(codif_header *header, uint64_t mjdsec);
```

Sets the frame time from "MJD seconds" (seconds since MJD 0, ignoring leap
seconds). Does not change the frame number.

#### getCODIFFrameMJDSec

```c
uint64_t getCODIFFrameMJDSec(const codif_header *header);
```

Returns the frame time in "MJD seconds" (seconds since MJD 0, ignoring leap
seconds). Does not include the frame number.

#### setCODIFFrameSecond

```c
int setCODIFFrameSecond(codif_header *header, int seconds);
```

Sets the frame time to the given number of seconds after 00:00 UT on the
current frame day, i.e. sets the time of day without changing the day
number.

#### getCODIFFrameSecond

```c
uint32_t getCODIFFrameSecond(const codif_header *header);
```

Returns the number of seconds since 00:00 UT of the frame time
(essentially the seconds field modulo 86400).

#### setCODIFFrameTime

```c
int setCODIFFrameTime(codif_header *header, time_t time);
```

Sets the frame time to the given time (Unix time). Does not change the frame
number.

#### getCODIFFrameDMJD

```c
double getCODIFFrameDMJD(const codif_header *header, double framepersec);
```

Returns the MJD of the frame, including the fraction of a day, as a double.
Includes the fraction contributed by the frame number. If the number of
frames per second (framepersec) is 0, it is calculated from the header.
Storing an MJD as a double gives a precision of about 1 µs.

#### CODIFframe2mjd

```c
double CODIFframe2mjd(const codif_header *header, int sec, int frame, double framepersec);
```

Returns the MJD, as a double, of the given seconds since the Epoch (sec) and
frame number (frame), using the Epoch from the header. If the number of
frames per second (framepersec) is 0, it is calculated from the header.

### Stepping through frames

#### nextCODIFHeader

```c
int nextCODIFHeader(codif_header *header, int frameperperiod);
```

Increments the frame number by one. When the frame number reaches the
number of frames per period, it is reset to zero and the seconds since the
Epoch are advanced by the period. If the number of frames per period
(frameperperiod) is 0, it is calculated from the header.

#### incrementCODIFHeader

```c
int incrementCODIFHeader(codif_header *header, int frameperperiod, int64_t inc);
```

Increments the frame number by the given number of frames (inc). Each time
the frame number wraps, the seconds since the Epoch are advanced (or, for a
negative increment, reduced) by the period. The increment can be negative,
and can be larger than one period. If the number of frames per period
(frameperperiod) is 0, it is calculated from the header.

If the result would be before the Epoch, CODIF_ERROR is returned and the
header is left unchanged.

> **Note:** no check is made that the increment does not overflow the
> 32-bit seconds field in the header.

## Utility functions

### ymd2mjd

```c
int ymd2mjd(int yr, int mo, int day);
```

Returns the MJD of the given year, month and day.

### ymd2doy

```c
int ymd2doy(int yr, int mo, int day);
```

Returns the day of year of the given year, month and day.

### wordswap

```c
static inline uint64_t wordswap(uint64_t a);
```

Returns a with its two 32-bit halves swapped.

## Utility programs

The following programs are distributed with codifio but are not yet
documented here.

| Program | Description |
|---|---|
| codifsum | SUmarises a CODIF file |
| codif_dumpheaders | Print CODIF header values |
| fixcodif | Change various values of the CODIF headers in a file (in place) |
| codif_write | Read CODIF UDP packets and write to disk |
| codif_merge | Given 2 CODIF files (with same time values), randomly replace some frames from firts file with second, writing a 3rd file |
| codif_clip | replace values of -128 with -127 |
| codif_dsb2ssb | Convered comples "Double Sideband" data with "Single Sideband" |
| codifSplitChan | For a multichannel CODIF file, remove some channels |
