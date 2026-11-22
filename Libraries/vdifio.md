# VDIFIO

VDIFIO is a library to create, access and modify headers for VDIF
formatted data. Documentation for the VDIF standard is available at:

<http://www.vlbi.org/vdif/>

This page documents the header functions declared in vdifio.h. The
multiplexing, file summary and file reader parts of the library are listed
at the end but are not yet documented.

## Usage

```c
#include <vdifio.h>
```

Compile and link using pkg-config:

```sh
cc myprog.c $(pkg-config --cflags --libs vdifio)
```

**Return values:** functions returning int that set or modify a header
return VDIF_NOERROR (0) on success and VDIF_ERROR (1) on failure.
Functions that read a header field return the field value.

> **Note:** the time functions (other than setVDIFEpochMJD and
> setVDIFEpochTime) assume the header Epoch has already been set.

## Creating a header

### createVDIFHeader

```c
int createVDIFHeader(vdif_header *header, int dataarraylength, int threadid, 
                      int bits, int nchan, int iscomplex, 
                      const char stationid[3]);
```

Populates all the values of a VDIF header. Memory is assumed to have been
preallocated. A standard (non-legacy) 32-byte header with extended data
version 0 is always created. All time values (e.g. Epoch, seconds, frame
number) are set to zero and need to be set separately.

- header — header to fill
- dataarraylength — size of the data portion of the frame in bytes
  (i.e. total frame size minus the 32-byte header); must be a multiple of 8.
  VDIFIO adds the header size and divides by 8 internally, as required by
  the VDIF specification
- threadid — thread ID, 0–1023
- bits — bits per sample, 1–32
- nchan — number of channels; must be a power of 2
- iscomplex — non-zero for complex data, 0 for real
- stationid — 2-character station code

Returns VDIF_ERROR if any parameter is out of range.

## Reading header fields

| Function | Returns |
|---|---|
| int getVDIFThreadID(const vdif_header *header) | Thread ID. |
| int getVDIFFrameBytes(const vdif_header *header) | Total frame size in bytes, including the header (stored internally divided by 8). |
| int getVDIFHeaderBytes(const vdif_header *header) | Header size in bytes (16 or 32). |
| int getVDIFFrameNumber(const vdif_header *header) | Frame number within the current second. |
| int getVDIFStationID(const vdif_header *header) | Station ID. |
| int getVDIFBitsPerSample(const vdif_header *header) | Bits per sample (stored internally as nbits−1). |
| int getVDIFNumChannels(const vdif_header *header) | Number of channels in the data array (stored internally as log2). |
| int getVDIFComplex(const vdif_header *header) | 1 if the data are complex, 0 otherwise. |
| int getVDIFLegacy(const vdif_header *header) | 1 for a legacy 16-byte header, 0 for a standard 32-byte header. |
| int getVDIFFrameInvalid(const vdif_header *header) | The frame invalid bit. |
| int getVDIFFrameEpochSecOffset(const vdif_header *header) | Seconds since the Epoch. |
| int getVDIFEpoch(const vdif_header *header) | The Epoch (see below). |

The Epoch is the number of half years since 1 January 2000
(i.e. 0 = 2000-01-01, 1 = 2000-07-01, …). It is stored as a 7-bit field
(following the 2026 amendment to the VDIF standard; previously 6 bits), so
values 0–127 cover dates up to the end of 2063.

## Setting header fields

These set a single field of a raw header.

| Function | Description |
|---|---|
| void setVDIFFrameNumber(vdif_header *header, int framenumber) | Sets the frame number. |
| void setVDIFFrameInvalid(vdif_header *header, unsigned int invalid) | Sets the invalid bit to 0 or 1. |
| int setVDIFFrameBytes(vdif_header *header, int bytes) | Sets the total frame size in bytes (stored internally as a number of 8-byte words). |
| int setVDIFNumChannels(vdif_header *header, int numchannels) | Sets the number of channels (stored internally as log2). |
| void setVDIFBitsPerSample(vdif_header *header, int nbits) | Sets the number of bits per sample. |
| void setVDIFComplex(vdif_header *header, int iscomplex) | Sets the complex flag (1 if iscomplex > 0, otherwise 0). |
| void setVDIFEpoch(vdif_header *header, int epoch) | Sets the Epoch directly (0–127). |
| void setVDIFFrameEpochSecOffset(vdif_header *header, int seconds) | Sets the seconds since the Epoch directly. |
| int setVDIFThreadID(vdif_header *header, int threadid) | Sets the thread ID. |

> **Note:** the number of channels passed to setVDIFNumChannels must be a power of
> 2; this is enforced with an assert.

## Time functions

### Epoch

#### setVDIFEpochMJD

```c
int setVDIFEpochMJD(vdif_header *header, int mjd);
```

