<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: codifio

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| codifio | 12 | 3,711 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 9 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**codifio**: codifio is a small CODIF header library (header get/set, epoch/MJD, frame increment) plus command-line utilities to capture, split, merge, clip, fix and summarise CODIF files. The library is simple, but the frame-increment helper has an edge-case error. The utilities are ad hoc and have several real logic errors: wrong file index in codif_write, wrong seek arithmetic in codifsum, and an invalid free in codifSplitChan.

Not reviewed: codif_write.c lines 1-100 (includes and macros) and the tail after matchfile were only skimmed; dateutils.h, and the header-print code inside #if 0 in codifio.c, were not checked in detail

Files: `libraries/codifio/src/codifio.c`, `libraries/codifio/src/codifio.h`, `libraries/codifio/src/dateutils.c`, `libraries/codifio/src/dateutils.h`, `libraries/codifio/utils/codifSplitChan.c`, `libraries/codifio/utils/codif_clip.c`, `libraries/codifio/utils/codif_dsb2ssb.c`, `libraries/codifio/utils/codif_dumpheaders.c`, `libraries/codifio/utils/codif_merge.c`, `libraries/codifio/utils/codif_write.c`, `libraries/codifio/utils/codifsum.c`, `libraries/codifio/utils/fixcodif.c`

</details>
<!-- review:units:end -->

## Issues

### CODIFIO-1: incrementCODIFHeader leaves frame == frameperperiod and adds seconds without the period
<!-- review:issue CODIFIO-1 key=4cc50f29468b unit=codifio -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/codifio/src/codifio.c:187`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/src/codifio.c#L186-L200) in `incrementCODIFHeader` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  frame += inc;
  if (frame>frameperperiod) {
    secinc = frame/frameperperiod;
    frame -= secinc*frameperperiod;
    header->seconds += secinc;
  } else { // Negative - could optimise this but risk of off by one moderately high
    while (frame<0) {
      secinc++;
      frame += frameperperiod;
    }
  
    assert(abs(secinc)<header->seconds); // Otherwise before epoch started
    header->seconds -= secinc;  
  }
  header->frame = frame;
```

The roll-over test uses `frame>frameperperiod` instead of `>=`. An increment that lands exactly on frameperperiod leaves header->frame equal to frameperperiod (an invalid frame number) and does not advance seconds. Rolled-over seconds are added as `secinc` (whole seconds), whereas nextCODIFHeader adds header->period and the negative branch also subtracts only secinc, so the function is wrong when period != 1. The negative branch also asserts on `abs(secinc)<header->seconds`, which aborts the program on input near the epoch start.

**When it goes wrong:** frame=0, inc=frameperperiod (or frame+inc landing exactly on the boundary) produces frame==frameperperiod; any header with period>1 gets the wrong seconds.

**Suggested fix:** Use `if (frame>=frameperperiod)` and scale the seconds change by header->period (`header->seconds += secinc*period`), in both branches.

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-2: codif_write opens split output file into ofile[threadIndex] but checks and writes ofile[fileIndex]
<!-- review:issue CODIFIO-2 key=c04665bd9dc0 unit=codifio -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/codifio/utils/codif_write.c:709`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_write.c#L707-L716) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    } else if (splitthread || splitgroup) {
      if (ofile[fileIndex].file==-1) {
	ofile[threadIndex].file = openfile(fileprefix, timestr, splitthread ? thisthread : -1, splitgroup? thisgroup: -1);
	if (ofile[fileIndex].file==-1) exit(1);
      }
    }

    if(header_only) nwrite = CODIF_HEADER_BYTES;

    nwrote = write(ofile[fileIndex].file, buf, nwrite);
```

When a new thread or group file must be opened lazily (split mode), the descriptor is stored in `ofile[threadIndex]` but the following check and the later write use `ofile[fileIndex]`. threadIndex indexes allstats and fileIndex indexes ofile, and the two differ whenever -splitgroup is used with several threads per group, or when filtering changes the order. In that case the program either exits with 'file == -1' or overwrites another stream's fd, leaking it and writing data to the wrong file. The rotation path at line 701 uses fileIndex correctly.

**When it goes wrong:** codif_write -splitgroup (or -split) with more than one thread in a group, or with streams first seen in different order for allstats and ofile.

