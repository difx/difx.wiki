<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: vdifio

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| vdifio-lib | 12 | 12,641 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-opus-5-5 | 9 |
| vdifio-utils | 33 | 11,911 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**vdifio-lib**: libvdifio decodes VDIF headers and does the following: summarises VDIF and Mark6 files, reads multi-thread files de-clumped (vdiffilereader), and multiplexes and corner-turns multi-thread VDIF into single-thread frames (vdifmux and cornerturners). The basic header code and the corner turners I spot-checked are sound. The real risk is in vdifmux, where the per-thread presence mask is built with 32-bit int shifts even though 32- and 64-thread corner turners are offered. It is also in vdiffilereader, which uses a fixed-size static resync buffer and process-global helper buffers.

Not reviewed: libraries/vdifio/src/cornerturners.c: of the ~8000 lines of generated per-thread/per-bit corner turners, I checked only 1thread, 2/3/4/5thread_1bit, 2thread_2bit (both variants), 3thread_2bit (masks traced by hand), the start of 64thread_1bit, and the getCornerTurner dispatch table. testvdifcornerturners is test-only code and its early-return leak (lead 8641) was not reported.; The Wsign-compare and printf-format leads in vdifio.c and vdiffilereader.c, the macro-parentheses leads in vdifio.h and the vdifio.h:323-332 'garbage value' leads were dismissed as noise or harmless.

Files: `libraries/vdifio/src/cornerturners.c`, `libraries/vdifio/src/dateutils.c`, `libraries/vdifio/src/dateutils.h`, `libraries/vdifio/src/mark6gather_vdif.c`, `libraries/vdifio/src/mark6gather_vdif.h`, `libraries/vdifio/src/pthreadbarrier.h`, `libraries/vdifio/src/vdifbuffer.c`, `libraries/vdifio/src/vdiffile.c`, `libraries/vdifio/src/vdiffilereader.c`, `libraries/vdifio/src/vdifio.c`, `libraries/vdifio/src/vdifio.h`, `libraries/vdifio/src/vdifmux.c`

**vdifio-utils**: A collection of standalone command-line VDIF/CODIF tools (checking, cleaning, thread extraction, multiplexing, state statistics, phase analysis, test-data generation). Most are small, ad-hoc programs that share a copy-pasted gap-filling and frame-reading idiom. The risk is mostly wrong results or hangs on malformed input, but there are a few real memory and logic bugs: a heap overflow in codif2vdif 16-bit mode, unsigned-loop underflow in vdifStateCount, and several wrong-science-output bugs (vdifMeanRMS 1-bit, generateVDIF 16-bit complex, vdifLinear2circular 16-bit).

Not reviewed: libraries/vdifio/utils/generateVDIF.c: lines 1-200 only skimmed; the non-IPP fallback path was not examined in depth; libraries/vdifio/utils/vdifLinear2circular.c: lines 1-100 and the unpack/pack 8-bit paths were only skimmed; libraries/vdifio/utils/vdifSplitThreads.c: lines 1-60 not read; libraries/vdifio/utils/checkVDIF.c and printVDIFheader.c: the HAVE_MARK6SG branches (not compiled here) were read for logic only; Header/CODIF library functions called by these tools (vdifio, codifio) were not reviewed

Files: `libraries/vdifio/utils/captureUDPVDIF.c`, `libraries/vdifio/utils/checkVDIF.c`, `libraries/vdifio/utils/cleanVDIF.c`, `libraries/vdifio/utils/codif2vdif.c`, `libraries/vdifio/utils/countVDIFPackets.c`, `libraries/vdifio/utils/extractSingleVDIFThread.c`, `libraries/vdifio/utils/extractVDIFThreads.c`, `libraries/vdifio/utils/fakemultiVDIF.c`, `libraries/vdifio/utils/filterVDIF.c`, `libraries/vdifio/utils/generateVDIF.c`, `libraries/vdifio/utils/invalidateVDIFPackets.c`, `libraries/vdifio/utils/mk6vmux.c`, `libraries/vdifio/utils/multi2singlethreadVDIF.c`, `libraries/vdifio/utils/padVDIF.c`, `libraries/vdifio/utils/peekVDIF.c`, `libraries/vdifio/utils/printVDIF.c`, `libraries/vdifio/utils/printVDIFgaps.c`, `libraries/vdifio/utils/printVDIFheader.c`, `libraries/vdifio/utils/reorderVDIF.c`, `libraries/vdifio/utils/searchVDIF.c`, `libraries/vdifio/utils/splitVDIFbygap.c`, `libraries/vdifio/utils/stripVDIF.c`, `libraries/vdifio/utils/testcornerturners.c`, `libraries/vdifio/utils/vdif2to8.c`, `libraries/vdifio/utils/vdifChanSelect.c`, `libraries/vdifio/utils/vdifLinear2circular.c`, `libraries/vdifio/utils/vdifMeanRMS.c`, `libraries/vdifio/utils/vdifPhase.c`, `libraries/vdifio/utils/vdifSplitThreads.c`, `libraries/vdifio/utils/vdifStateCount.c`, `libraries/vdifio/utils/vdifSwapSideband.c`, `libraries/vdifio/utils/vmux.c`, `libraries/vdifio/utils/vsum.c`