Sets the Epoch to the largest value on or *before* the given MJD. Returns
VDIF_ERROR for dates before 2000. The Epoch wraps (modulo 128) after 2063.

#### setVDIFEpochTime

```c
int setVDIFEpochTime(vdif_header *header, time_t time);
```

Sets the Epoch to the largest value on or *before* the given time (Unix time).
Returns VDIF_ERROR for times before 2000. The Epoch wraps (modulo 128)
after 2063.

#### getVDIFEpochMJD

```c
int getVDIFEpochMJD(const vdif_header *header);
```

Returns the MJD corresponding to the start of the current Epoch.

### Frame time

#### setVDIFFrameMJD

```c
int setVDIFFrameMJD(vdif_header *header, int framemjd);
```

Sets the MJD (day number) of the frame. Does *not* change the time of day.

#### getVDIFFrameMJD

```c
int getVDIFFrameMJD(const vdif_header *header);
```

Returns the MJD day number of the frame (the Epoch plus the seconds
since the Epoch).

#### setVDIFFrameMJDSec

```c
int setVDIFFrameMJDSec(vdif_header *header, uint64_t mjdsec);
```

Sets the frame time from "MJD seconds" (seconds since MJD 0, ignoring leap
seconds). Does not change the fraction of a second (frame number).

#### getVDIFFrameMJDSec

```c
uint64_t getVDIFFrameMJDSec(const vdif_header *header);
```

Returns the frame time in "MJD seconds" (seconds since MJD 0, ignoring leap
seconds). Does not include the fraction of a second (frame number).

#### setVDIFFrameSecond

```c
int setVDIFFrameSecond(vdif_header *header, int seconds);
```

Sets the frame time to the given number of seconds after 00:00 UT on the current frame day,
i.e. sets the time of day without changing the day number.

#### getVDIFFrameSecond

```c
int getVDIFFrameSecond(const vdif_header *header);
```

Returns the number of seconds since 00:00 UT of the frame time
(essentially the seconds field modulo 86400).

#### setVDIFFrameTime

```c
int setVDIFFrameTime(vdif_header *header, time_t time);
```

Sets the frame time to the given time (Unix time). Does not change the fraction of a
second (frame number).

#### getVDIFFrameDMJD

```c
double getVDIFFrameDMJD(const vdif_header *header, int framepersec);
```

Returns the MJD of the frame, including the fraction of a day, as a double.
Includes the fraction of a second (frame number), so the number of frames per second (framepersec) must be
given. Storing an MJD as a double gives a precision of about 1 µs.

### Stepping through frames

#### nextVDIFHeader

```c
int nextVDIFHeader(vdif_header *header, int framepersec);
```

Increments the frame number by one, incrementing the seconds since the
Epoch when the frame number wraps. The number of frames per second (framepersec) is needed to wrap the
frame counter correctly.

#### incrementVDIFHeader

```c
int incrementVDIFHeader(vdif_header *header, int framepersec, int64_t inc);
```

Increments the frame number by the given number of frames (inc), adjusting the seconds since
the Epoch as needed. The increment can be negative, and can be larger than one
second (arbitrarily large). The number of frames per second (framepersec) is needed to wrap the frame
counter correctly.

If the result would be before the Epoch, VDIF_ERROR is returned and the
header is left unchanged.

> **Note:** no check is made that the increment does not overflow the
> 30-bit seconds field in the header.

## Printing headers

```c
void printVDIFHeader(const vdif_header *header, enum VDIFHeaderPrintLevel);
void fprintVDIFHeader(FILE *out, const vdif_header *header, enum VDIFHeaderPrintLevel);
```

Prints a header to stdout, or to the given file (out). The print level is one of:

| Level | Output |
|---|---|
| VDIFHeaderPrintLevelHex | Header as hexadecimal words. |
| VDIFHeaderPrintLevelColumns | Column headings for VDIFHeaderPrintLevelShort. |
| VDIFHeaderPrintLevelShort | Decoded header on one line. |
| VDIFHeaderPrintLevelLong | Full header details, including known extended data versions. |

## Not yet documented

The following parts of the library are not yet documented here; see
vdifio.h for the declarations.

### Utility functions

VDIFErrorMessage, ymd2doy, ymd2mjd, determinevdifframesize,
determinevdifframeoffset.

### Multiplexing (vdifmux)

configurevdifmux, setvdifmuxinputchannels, setvdifmuxfanoutfactor,
vdifmux, printvdifmux, printvdifmuxstatistics,
resetvdifmuxstatistics, getCornerTurner, testvdifcornerturners.

### File summaries

summarizevdiffile, resetvdiffilesummary, printvdiffilesummary,
snprintvdiffilesummary and the vdiffilesummary\* accessor functions.

### File reader

vdifreaderOpen, vdifreaderClose, vdifreaderRead, vdifreaderSeek,
vdifreaderStats.