**Suggested fix:** Use `ofile[fileIndex].file = openfile(...)` at line 709.

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-3: codifsum -summary computes the last-frame offset with wrong precedence
<!-- review:issue CODIFIO-3 key=ee745dbd07b0 unit=codifio -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/codifio/utils/codifsum.c:213`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codifsum.c#L211-L215) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	  off_t size = stat_buf.st_size;
	  off_t lastframe = ((size - skip) - framesize)/framesize; // Offset in frames
	  lastframe *= framesize + skip;  // Convert back to bytes

	  sook = lseek(file, lastframe, SEEK_SET);
```

`lastframe *= framesize + skip` multiplies the frame index by (framesize+skip) instead of computing `lastframe*framesize + skip`. With -skip N the seek lands at a wrong, unaligned position, so the 'end of file' header printed in the summary is garbage. Without skip it is correct.

**When it goes wrong:** codifsum -summary -skip 1024 file

**Suggested fix:** `lastframe = lastframe*framesize + skip;`

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-4: codifSplitChan frees pointers into the output buffers and can dereference NULL pout at exit
<!-- review:issue CODIFIO-4 key=5045c480b752 unit=codifio -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/codifio/utils/codifSplitChan.c:452`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codifSplitChan.c#L450-L454) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  free(outdir);
  free(buf);
  for (i=0;i<nout;i++) free(pout[i]);
  free(pout);
  
```

The cleanup loop calls free(pout[i]), but pout[i] has been advanced to point inside (or past) obuf[i], so free() gets an invalid pointer and aborts or corrupts the heap. The real allocations obuf[i] and obuf are never freed. If the first file is empty, the header is too short, or an allocation fails before pout is created, nout may be non-zero while pout is NULL, which crashes. The output fds are also closed without checking for open failure (-1) and the write to -1 is reported only as a generic error.

**When it goes wrong:** Any normal run that reaches the end of main after splitting a file; or a run that breaks out between setting nout and allocating pout.

**Suggested fix:** Free obuf[i] for i<nout, then obuf, pout and outfile, guarded by NULL checks.