</details>
<!-- review:units:end -->

## Issues

### VDIFIO-1: vdifmux thread presence mask uses int shifts (1 << chanId): wrong for 32 to 64 threads
<!-- review:issue VDIFIO-1 key=4a1296a799fb unit=vdifio-lib -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** integer
- **Where:** [`libraries/vdifio/src/vdifmux.c:761`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifmux.c#L751-L763) in `vdifmux` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
			/* set mask indicating valid data in place */
			if(p[3] & (1 << chanId))
			{
				++nDup;
			}
			else
			{
				/* NOTE!  We're using just a bit of the dest buffer to store pointers to the original data payloads */
				const unsigned char **threadBuffers = (const unsigned char **)(dest + vm->outputFrameSize*destIndex + VDIF_HEADER_BYTES);

				p[3] |= (1 << chanId);
				threadBuffers[chanId] = cur + VDIF_HEADER_BYTES;	/* store pointer to data for later corner turning */
				
```

configurevdifmux accepts up to 64 threads, getCornerTurner provides 32- and 64-thread corner turners, and goodMask is computed in 64 bits (1ULL << nThread). But the per-frame presence mask p[3] is set and tested with the int expression (1 << chanId). For chanId == 31 this gives INT_MIN, which sign-extends to 0xFFFFFFFF80000000 when ORed into the uint64 mask. For chanId 32 to 63 the shift is undefined; on x86 it wraps to 1 << (chanId-32), so thread 32 aliases thread 0. As a result the mask never equals goodMask: with 32 threads every output frame is marked invalid, and with more threads frames are counted as duplicates and real data is dropped. The same int-shift pattern is used in the back-up loops and in the EDV4 fan-out validity mask.

**When it goes wrong:** vdifmux on a 32-thread (or 33 to 64-thread) VDIF stream, e.g. 32 or 64 single-channel threads: all or most output frames are flagged invalid.

**Suggested fix:** Use 64-bit shifts everywhere: p[3] & (1ULL << chanId), p[3] |= (1ULL << chanId), mask & (1ULL << t), and (uint64_t)m << k.

**Same pattern at:** [`libraries/vdifio/src/vdifmux.c:752`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifmux.c#L752), [`libraries/vdifio/src/vdifmux.c:805`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifmux.c#L805), [`libraries/vdifio/src/vdifmux.c:847`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifmux.c#L847), [`libraries/vdifio/src/vdifmux.c:909`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifmux.c#L909)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-2: vdifreader_resync reads 2 frames into a fixed 65792-byte buffer: heap overflow for frames > 32896 bytes
<!-- review:issue VDIFIO-2 key=8c7945393c81 unit=vdifio-lib -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/vdifio/src/vdiffilereader.c:652`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffilereader.c#L647-L663) in `vdifreader_resync` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	while (1)
	{
		pos0 = ftello(rd->fd[threadIdx]);

		// Read two frames worth of data
		size_t nrd = fread(resyncbuffer_, 2*rd->details.frameSize, 1, rd->fd[threadIdx]);
		if (nrd < 1)
		{
			break;
		}

		// Determine what byte offset produces two consistent headers
		for (off = 0; off < rd->details.frameSize-1; off++)
		{
	         	vh1 = (struct vdif_header *)(resyncbuffer_ + off);
         		vh2 = (struct vdif_header *)(resyncbuffer_ + off + rd->details.frameSize);
			if ( vdifreader_header_looks_good(vh1, &rd->details) &&
```

resyncbuffer_ is allocated with the constant size resyncbuffersize_ = 8*8224 = 65792 bytes (lines 52 and 119). vdifreader_resync then reads fread(resyncbuffer_, 2*frameSize, 1, ...) without checking that size. Any VDIF frame size above 32896 bytes overflows the heap buffer. Such sizes are legal VDIF and are expected elsewhere in this library: determinevdifframesize lists 40032, 80032 and 160032 as likely frame sizes. Resync runs on every vdifreaderOpen/Seek (via vdifreader_reposition_all) and whenever a bad header is met, so this is reached in normal use with such files.

**When it goes wrong:** Open a VDIF file with frameSize >= 32904 (e.g. 40032 bytes) using vdifreaderOpen (vmux, reorderVDIF).

**Suggested fix:** Allocate resyncbuffer_ as 2*frameSize + VDIF_HEADER_BYTES in vdifreaderOpen (the slack covers the header read at off+frameSize), or check that 2*frameSize fits before reading.

**Same pattern at:** [`libraries/vdifio/src/vdiffilereader.c:119`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffilereader.c#L119)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-3: vdifreaderOpen trusts nThread: overflows fd[]/currheader[] arrays and checks only fd[0]
<!-- review:issue VDIFIO-3 key=9b381c1775aa unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/vdifio/src/vdiffilereader.c:110`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffilereader.c#L106-L127) in `vdifreaderOpen` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	for(n = 0; n < rd->details.nThread; n++)
	{
		memset(&rd->currheader[n], 0, sizeof(vdif_header));
		rd->feof[n] = 0;
		rd->fd[n] = fopen(rd->details.fileName, "r");
	}

	if(rd->fd[0] == NULL)
	{
		return EVDIFNULLINPUT;
	}

	// Helper buffers
	resyncbuffer_ = (unsigned char *)malloc(resyncbuffersize_);
	fillpattern_ = (unsigned char*)malloc(2*rd->details.frameSize);
	for(n = 0; n < 2*rd->details.frameSize; ++n)
	{
		// Filler int32 0x11223344 : int8 0x44 0x33 0x22 0x11
		unsigned char v = 4 - (n % 4);

		fillpattern_[n] = (v<<4) + v;
	}
```

summarizevdiffile and summarizevdifmark6 keep counting nThread past VDIF_SUMMARY_MAX_THREADS (vdiffile.c:357-361). vdifreaderOpen loops n < nThread writing rd->fd[n], currheader[n] and feof[n], which are sized VDIF_SUMMARY_MAX_THREADS, and later code indexes threadIds[n], so it overruns the struct. Only fd[0] is checked for NULL; if a later fopen fails (e.g. EMFILE with many threads), fread/fseeko on NULL crash. fillpattern_ is used without a malloc check. If nThread is 0, fd[0] is uninitialised and vdifreaderRead divides by zero (line 194). snprintvdiffilesummary also reads threadIds[i] for i up to nThread without the bound that printvdiffilesummary applies.

**When it goes wrong:** A summary with nThread > 256 (e.g. a corrupt file whose garbage frames pass the size/epoch/nbit checks with many thread IDs), nThread == 0, or fopen failing for thread n > 0.

**Suggested fix:** In vdifreaderOpen, reject nThread < 1 or > VDIF_SUMMARY_MAX_THREADS, check every fopen and malloc, and close the opened fds on failure. In snprintvdiffilesummary, bound the loop by VDIF_SUMMARY_MAX_THREADS.

**Same pattern at:** [`libraries/vdifio/src/vdiffile.c:89`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffile.c#L89), [`libraries/vdifio/src/vdiffilereader.c:120`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffilereader.c#L120)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-4: incrementVDIFHeader leaves frame == framepersec when increment lands exactly on a second boundary
<!-- review:issue VDIFIO-4 key=e8d54f2b4a25 unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/vdifio/src/vdifio.c:231`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifio.c#L227-L245) in `incrementVDIFHeader` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
int incrementVDIFHeader(vdif_header *header, int framepersec, int64_t inc) {
  int secinc=0;
  int64_t frame = header->frame;
  frame += inc;
  if (frame>framepersec) {
    secinc = frame/framepersec;
    frame -= secinc*framepersec;
    header->seconds += secinc;
  } else { // Negative - could optimise this but risk of off by one moderately high
    while (frame<0) {
      secinc++;
      frame += framepersec;
    }
    assert(abs(secinc)<header->seconds); // Otherwise before epoch started
    header->seconds -= secinc;  
  }
  header->frame = frame;
  return(VDIF_NOERROR);
}
```

The roll-over test is 'frame > framepersec' rather than '>='. When frame + inc == framepersec, execution falls into the else (negative) branch, the while loop does nothing, and header->frame is set to framepersec. That frame number is out of range; the time should have become seconds+1, frame 0. nextVDIFHeader handles the same case correctly with '=='.

**When it goes wrong:** Header at frame framepersec-1 incremented by 1, or frame 0 incremented by framepersec.

**Suggested fix:** Use if (frame >= framepersec) { secinc = frame/framepersec; ... }.

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-5: configurevdifmux signed/size_t comparison rejects the negative 'special corner turner' nThread
<!-- review:issue VDIFIO-5 key=1be22feff892 unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** integer
- **Where:** [`libraries/vdifio/src/vdifmux.c:112`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifmux.c#L112-L145) in `configurevdifmux` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	if(nThread > sizeof(vm->goodMask)*8)
	{
		fprintf(stderr, "Error: configurevdifmux: cannot run vdifmux on more than %d threads; %d requested.\n", (int)sizeof(vm->goodMask)*8, nThread);

		return EVDIFTOOMANYTHREADS;
	}

	if(flags & VDIF_MUX_FLAG_COMPLEX)
	{
		vm->complexFactor = 2;
	}
	else
	{
		vm->complexFactor = 1;
	}

	nBit = bitsPerSample * vm->complexFactor;
	vm->cornerTurner = getCornerTurner(nThread, nBit);
	if(vm->cornerTurner == 0)
	{
		fprintf(stderr, "No corner turner implemented for %d threads and %d bits\n", nThread, nBit);
		
		return EVDIFNOCORNERTURNER;
	}

	vm->inputFrameSize = inputFrameSize;
	vm->inputFramesPerSecond = inputFramesPerSecond;
	vm->inputChannelsPerThread = 1;	/* Use setvdifmuxinputchannels() if this is not desired */
	vm->frameGranularity = inputFramesPerSecond/gcd(inputFramesPerSecond, 1000000000);
	vm->bitsPerSample = bitsPerSample;
```

'nThread > sizeof(vm->goodMask)*8' compares an int with a size_t, so a negative nThread becomes a huge unsigned value and the function returns EVDIFTOOMANYTHREADS. The code then calls getCornerTurner(nThread, ...) and abs(nThread) 'in case a special corner turner was requested', and getCornerTurner provides case -2 (slow 2-thread turners). That path can therefore never be used, contrary to the interface design.

**When it goes wrong:** configurevdifmux(..., nThread = -2, ...) to select cornerturn_2thread_*_slow.

**Suggested fix:** if (abs(nThread) > (int)(sizeof(vm->goodMask)*8)) ...

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-6: summarizevdiffile leaks the FILE on fseeko/stat failure; Mark6 end summariser does not check fopen/malloc
<!-- review:issue VDIFIO-6 key=9a035c2ed8cf unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** resource
- **Where:** [`libraries/vdifio/src/vdiffile.c:136`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffile.c#L128-L144) in `summarizevdiffile` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	in = fopen(fileName, "r");
	if(!in)
	{
		return EVDIFCANTOPEN;
	}

	if(fseeko(in, 0, SEEK_SET) < 0)	/* can't seek: can't summarize. */
	{
		return EVDIFCANTSEEK;
	}

	// note: do stat() after open() (not before) as filesize may be updated during open()
	rv = stat(fileName, &st);
	if(rv < 0)
	{
		return EVDIFCANTSTAT;
	}
```

summarizevdiffile is called per data file by long-running mpifxcorr datastreams. The EVDIFCANTSEEK and EVDIFCANTSTAT early returns skip fclose(in), so each failure leaks a stream and file descriptor. In mark6gather_vdif.c, fileEndSummarizer calls fopen and malloc without checks and passes the possibly NULL FILE to fseeko and fread, so a failed open crashes the process instead of returning an error.

**When it goes wrong:** Non-seekable input (pipe/FIFO given as a VDIF file) or a stat failure; for Mark6, fopen failing (EMFILE or permissions) on one of the scan's files.

**Suggested fix:** Call fclose(in) before returning EVDIFCANTSEEK/EVDIFCANTSTAT. In fileEndSummarizer, add if(!in) return (void*)-6; and if(!buffer){fclose(in); return (void*)-3;}.

**Same pattern at:** [`libraries/vdifio/src/vdiffile.c:141`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffile.c#L141), [`libraries/vdifio/src/mark6gather_vdif.c:63`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/mark6gather_vdif.c#L63), [`libraries/vdifio/src/mark6gather_vdif.c:73`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/mark6gather_vdif.c#L73)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-7: vdifreader helper buffers are process-global: a second reader leaks them and closing either reader frees the other's buffers
<!-- review:issue VDIFIO-7 key=95b40b44f5d8 unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/vdifio/src/vdiffilereader.c:54`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffilereader.c#L52-L54) in `vdifreaderOpen` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
static const size_t resyncbuffersize_ = 8*8224; // should fit 2 frames
static unsigned char *resyncbuffer_ = NULL;
static unsigned char *fillpattern_ = NULL;
```

resyncbuffer_ and fillpattern_ are static globals, but the API is per-reader (struct vdif_file_reader). Opening a second reader overwrites the pointers, which leaks the first buffers and sizes fillpattern_ for the second file's frameSize. vdifreaderClose on one reader frees the buffers the other is still using, giving use after free and a double free on the second close. If the frame sizes differ, memcpy(outbuf, fillpattern_ + offset, nbyte) at line 597 can also read past the end. Current in-tree tools open only one reader, but the library (and its Python binding) allows more.

**When it goes wrong:** Two vdif_file_reader instances open at once in one process (e.g. a Python script reading two files), then one is closed.

**Suggested fix:** Move resyncbuffer and fillpattern into struct vdif_file_reader (or allocate per reader and store pointers there), and free them in vdifreaderClose.

**Same pattern at:** [`libraries/vdifio/src/vdiffilereader.c:159`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffilereader.c#L159)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-8: vdif_file_summary rate helpers overflow int for per-thread rates above ~2.1 Gbps
<!-- review:issue VDIFIO-8 key=9c3022d59ec3 unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** integer
- **Where:** [`libraries/vdifio/src/vdifio.h:484`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifio.h#L481-L487) in `vdiffilesummarygetsamplerate` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
static inline void vdiffilesummarysetbitrate(struct vdif_file_summary *sum, int bitRateMbps) { sum->framesPerSecond = bitRateMbps*125000/(sum->nThread*(sum->frameSize-VDIF_HEADER_BYTES)); }

/* returns samples per second */
static inline int vdiffilesummarygetsamplerate(const struct vdif_file_summary *sum) { return sum->framesPerSecond*(sum->frameSize-VDIF_HEADER_BYTES)*8/sum->nBit; }

/* returns Mbps */
static inline int vdiffilesummarygetbitrate(const struct vdif_file_summary *sum) { return sum->framesPerSecond*(sum->frameSize-VDIF_HEADER_BYTES)*sum->nThread/125000; }
```

vdiffilesummarygetsamplerate computes framesPerSecond*(frameSize-32)*8 in int before dividing by nBit. That overflows once a thread carries more than 2^31 bits/s. A single-thread 4 Gbps stream (e.g. R2DBE, 8032-byte frames at 62500 fps) gives 4e9 and so a garbage sample rate. vdiffilesummarygetbitrate (fps*datasize*nThread) and vdiffilesummarysetbitrate (bitRateMbps*125000) overflow above ~17 Gbps total, which modern VLBI backends (e.g. EHT) exceed.

**When it goes wrong:** Summary of a single-thread 4 Gbps VDIF file, then vdiffilesummarygetsamplerate(); or vdiffilesummarysetbitrate(sum, 32768).

**Suggested fix:** Compute in int64_t: return (int)((int64_t)sum->framesPerSecond*(sum->frameSize-VDIF_HEADER_BYTES)*8/sum->nBit); do the same in the bitrate helpers.

**Same pattern at:** [`libraries/vdifio/src/vdifio.h:481`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifio.h#L481), [`libraries/vdifio/src/vdifio.h:487`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdifio.h#L487)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-9: EDV3 sample rate is read from the prototype header vh0 instead of the EDV3 frame just found
<!-- review:issue VDIFIO-9 key=5141a399ddb5 unit=vdifio-lib -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/vdifio/src/vdiffile.c:244`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/vdiffile.c#L242-L257) in `summarizevdiffile` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
			if(vh->eversion == 3 && hasEDV3 == 0)
			{
				const vdif_edv3_header *edv3 = (const vdif_edv3_header *)vh0;
				long long int sampRate;
				int dataSize = frameSize - (vh->legacymode ? 16 : 32);

				hasEDV3 = 1;

				sampRate = edv3->samprate * 1000 * 2;	/* factor of 2 because header sample rate is complex */
				if(edv3->samprateunits == 1)
				{
					sampRate *= 1000;
				}

				sum->framesPerSecond = sampRate*sum->nBit/(8LL*dataSize);
			}
```

The test is vh->eversion == 3, but the samprate fields are then read from vh0, the first frame found. If the first valid frame is not EDV3 (e.g. a different EDV, or legacy/interloper data mixed in), its words 4-5 are decoded as an EDV3 sample rate and framesPerSecond is wrong. The product samprate*1000*2 is also evaluated in int. The same copy-paste pattern appears twice in mark6gather_vdif.c.

**When it goes wrong:** A file whose first valid frame is not EDV3 but which contains EDV3 frames later in the first buffer.

**Suggested fix:** Use const vdif_edv3_header *edv3 = (const vdif_edv3_header *)vh; and compute sampRate = (long long)edv3->samprate * 2000;.

**Same pattern at:** [`libraries/vdifio/src/mark6gather_vdif.c:124`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/mark6gather_vdif.c#L124), [`libraries/vdifio/src/mark6gather_vdif.c:280`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/src/mark6gather_vdif.c#L280)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-10: vdifStateCount: unsigned loop underflow and undersized counts table read/write out of bounds
<!-- review:issue VDIFIO-10 key=b0953861be03 unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/vdifio/utils/vdifStateCount.c:117`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifStateCount.c#L106-L124) in `fprintStateCountRegister` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	N = 1 << reg->nBit;
	offset = N/2 - inc/2.0;

	for(i = 0; i < N; i += inc)
	{
		if(reg->counts[i] > 0)
		{
			a = i;
			break;
		}
	}
	for(i = N-inc; i >= 0; i -= inc)
	{
		if(reg->counts[i] > 0)
		{
			b = i;
			break;
		}
	}
```

The search for the last non-zero bin uses `for(i = N-inc; i >= 0; i -= inc)` with `unsigned int i`, so the condition is always true and the loop never terminates cleanly. `N-inc` also wraps to ~4G when inc > N. When no bin at a multiple of inc has counts, `counts[i]` is read far outside the array. Separately, `newStateCountRegister` allocates `calloc(1<<nBit, ...)`. For 32-bit data the shift is by the type width (UB, typically 1), so `countStates` (`++reg->counts[*d]`, line 261) writes past a 1-element heap block.

**When it goes wrong:** `vdifStateCount -8 file` on 2-bit data (N=4, inc=8). Also a register created for a thread whose first payload fread fails (counts all zero), or 32-bit-sample VDIF input.

**Suggested fix:** Use a signed index (or `for(i = N; i > 0; ) { i -= inc; ... }`) and guard `inc <= N`; allocate with `(size_t)1 << nBit` and reject nBit > 16 (or use a hash) for 32-bit data.

**Same pattern at:** [`libraries/vdifio/utils/vdifStateCount.c:60`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifStateCount.c#L60), [`libraries/vdifio/utils/vdifStateCount.c:106`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifStateCount.c#L106)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-11: codif2vdif: 16-bit input is written at twice the correct offset into dataBuf (heap overflow)
<!-- review:issue VDIFIO-11 key=84c98b7ce3f9 unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/vdifio/utils/codif2vdif.c:613`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/codif2vdif.c#L606-L619) in `readCODIFData` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    // Convert integer to floating point
    if (bits==8) {
      status =  ippsConvert_8s32f((Ipp8s*)&codifFrames[fullFrameSize*n+CODIF_HEADER_BYTES],
				  (Ipp32f*)&dataBuf[frameOffset*samplesperframe], samplesperframe*2);
      IPPERROR(status);
    } else if (bits==16) {
      status =  ippsConvert_16s32f((Ipp16s*)&codifFrames[fullFrameSize*n+CODIF_HEADER_BYTES],
				   (Ipp32f*)&dataBuf[frameOffset*samplesperframe*2], samplesperframe*2);
      IPPERROR(status);
    } else {
      fprintf(stderr, "Error: Unsupported # bits - how did you get here?\n");
      return(-1);
    }
    frameValidity[frameOffset] = 1;
```

`dataBuf` is an `Ipp32fc*` (one element = one complex sample). The 8-bit branch indexes `&dataBuf[frameOffset*samplesperframe]`, but the 16-bit branch uses `&dataBuf[frameOffset*samplesperframe*2]` while converting only `samplesperframe*2` shorts (= samplesperframe complex samples). The offset is therefore doubled. For frameOffset >= nFrame/2 the write goes past the `totalSamples` complex elements allocated in `allocMemory`, and the lower half of the buffer is left unwritten and so garbage.

**When it goes wrong:** Any 16-bit CODIF input (main() explicitly accepts nbits==16) with more than one frame per chunk.

**Suggested fix:** Use `&dataBuf[frameOffset*samplesperframe]` for the 16-bit case as well.

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-12: codif2vdif: invalid-frame FFT marking loop only flags one FFT block (iFFT0 unused)
<!-- review:issue VDIFIO-12 key=c64239d37ec7 unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/vdifio/utils/codif2vdif.c:454`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/codif2vdif.c#L447-L458) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
      // Calculate FFT Validity
      status = ippsZero_8u(fftValidity, nread);  // 1 is invalid, 0 OK. 
      for (int i=0; i<nread; i++) {
	// frameValidity has 0 invalid, 1 OK
	if (!frameValidity[i]) {
	  iFFT0 = (int)floor((double)i*samplesperframe/(double)fftSize);
	  iFFT1 = (int)floor((double)(i*samplesperframe+fftSize-1)/(double)fftSize);
	  for (int j=iFFT1;j<=iFFT1;j++) {
	    fftValidity[j] = 1;
	  }
	}
      }
```

The loop `for (int j=iFFT1; j<=iFFT1; j++)` starts at iFFT1 instead of iFFT0, so it marks only the last FFT block touched by a missing frame. `iFFT0` is computed but never used. FFT blocks that overlap the start of the missing frame stay marked valid, so converted VDIF frames built from zero-filled data are not flagged invalid and enter the output as valid data.

**When it goes wrong:** A CODIF file with missing/dropped frames where the frame spans more than one FFT block (samplesperframe > fftSize or unaligned).

**Suggested fix:** `for (int j=iFFT0; j<=iFFT1; j++) fftValidity[j] = 1;`

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-13: vdifMeanRMS: 1-bit decoder counts only 4 of 8 samples per byte
<!-- review:issue VDIFIO-13 key=794697a99a3d unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/vdifio/utils/vdifMeanRMS.c:122`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifMeanRMS.c#L115-L129) in `feedStatsRegister` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	case 1:
		for(i = 0; i < reg->dataBytes; ++i)
		{
			int j;
			unsigned char d;

			d = data[i];
			for(d = data[i], j = 0; j < 4; ++j, d >>= 1)
			{
				reg->sum += (d & 0x01) ? 1 : -1;
			}
			reg->sum2 += 8;
		}
		reg->n += reg->dataBytes*8;
		break;
```

For 1-bit data each byte holds 8 samples, and the code adds `sum2 += 8` and `n += dataBytes*8`. But the inner loop `for(..., j = 0; j < 4; ...)` accumulates `sum` for only the first 4 bits. The reported mean is therefore too small by about a factor of 2 (the sum covers half the samples counted in n), and the rms is wrong with it.

**When it goes wrong:** Run vdifMeanRMS on any 1-bit VDIF file.

**Suggested fix:** Change the loop bound to `j < 8`.

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-14: vdifLinear2circular: 16-bit unpack/pack ignore the complex factor in the offset, so frames overlap
<!-- review:issue VDIFIO-14 key=4bb032084db5 unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/vdifio/utils/vdifLinear2circular.c:631`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifLinear2circular.c#L616-L634) in `unpack16bit` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
void unpack16bit(Ipp16u *in, Ipp32f **out, int nchan, int iscomplex, int n, int offset) {
  // Unpack n *output* samples from 16 bit unsigned integers
  // Messes with input data
  Ipp16s *ins;
  IppStatus status;  
  int cfact = (iscomplex) ? 2 : 1;
  
  status = ippsXorC_16u_I(0x8000, in, n*nchan*cfact);
  if (status!=ippStsNoErr) {
    fprintf(stderr, "ippsXorC_8u_I failed at one line %d!\n", __LINE__ -2);
    exit(EXIT_FAILURE);
  }

  ins = (Ipp16s*)in;
  if (nchan==1) {
    status = ippsConvert_16s32f(ins, &out[0][offset], n*cfact);
    if (status!=ippStsNoErr) {
      fprintf(stderr, "ippsConvert_16s32f failed at line %d!\n", __LINE__ -2);
      exit(1);
```

`unpack8bit`/`pack8bit` do `offset *= cfact` before indexing the float arrays, because the arrays hold interleaved re/im floats. `unpack16bit` and `pack16bit` omit this. For complex data (the only case the tool supports), frame i is unpacked to float offset i*samplesPerFrame instead of 2*i*samplesPerFrame. Frames overwrite each other and the second half of each buffer stays uninitialised, so every frame after the first is wrong. `pack16bit` also indexes non-complex 2-channel data as `in[offset+0][i]` (offset applied to the channel index).

**When it goes wrong:** Any 16-bit 2-channel complex VDIF input with more than one frame per read buffer.

**Suggested fix:** Add `offset *= cfact;` at the top of unpack16bit and pack16bit, and use `in[0][offset+i]`/`in[1][offset+i]` in the non-complex branch.

**Same pattern at:** [`libraries/vdifio/utils/vdifLinear2circular.c:712`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifLinear2circular.c#L712), [`libraries/vdifio/utils/vdifLinear2circular.c:744`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifLinear2circular.c#L744)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-15: generateVDIF: 16-bit complex real component XORed with 0x80 instead of 0x8000
<!-- review:issue VDIFIO-15 key=d421a13fc543 unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** format
- **Where:** [`libraries/vdifio/utils/generateVDIF.c:977`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/generateVDIF.c#L973-L983) in `pack16bitNchan` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  if (iscomplex) {
    for (i=off;i<len+off;i+=2) {
      for (n=0; n<nchan; n++) {
	out[j] = (Ipp16u)scaleclip16(in[n][i], scale);
	if (!iscodif) out[j] ^= 0x80;
	j++;
	out[j] = (Ipp16u)scaleclip16(in[n][i+1], scale);
	if (!iscodif) out[j] ^= 0x8000;
	j++;
      }
    }
```

In the complex branch, the real sample is converted with `out[j] ^= 0x80`, while the imaginary sample and the non-complex branch use `^= 0x8000`. The VDIF offset-binary conversion is wrong for the real part: only the low byte's top bit is flipped, so the real component ends up with a wrong offset/sign.

**When it goes wrong:** `generateVDIF -b 16 -c` (VDIF output, not CODIF).

**Suggested fix:** `if (!iscodif) out[j] ^= 0x8000;` at line 977.

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-16: vmux: data chunk is discarded whenever filler frames are written at a seam
<!-- review:issue VDIFIO-16 key=7af1143d421d unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/vdifio/utils/vmux.c:671`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vmux.c#L653-L674) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		/* if we encountered fill pattern at the seam between two chunkSizes we will need to write some dummy frames */
		if(stats.destUsed > 0 && nextFrame >= 0 && nextFrame != stats.startFrameNumber)
		{
			int64_t nJump = (int64_t)(stats.startFrameNumber - nextFrame);
			int64_t j;

			fprintf(stderr, "JUMP %" PRId64 "  %" PRId64 " %" PRId64 "\n", nJump, nextFrame/framesPerSecond, nextFrame%framesPerSecond);

			memcpy(tmpframe, dest, VDIF_HEADER_BYTES);
			for(j = 0; j < nJump; ++j)
			{
				tmpvh->seconds = (nextFrame+j)/framesPerSecond;
				setVDIFFrameNumber(tmpvh, (nextFrame+j)%framesPerSecond);
				setVDIFFrameInvalid(tmpvh, 1);
				fwrite(tmpframe, 1, stats.outputFrameSize, out);
			}
			stats.nFillerFrame += nJump;
		}
		else
		{
			fwrite(dest, 1, stats.destUsed, out);
		}
```

When `nextFrame != stats.startFrameNumber`, the JUMP branch writes the dummy invalid frames, but the actual multiplexed output is written only in the `else`. The real `dest` data (stats.destUsed bytes) for this chunk is never written in the jump case, so a whole chunk (default 10 MB) is lost after each gap, while nextFrame is advanced as if it had been written. mk6vmux.c:305 writes `dest` unconditionally after the filler frames, which is the evident intent.

**When it goes wrong:** Input with a gap or fill pattern falling at the boundary between two chunk reads (JUMP printed on stderr).

**Suggested fix:** Remove the `else` so `fwrite(dest, 1, stats.destUsed, out)` always runs after the filler frames.

**Same pattern at:** [`libraries/vdifio/utils/vmux.c:460`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vmux.c#L460)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-17: splitVDIFbygap: never terminates at EOF; NULL FILE used when /tmp/jnq.vdif cannot be created
<!-- review:issue VDIFIO-17 key=9afe9286a2af unit=vdifio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/vdifio/utils/splitVDIFbygap.c:149`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/splitVDIFbygap.c#L141-L154) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		if(nNoData > 0)
		{
			n = fread(buffer, 1, 1, in);
		}
		else
		{
			n = fread(buffer, frameSize, 1, in);
		}
		if(n == 0)
		{
			printf("No data\n");
			++nNoData;
			continue;
		}
```

A zero return from fread is treated as the VLITE 'no data yet' condition (prints 'No data', increments nNoData, `continue`). At genuine EOF, or on a partial last frame, fread keeps returning 0 and the loop spins forever; the `n != 1` break is unreachable for EOF. Also at line 175-176, `fwrite(buffer, frameSize, 1, jnq)` is called before `jnq` is checked for NULL, which crashes if `/tmp/jnq.vdif` cannot be opened.

**When it goes wrong:** Run on any regular file (or pipe) of finite length; it hangs at the end with output files left unclosed.

**Suggested fix:** Check `feof(in)`/`ferror(in)` when n==0 and break unless a live-stream mode is requested; test `jnq` before fwrite.

**Same pattern at:** [`libraries/vdifio/utils/splitVDIFbygap.c:175`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/splitVDIFbygap.c#L175)

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-18: stripVDIF: positional skipbytesback/skipbytesinitial arguments are off by one and the third is unreachable
<!-- review:issue VDIFIO-18 key=92e121a142bf unit=vdifio-utils -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/vdifio/utils/stripVDIF.c:109`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/stripVDIF.c#L99-L112) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  int narg = argc-optind;

  if(narg < 2 || narg > 5)
  {
    usage();
    return EXIT_FAILURE;
  }

  if(narg > 2)
    skipbytesfront = atoi(argv[optind + 2]);
  if(narg > 4)
    skipbytesback = atoi(argv[optind + 3]);
  if(narg > 5)
    skipbytesinitial = atoi(argv[optind + 4]);
```

`narg` is bounded to 2..5 and the usage is `in out [front [back [initial]]]`. `skipbytesback` is read only if `narg > 4`, which also needs argv[optind+3], so it is only picked up when all 5 args are given. In that case the 5th argument, intended as skipbytesinitial, is never read, because `narg > 5` can never be true. With 4 args the back skip is silently ignored, so frames are mis-aligned for network captures with trailers.

**When it goes wrong:** `stripVDIF in out 42 4` (back skip silently ignored) or `stripVDIF in out 42 4 100` (initial skip ignored).

**Suggested fix:** Use `narg > 3` for skipbytesback (argv[optind+3]) and `narg > 4` for skipbytesinitial (argv[optind+4]).

**Notes:** _(anyone: add what you find, with your name)_

---

### VDIFIO-19: Output/allocation result checked via the wrong variable (NULL dereference on failure)
<!-- review:issue VDIFIO-19 key=ff89441ed8ff unit=vdifio-utils -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/vdifio/utils/extractVDIFThreads.c:84`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/extractVDIFThreads.c#L83-L88) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  output = fopen(argv[2], "w");
  if(input == NULL)
  {
    fprintf(stderr, "Cannot open output file %s\n", argv[2]);
    exit(EXIT_FAILURE);
  }
```

After `output = fopen(argv[2], "w")` the code tests `input == NULL` (copy-paste), so a failed output open is not detected and later `fwrite(..., output)` dereferences NULL. The same copy-paste appears in cleanVDIF.c. In vdifLinear2circular.c the allocation of `rotated` is checked via `unpacked==NULL`.

**When it goes wrong:** Output path in a non-existent or read-only directory.

**Suggested fix:** Test `output == NULL` (and `rotated == NULL`).

**Same pattern at:** [`libraries/vdifio/utils/cleanVDIF.c:70`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/cleanVDIF.c#L70), [`libraries/vdifio/utils/vdifLinear2circular.c:329`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/vdifio/utils/vdifLinear2circular.c#L329)

**Notes:** _(anyone: add what you find, with your name)_

---