**Same pattern at:** [`libraries/codifio/utils/codifSplitChan.c:353`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codifSplitChan.c#L353)

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-5: Update interval below 1 s disarms the timer, so the capture never ends
<!-- review:issue CODIFIO-5 key=5beba4559ecb unit=codifio -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/codifio/utils/codif_dumpheaders.c:236`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_dumpheaders.c#L236-L245) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  timeval.it_interval.tv_sec = updatetime; 
  timeval.it_interval.tv_usec = 0;
  timeval.it_value.tv_sec = updatetime;
  timeval.it_value.tv_usec = 0;
  t0 = t1 = t2 = tim();
  setitimer(ITIMER_REAL, &timeval, NULL);

  int first = true;
  int npacket = 0;
  while (t2-t0<time) {
```

updatetime is a float, but it is assigned to the integer it_value.tv_sec with tv_usec=0. For -updatetime 0.5 (accepted since >0) tv_sec is 0, so setitimer disarms the timer. The loop condition `t2-t0<time` depends on t2 being updated by the SIGALRM handler, so the program records forever.

**When it goes wrong:** -updatetime 0.5

**Suggested fix:** Split updatetime into tv_sec and tv_usec, or reject values <1.

**Same pattern at:** [`libraries/codifio/utils/codif_write.c:433`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_write.c#L433)

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-6: Partial-frame check in codif_clip and codif_dsb2ssb tests bufsize instead of bytes_read
<!-- review:issue CODIFIO-6 key=7152f9a60b5b unit=codifio -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/codifio/utils/codif_clip.c:150`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_clip.c#L149-L156) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    while ((bytes_read = read(fd, buffer, bufsize)) > 0) {
      if (bufsize % frameSize) { // Partial frame read
	fprintf(stderr, "Partial frameread - is the data corrupt?\n");
	close(fd);
	if (output_dir) close(out_fd);
	exit(1);
      }
      clip_band(buffer, bytes_read, bits, dataSize, ssb); // Modify data in place
```

`bufsize % frameSize` is always 0 because bufsize is nframe*frameSize, so a truncated last frame (or a short read) is never detected. The tail is written unmodified with no warning, and in the in-place case it leaves a mix of clipped and unclipped data. clip_band silently ignores the partial tail via integer division.

**When it goes wrong:** A file whose size is not a whole number of frames, or a header with frame size 0 (division by zero at line 145).

**Suggested fix:** Test `bytes_read % frameSize` and check frameSize>0.

**Same pattern at:** [`libraries/codifio/utils/codif_dsb2ssb.c:142`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_dsb2ssb.c#L142)

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-7: Dropped-packet statistics underflow and assume period==1
<!-- review:issue CODIFIO-7 key=a12b0f216807 unit=codifio -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/codifio/utils/codif_write.c:571`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_write.c#L568-L576) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	    if (thisseconds<lastseconds || (thisseconds==lastseconds && thisframe < lastframe)) {
	      valid = 0;
	      allstats[threadIndex].pkt_oo++;
	      allstats[threadIndex].pkt_drop--;
	    } else {

	      if (verbose) printf("Thread %d (%d) dropped packet (%d/%d - %d/%d) %d\n", thisthread, thisgroup, thisframe, thisseconds, lastframe, lastseconds, (thisseconds-lastseconds)*framesperperiod + (thisframe-lastframe)-1);
	      allstats[threadIndex].pkt_drop += (thisseconds-lastseconds)*framesperperiod + (thisframe-lastframe-1);
	    }
```

For an out-of-order packet `pkt_drop--` is applied to a uint64 counter that is reset every update interval, so it wraps to ~2^64 if no drop was counted in the interval, and the alarm handler then prints a huge drop count and percentage. The dropped count `(thisseconds-lastseconds)*framesperperiod` ignores the header period, although line 566 correctly uses it.

**When it goes wrong:** One out-of-order packet in an interval with no preceding drop; or period>1 with a real dropped packet.

**Suggested fix:** Guard the decrement (`if (pkt_drop>0)`) and divide the second difference by period.

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-8: fixcodif and codif_write treat thread/group ID 0 as 'unset'
<!-- review:issue CODIFIO-8 key=6627ca61669a unit=codifio -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/codifio/utils/fixcodif.c:45`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/fixcodif.c#L45-L50) in `process_file` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    if (threadID>0) {
      setCODIFThreadID(header, threadID);
    }
    if (groupID>0) {
      setCODIFGroupID(header, groupID);
    }
```

The defaults are -1, but the checks use `>0`, so -threadid 0 or -groupid 0 are silently ignored and the file is rewritten unchanged. The same off-by-one affects the conflict check `threadid>0 && splitthread` in codif_write, which allows -T 0 with -split, and `groupid>0` in openfile's name selection.

**When it goes wrong:** fixcodif -threadid 0 file.cdf

**Suggested fix:** Use `>=0`.

**Same pattern at:** [`libraries/codifio/utils/codif_write.c:387`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_write.c#L387), [`libraries/codifio/utils/codif_write.c:878`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/utils/codif_write.c#L878)

**Notes:** _(anyone: add what you find, with your name)_

---

### CODIFIO-9: getCODIFFrameperperiod divides by zero for zero or corrupt header fields
<!-- review:issue CODIFIO-9 key=c7b39e195450 unit=codifio -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** integer
- **Where:** [`libraries/codifio/src/codifio.c:103`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/src/codifio.c#L98-L105) in `getCODIFFrameperperiod` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
int getCODIFFrameperperiod(const codif_header *header) {
  int bits = getCODIFBitsPerSample(header);
  int nchan = getCODIFNumChannels(header);
  int iscomplex = getCODIFComplex(header);
  int datasize = getCODIFFrameBytes(header);
  int sampleperframe = datasize*8/(bits*nchan*(iscomplex+1));
  return getCODIFTotalSamples(header)/sampleperframe;
}
```

`bits*nchan*(iscomplex+1)` is 0 if nbits or nchan is 0, and sampleperframe is 0 if the frame is smaller than a sample, so the division on line 104 raises SIGFPE. The function is called from codifsum for every header, and from nextCODIFHeader. Also `datasize` is int, so `datasize*8` overflows for frames >256 MB. getCODIFFramesPerPeriod has the same unchecked division.

**When it goes wrong:** codifsum on a file with zeroed or garbage header (nbits=0 or nchan=0).

**Suggested fix:** Return 0 (or an error) if the denominator or sampleperframe is 0; use 64-bit arithmetic.

**Same pattern at:** [`libraries/codifio/src/codifio.c:445`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/codifio/src/codifio.c#L445)

**Notes:** _(anyone: add what you find, with your name)_

---
