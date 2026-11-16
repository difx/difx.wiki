<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: mark5access

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| mark5access-core | 15 | 4,773 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 8 |
| mark5access-formats | 7 | 23,420 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |
| mark5access-formats-vlba | 3 | 24,343 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 4 |
| mark5access-examples | 22 | 9,061 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**mark5access-core**: Core of mark5access: format-name parsing, stream creation and format auto-detection (mark5_stream.c), file and memory input back-ends, fill-pattern blankers, the Mark5B file summariser and fixer, and the Mark6 gather summariser. The code is mostly straightforward. The real risks are in the format-name parser (an unreachable D2K branch and a 32-bit overflow), resource and cleanup paths when probing formats, a length-bug in `mark5_stream_snprint`, and unchecked allocations and fopen results in the helper tools. Every file in the unit was read; the leads were checked and mostly dismissed as out-of-memory noise.

Not reviewed: mark5_stream.h, mark5bfile.h, mark6gather_mark5b.h, osx_endian.h and blanker_none.c were only skimmed, as they are declarations or trivial. The per-format helpers they call (mark5_format_*.c, find_vdif_frame and similar) are outside this unit.

Files: `libraries/mark5access/bbsum/bbsum.c`, `libraries/mark5access/mark5access/blanker_mark5.c`, `libraries/mark5access/mark5access/blanker_none.c`, `libraries/mark5access/mark5access/mark5_stream.c`, `libraries/mark5access/mark5access/mark5_stream.h`, `libraries/mark5access/mark5access/mark5_stream_file.c`, `libraries/mark5access/mark5access/mark5_stream_memory.c`, `libraries/mark5access/mark5access/mark5_stream_unpacker.c`, `libraries/mark5access/mark5access/mark5bfile.c`, `libraries/mark5access/mark5access/mark5bfile.h`, `libraries/mark5access/mark5access/mark5bfix.c`, `libraries/mark5access/mark5access/mark5bfix.h`, `libraries/mark5access/mark5access/mark6gather_mark5b.c`, `libraries/mark5access/mark5access/mark6gather_mark5b.h`, `libraries/mark5access/mark5access/osx_endian.h`

**mark5access-formats**: Format back-ends for VDIF, CODIF, Mark5B, D2K and KVN5B: lookup-table bit unpackers, frame-time decoders, stream init, frame finders and EDV4 validity blanking. The unpackers are large and repetitive. The real risk is in the non-table code: the frame-search helpers, init-time header parsing and the EDV4 blanker. These trust unsigned lengths and header fields without bounds checks.

Not reviewed: Individual decode_* unpacker functions in all files: I read only the first few of each (VDIF, CODIF, Mark5B, D2K) and checked the pattern, not every variant.; mark5_format_kvn5b.c: skimmed only through its similarity to the Mark5B/D2K code; its init and time functions were not read line by line.; format_codif_stubs.c and mark5_format_d2k.h: not read (tiny).; CODIF header helper macros (getCODIF*): defined elsewhere and not checked.

Files: `libraries/mark5access/mark5access/format_codif.c`, `libraries/mark5access/mark5access/format_codif_stubs.c`, `libraries/mark5access/mark5access/format_vdif.c`, `libraries/mark5access/mark5access/mark5_format_d2k.c`, `libraries/mark5access/mark5access/mark5_format_d2k.h`, `libraries/mark5access/mark5access/mark5_format_kvn5b.c`, `libraries/mark5access/mark5access/mark5_format_mark5b.c`

**mark5access-formats-vlba**: These three files hold the table-driven Mark4, VLBA (modulated) and VLBA-nomod sample unpackers and 2-bit state counters, plus the frame-header parsing, validation and init code for each. The VLBA and nomod decoders are consistent with each other. The Mark4 copy of the same decoders has a frame-rollover counter that is not advanced correctly for decimated 16/32/64-track modes, so those modes read past the frame payload. Smaller problems are in the valid-sample return values of the decimated fanout paths and in shared-state handling.

Not reviewed: Most of the repetitive decoder and counter bodies (1-bit and 2-bit, 1 to 16 tracks, plus the mark4 1-bit 32/64-track bodies) were skimmed or sampled, not read line by line. I read about 12 mark4 and about 30 vlba decoders in full, and checked the rest through grep of the `m` counter updates and the `return nsamp - k*nblank` lines.; mark5_format_vlba_nomod.c decoder bodies beyond the header, frame-time, validate, init and constructor code. Its `m` updates are consistent with vlba.c, and I did not read the bodies further.; blanker_mark4/blanker_mark5 and the stream layer (mark5_stream.c) are outside this unit and were only consulted for context.

Files: `libraries/mark5access/mark5access/mark5_format_mark4.c`, `libraries/mark5access/mark5access/mark5_format_vlba.c`, `libraries/mark5access/mark5access/mark5_format_vlba_nomod.c`

**mark5access-examples**: These are command-line utilities built on libmark5access: bstate counting, spectra and filterbanks, a time-domain subband extractor, pulse-cal extraction, a zero-baseline correlator, and several small format-probing tools. The code is mostly old, ad-hoc C. The main risks are out-of-bounds heap accesses in argument-dependent paths (m5bstate, m5fb, m5d, zerocorr), a use-after-free in m5pcal, and VDIF output-file truncation in m5subband. Most of the cppcheck 'allocation may fail' leads were noise and are not reported. I skimmed rather than fully traced fixmark5b, test5b, test_unpacker and the first half of test_mark5_stream.

Not reviewed: libraries/mark5access/examples/test_mark5_stream.c lines 1-200 (only the disabled #if 0 helpers test0-test4 and the start of the file were skimmed); libraries/mark5access/examples/test_unpacker.c lines 1-40 (header and includes); libraries/mark5access/examples/m5subband.c lines 1-120 (includes, defines and type declarations); libraries/mark5access/examples/m5timeseries.c, m5fold.c, m5spec.c and m5fb.c: usage and help text only skimmed

Files: `libraries/mark5access/examples/directory2filelist.c`, `libraries/mark5access/examples/fixmark5b.c`, `libraries/mark5access/examples/m5bstate.c`, `libraries/mark5access/examples/m5bsum.c`, `libraries/mark5access/examples/m5d.c`, `libraries/mark5access/examples/m5fb.c`, `libraries/mark5access/examples/m5findformats.c`, `libraries/mark5access/examples/m5fold.c`, `libraries/mark5access/examples/m5pcal.c`, `libraries/mark5access/examples/m5slice.c`, `libraries/mark5access/examples/m5spec.c`, `libraries/mark5access/examples/m5subband.c`, `libraries/mark5access/examples/m5test.c`, `libraries/mark5access/examples/m5time.c`, `libraries/mark5access/examples/m5timeseries.c`, `libraries/mark5access/examples/m5tsys.c`, `libraries/mark5access/examples/makeheader.c`, `libraries/mark5access/examples/phxsel.c`, `libraries/mark5access/examples/test5b.c`, `libraries/mark5access/examples/test_mark5_stream.c`, `libraries/mark5access/examples/test_unpacker.c`, `libraries/mark5access/examples/zerocorr.c`

</details>
<!-- review:units:end -->

## Issues

### MARK5ACCESS-1: mark5_stream_snprint passes the full buffer length to every appended snprintf
<!-- review:issue MARK5ACCESS-1 key=65d243aba842 unit=mark5access-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark5access/mark5access/mark5_stream.c:1453`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L1449-L1473) in `mark5_stream_snprint` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
        snprintf(str, maxLength, "Mark5 stream: %p stream=%s format=%s = %d ", ms, ms->streamname,ms->formatname, ms->format );

        if(ms->mjd >= 0)
        {
            snprintf(str +strlen(str), maxLength, "start mjd/sec = %d %05d.%09d frame duration = %8.2f ns framenum = %lld", ms->mjd, ms->sec, ms->ns,ms->framens,  ms->framenum);
        }
        if(ms->samprate > 0)
        {
            snprintf(str +strlen(str), maxLength," sample rate = %lld Hz", (long long)ms->samprate );
        }
        snprintf(str +strlen(str), maxLength, " offset = %d framebytes = %d bytes", ms->frameoffset,ms->framebytes);
        snprintf(str +strlen(str), maxLength, " datasize = %d bytes", ms->databytes);
        snprintf(str +strlen(str), maxLength, " frames per period = %d", ms->framesperperiod);
        snprintf(str +strlen(str), maxLength, " bits = %d", ms->nbit);
        snprintf(str +strlen(str), maxLength, " alignment seconds = %d", ms->alignmentseconds);
        
        snprintf(str +strlen(str), maxLength, " sample granularity = %d", ms->samplegranularity);
        snprintf(str +strlen(str), maxLength, " frame granularity = %d", ms->framegranularity);
        snprintf(str +strlen(str), maxLength, "  gframens = %d", ms->gframens);
        snprintf(str +strlen(str), maxLength, " payload offset = %d", ms->payloadoffset);
        snprintf(str +strlen(str), maxLength, " read position = %d", ms->readposition);
	if(ms->datawindow)
	{
            snprintf(str +strlen(str), maxLength, "  data window size = %lld bytes", ms->datawindowsize);
	}
```

Each append is `snprintf(str+strlen(str), maxLength, ...)`. The size argument should be the space remaining (`maxLength - strlen(str)`), but it is the whole `maxLength`. Once the text gets near the end of the buffer, later appends write past it. The message is long (about 400 characters when every field is printed), so an ordinary 256-byte or similar caller buffer is overrun. The first snprintf also does not guard against truncation before `strlen` is used.

**When it goes wrong:** Call mark5_stream_snprint with a buffer of 256 to 512 bytes on a stream with mjd >= 0, samprate > 0 and a datawindow, so that every field is printed.

**Suggested fix:** Track the used length and pass `maxLength - used` to each snprintf, stopping when `used >= maxLength`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-2: Failed format probing in new_mark5_format_from_stream leaks the stream, buffer and file descriptor
<!-- review:issue MARK5ACCESS-2 key=be3a61047c8a unit=mark5access-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** resource
- **Where:** [`libraries/mark5access/mark5access/mark5_stream.c:1229`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L1016-L1232) in `new_mark5_format_from_stream` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	mf = (struct mark5_format *)calloc(1, sizeof(struct mark5_format));
	
	ms = (struct mark5_stream *)calloc(1, sizeof(struct mark5_stream));
	
	if(set_stream(ms, s) < 0)
	{
		free(mf);
		free(ms);

		fprintf(m5stderr, "new_mark5_format_from_stream: Incomplete stream.\n");
		
		return 0;
	}

	status = s->init_stream(ms);
	if(status < 0)
	{
		free(mf);
		delete_mark5_stream(ms);
		fprintf(m5stderr, "new_mark5_format_from_stream: init_stream() failed\n");
		
		return 0;
	}

	/* Now go through known formats, looking for a match with the data */
	
	/* Mark5b */
	f = new_mark5_format_mark5b(0, 16, 2, 1);
	set_format(ms, f);
	status = mark5_format_init(ms);
```

When no format matches, the code does `free(mf); free(ms);` instead of `delete_mark5_stream(ms)`. This skips `final_stream`, so the `mark5_stream_file` struct, its 1 MB buffer and the open file descriptor leak. The set_stream failure path at line 1022 also does `free(ms)`, leaking the `inputdata` that `set_stream` already malloc'd. The `s` generic that the caller passes in is never freed on any path; bbsum.c:98 passes `new_mark5_stream_file(...)` directly, so it leaks on every call. This runs once per file for tools that probe many files (bbsum, directory scanners).

**When it goes wrong:** Probe a file that is not Mark5B, VLBA, Mark4, VDIF or CODIF, or probe many files in a loop.

**Suggested fix:** Replace `free(ms)` with `delete_mark5_stream(ms)` in both failure paths, and free `s` in the callers.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_stream.c:1299`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L1299), [`libraries/mark5access/mark5access/mark5_stream.c:350`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L350), [`libraries/mark5access/bbsum/bbsum.c:98`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/bbsum/bbsum.c#L98)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-3: D2K format name never matches: strncasecmp length 6 against a 4-character prefix
<!-- review:issue MARK5ACCESS-3 key=90d0f5992fbb unit=mark5access-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/mark5_stream.c:445`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L445-L447) in `new_mark5_format_generic_from_string` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	else if(strncasecmp(formatname, "D2K-", 6) == 0)
	{
		r = sscanf(formatname+6, "%d-%d-%d/%d", &a, &b, &c, &e);
```

`strncasecmp(formatname, "D2K-", 6)` compares 6 characters against a 4-character literal, so it only matches if the input is exactly "D2K-". The following `sscanf(formatname+6, ...)` also skips 6 characters instead of 4, so the first number would be lost even if it matched. D2K stream names therefore fall through to "Unknown format" or return 0. The same defect is in `new_mark5_format_from_name`.

**When it goes wrong:** Pass a format string such as "D2K-512-16-2".

**Suggested fix:** Use `strncasecmp(formatname, "D2K-", 4)` and `sscanf(formatname+4, ...)`.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_stream.c:736`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L736)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-4: 32-bit overflow in framesperperiod for high-rate Mbps formats
<!-- review:issue MARK5ACCESS-4 key=baa11cde97b7 unit=mark5access-core -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** integer
- **Where:** [`libraries/mark5access/mark5access/mark5_stream.c:790`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L785-L795) in `new_mark5_format_from_name` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
			F = MK5_FORMAT_VDIF;
			mbps = (double)b;
			databytes = a;
			framebytes = databytes + 32;
			framens = 1000.0*(8.0*databytes/(double)b);
			framesperperiod = (b*1000000)/(8*databytes);
			if(r > 4)
			{
				decimation = e;
			}
		}
```

`framesperperiod = (b*1000000)/(8*databytes)` multiplies two ints, and `b*1000000` overflows once Mbps > 2147. That is realistic for 4, 8 or 16 Gbps VDIF or Mark5B-style names. The result is a wrong or negative frames-per-period, and division by zero if the data size is 0. The same expression is used for Mark5B, KVN5B, D2K, VDIF, VDIFL and VDIFC. The VLBA/Mark4 `framens` calculation at lines 671, 691 and 966 also uses an integer division that is only exact when 20000*a*c*d is divisible by b.

**When it goes wrong:** Format string like "VDIF_8000-8192-8-2" or "Mark5B-4096-16-2".

**Suggested fix:** Compute in 64 bits: `(int)(((long long)b*1000000)/(8LL*databytes))`, and guard databytes == 0.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_stream.c:712`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L712), [`libraries/mark5access/mark5access/mark5_stream.c:730`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L730), [`libraries/mark5access/mark5access/mark5_stream.c:748`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L748), [`libraries/mark5access/mark5access/mark5_stream.c:831`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L831), [`libraries/mark5access/mark5access/mark5_stream.c:872`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L872), [`libraries/mark5access/mark5access/mark5_stream.c:671`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L671)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-5: mark6gather fileEndSummarizer dereferences unchecked fopen/malloc results
<!-- review:issue MARK5ACCESS-5 key=78f83d14ed4b unit=mark5access-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/mark5access/mark5access/mark6gather_mark5b.c:58`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark6gather_mark5b.c#L58-L70) in `fileEndSummarizer` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	in = fopen(F->fileName, "r");
		
	rv = fseeko(in, F->stat.st_size - S->bufferSize, SEEK_SET);
	if(rv != 0)
	{
		fclose(in);

		return (void *)(-7);
	}

	buffer = (unsigned char *)malloc(S->bufferSize);

	rv = fread(buffer, 1, S->bufferSize, in);
```

`fopen` is not checked before `fseeko(in, ...)`, so an unreadable file in the Mark6 set segfaults the worker thread and the whole process. The `malloc` result is also unchecked. In `summarizemark5bmark6`, the `calloc` and `malloc` for S and sumThread are unchecked, and the `pthread_create` result is ignored, so a failed create leads to `pthread_join` on an uninitialised thread id. Thread return values (the error codes) are discarded, so a failed file silently contributes zeros to the end time.

**When it goes wrong:** Mark6 scan with a file that cannot be opened (permissions, unmounted disk).

**Suggested fix:** Check `in == NULL` and `buffer == NULL` and return an error; check the `pthread_create` result and record per-file status.

**Same pattern at:** [`libraries/mark5access/mark5access/mark6gather_mark5b.c:170`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark6gather_mark5b.c#L170), [`libraries/mark5access/mark5access/mark6gather_mark5b.c:183`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark6gather_mark5b.c#L183)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-6: mark5_stream_copy advances to the next frame via ms->next without updating payload
<!-- review:issue MARK5ACCESS-6 key=12771b4b2806 unit=mark5access-core -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/mark5_stream.c:1593`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream.c#L1584-L1606) in `mark5_stream_copy` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	while(1)
	{
		nleft = ms->databytes - ms->readposition;
		if(nleft > nbytes)
		{
			memcpy(data, ms->payload+ms->readposition, nbytes);
			return 0;
		}
		memcpy(data, ms->payload+ms->readposition, nleft);
		if(ms->next(ms) < 0)
		{
			if(nbytes == nleft)
			{
				return 0;
			}
			else
			{
				return -1;
			}
		}
		nbytes -= nleft;
		data += nleft;
	}
```

When the request spans a frame boundary, the code calls `ms->next(ms)` directly instead of `mark5_stream_next_frame`. The next() callbacks only move `ms->frame` and set `readposition = 0`. They do not recompute `ms->payload`, validate, or run the blanker. The following iteration therefore copies from `ms->payload + 0`, which still points at the previous frame, so the data after the first frame boundary is a repeat of the old payload. For file streams `payload` points into a buffer that may also have been refilled.

**When it goes wrong:** Copy more bytes than remain in the current frame (nbytes > databytes - readposition).

**Suggested fix:** Call `mark5_stream_next_frame(ms)` (or set `ms->payload = ms->frame + ms->payloadoffset` after next) and treat its failure as end of data.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-7: mark5_stream_file_fill indexes files[] before checking curfile < nfiles; read errors are folded into n
<!-- review:issue MARK5ACCESS-7 key=434f5537ff19 unit=mark5access-core -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/mark5access/mark5access/mark5_stream_file.c:98`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream_file.c#L87-L122) in `mark5_stream_file_fill` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	else
	{
		while(n < length)
		{
			if(F->in >= 0)
			{
				close(F->in);
			}
			F->in = -1;
			F->curfile++;
			
			snprintf(ms->streamname, MARK5_STREAM_ID_LENGTH, "File-%d/%d=%s", F->curfile, F->nfiles, F->files[F->curfile]);
			if(F->curfile >= F->nfiles)
			{
				break;
			}
			F->in = open(F->files[F->curfile], O_RDONLY);
			if(F->in < 0)
			{
				fprintf(m5stderr, "File cannot be opened (2) : <%s> : in = %d\n", F->files[F->curfile], F->in);
				perror(0);

				return -1;
			}
			err = fstat(F->in, &fileStatus);
			if(err < 0)
			{
				fprintf(m5stderr, "Error looking at file (2) : <%s> : err = %d\n", F->files[F->curfile], err);
				perror(0);

```

After the last file is exhausted, `curfile` is incremented to `nfiles` and `F->files[F->curfile]` is read by `snprintf` before the `curfile >= nfiles` test. With the maximum 32 files that reads one row past the array. The initial `n = read(...)` may be -1 on I/O error, and `n += read(...)` at line 121 may add -1 again, so `n` can be negative and the following `n < ms->framebytes` test then reports end of data. An I/O error is therefore indistinguishable from EOF. `mark5_stream_file_init` also stores `r` (possibly -1) in `buffersize` and `datawindowsize` (line 206).

**When it goes wrong:** A stream built with 32 input files read to the end; or a read() error on the underlying file.

**Suggested fix:** Move the `curfile >= nfiles` test before the `snprintf`; check read() < 0 explicitly in fill and init.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_stream_file.c:202`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_stream_file.c#L202)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-8: bbsum: wrong open() check and unbounded sprintf into a 256-byte buffer
<!-- review:issue MARK5ACCESS-8 key=89fc709be4aa unit=mark5access-core -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark5access/bbsum/bbsum.c:175`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/bbsum/bbsum.c#L175-L177) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	sprintf(pattern, "%s/*", argv[1]);

	glob(pattern, 0, 0, &files);
```

`sprintf(pattern, "%s/*", argv[1])` overflows `pattern[256]` for a long directory argument. In `summarize`, `if(!in)` tests for fd 0 rather than `in < 0`, so a failed open is reported only via the later fstat error. `glob()` is not checked and `files` is not freed with `globfree`. `mjd = atof(argv[2])` is also documented inconsistently with the usage text, which describes a different argument list.

**When it goes wrong:** Run bbsum with a directory path longer than about 253 characters.

**Suggested fix:** Use snprintf(pattern, sizeof pattern, ...), `if(in < 0)`, and check glob's return value.

**Same pattern at:** [`libraries/mark5access/bbsum/bbsum.c:79`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/bbsum/bbsum.c#L79)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-9: find_vdif_frame / find_vdifl_frame underflow the unsigned search bound and can read past the buffer
<!-- review:issue MARK5ACCESS-9 key=5fc241f80847 unit=mark5access-formats -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** integer
- **Where:** [`libraries/mark5access/mark5access/format_vdif.c:8295`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L8285-L8322) in `find_vdif_frame` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	for(fs = fs0; fs <= fs1; ++fs)
	{
		size_t maxOffset;

		if(!is_legal_vdif_framesize(fs))
		{
			continue;
		}

		maxOffset = 5*fs;	/* check over a maximum of 5 frame lengths */
		if(maxOffset > length - fs - 32)
		{
			maxOffset = length - fs - 32;
		}

		for(*offset = 0; *offset < maxOffset; *offset += 8)
		{
			unsigned int secA, secB;
			unsigned int refEpochA, refEpochB;
			unsigned int fsA, fsB;
			const unsigned int *frame;

			frame = ((unsigned int *)data) + *offset/4;
			secA      = frame[0] & 0x3FFFFFFF;
			refEpochA = (frame[1] >> 24) & 0x3F;
			fsA       = (frame[2] & 0x00FFFFFF) << 3;
			frame += fs/4;
			secB      = frame[0] & 0x3FFFFFFF;
			refEpochB = (frame[1] >> 24) & 0x3F;
			fsB       = (frame[2] & 0x00FFFFFF) << 3;
```

`length` is size_t and `fs` is int, so `length - fs - 32` wraps to a huge value when the buffer is shorter than fs+32. `maxOffset` stays at `5*fs`, and the code then reads `frame[0..2]` at `offset` and at `offset+fs`. Neither read is bounded by `length`. The loop tries every legal fs from 40 to 8232 when `*framesize` is 0, so a buffer of a few KB is enough to trigger it. `*framesize = fs` also dereferences `framesize` unconditionally, although the entry code tests `framesize &&`. A NULL `framesize` is therefore accepted and then crashes on a successful match.

**When it goes wrong:** Calling find_vdif_frame() with *framesize == 0 on a short buffer (e.g. a 4 kB read of a small or truncated file), or with framesize == NULL on data that matches.

**Suggested fix:** Skip fs when length < (size_t)fs + 32 + 16 (continue); compute maxOffset only after that check; require framesize != NULL.

**Same pattern at:** [`libraries/mark5access/mark5access/format_vdif.c:8355`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L8355), [`libraries/mark5access/mark5access/format_vdif.c:8379`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L8379)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-10: find_codif_frame bounds check multiplies the offset and does not protect the reads
<!-- review:issue MARK5ACCESS-10 key=01bed3e40903 unit=mark5access-formats -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark5access/mark5access/format_codif.c:4805`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_codif.c#L4796-L4812) in `find_codif_frame` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    for (*offset=0; *offset<length; (*offset)++) {
      header = (codif_header*)(data + *offset);
      
      if (header->sync != CODIF_SYNC) continue; // Sync

      fsA = getCODIFFrameBytes(header);
      if (!is_legal_codif_framesize(fsA)) {
	//continue;
      }
      if (fsA+*offset*2*CODIF_HEADER_BYTES> length) continue;  // Need two frame headers plus offset

      secA = header->seconds;
      refEpochA = header->epoch;
      versionA = header->version;
      chanA = getCODIFNumChannels(header);

      header = (codif_header*)(data + *offset + fsA + CODIF_HEADER_BYTES);
```

The test `fsA + *offset*2*CODIF_HEADER_BYTES > length` should be `*offset + fsA + 2*CODIF_HEADER_BYTES > length`. Because the offset is multiplied by 128, the check rejects valid frames at large offsets, so legitimate data may not be found. At small offsets it passes when fsA is close to `length`, and the second header is then read at `data + offset + fsA + 64`, past the end of the buffer. The first header at `data+offset` is also read for offsets up to `length-1`, with no room for a full header. The size check `is_legal_codif_framesize` is commented out, so a garbage fsA from a random sync match is accepted. `length` is int and `*offset` is size_t, which gives a signed/unsigned comparison.

**When it goes wrong:** Searching a short buffer, or one whose first CODIF header is near the end. The same happens when a spurious sync word has a large frame-length field.

**Suggested fix:** Replace the check with `if(*offset + fsA + 2*CODIF_HEADER_BYTES > (size_t)length) continue;` and limit the loop to `*offset + CODIF_HEADER_BYTES <= length`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-11: blank_vdif_EDV4 computes the valid mask with int shifts and can divide by zero
<!-- review:issue MARK5ACCESS-11 key=4cca705e2c7a unit=mark5access-formats -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/format_vdif.c:8507`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L8504-L8538) in `blank_vdif_EDV4` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	nChan = 1 << (V->nchan);
	frameLength = V->framelength8 * 8;
	sampPerFrame = (frameLength - 32)*8/(nChan*(V->nbits + 1));
	goodMask = (1 << nChan) - 1;

	d = nChan / V->masklength;

	for(c = 0; c < nChan; ++c)
	{
		invalidsamples[c] = 0;
	}

	frameNum = offsetsamples / sampPerFrame;
	V = (const vdif_edv4_header *)(packed + frameNum*frameLength);
	start = offsetsamples % sampPerFrame;
	if(start + nsamp < sampPerFrame)
	{
		end = start + nsamp;
	}
	else
	{
		end = sampPerFrame;
	}

	v = 0;
	for(;;)
	{
		N = end - start;
		if(V->invalid == 0 && V->validitymask != goodMask)
		{
```

`goodMask = (1 << nChan) - 1` uses an int shift by the channel count. This is undefined for nChan >= 32 and wrong for nChan = 64. The mask should be `masklength` bits wide (up to 64), not nChan bits. `1 << (c/d)` is also an int shift, so it is undefined for masklength > 31, and the test against the uint64 validitymask only covers 31 bits. `d = nChan / masklength` is 0 whenever masklength > nChan, and `c/d` then divides by zero. The header documents masklength as 'equal to, or exact divisor of' the channel count. A frame that violates this, or has a corrupt masklength, crashes the process. The same applies to the complex version. `sampPerFrame` is also never checked for zero before `offsetsamples / sampPerFrame`.

**When it goes wrong:** EDV4 data with nchan field >= 5 (32+ channels) or masklength greater than the channel count, e.g. a corrupt header with masklength=64 on a 16-channel frame.

**Suggested fix:** Use `goodMask = (masklength==64) ? ~0ULL : ((1ULL<<masklength)-1)`, `1ULL<<(c/d)`, and return early if `d < 1` or `sampPerFrame < 1`.

**Same pattern at:** [`libraries/mark5access/mark5access/format_vdif.c:8576`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L8576)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-12: Buffer-limit check in vdif init casts an integer to a pointer
<!-- review:issue MARK5ACCESS-12 key=f569e6a8a2b0 unit=mark5access-formats -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/format_vdif.c:7557`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L7555-L7567) in `mark5_format_vdif_init` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		else if(f->databytesperpacket != dataframelength - f->frameheadersize)
		{
			if ((((char*)ms->frame) + dataframelength) <= (((char*)ms->datawindowsize) + ms->datawindowsize))
			{
				fprintf(m5stderr, "VDIF Warning: Changing databytesperpacket from %d to %d\n",
					f->databytesperpacket, dataframelength - f->frameheadersize);
				f->databytesperpacket = dataframelength - f->frameheadersize;
			}
			else
			{
				fprintf(m5stderr, "VDIF Warning: Ignoring databytesperpacket change from %d to %d as it would exceed buffer\n",
					f->databytesperpacket, dataframelength - f->frameheadersize);
			}
```

The check `frame + dataframelength <= (char*)ms->datawindowsize + ms->datawindowsize` casts the integer size to a pointer and adds the size again. The intended bound is `ms->datawindow + ms->datawindowsize`. The test is therefore almost always true (the pointer value is only the size × 2), and the 'would exceed buffer' protection never works. A header that claims a frame larger than the data window is accepted, which sets a too-large `databytesperpacket`/`framebytes` and later makes the decoders read beyond the window. The check also does not guard against a `dataframelength` smaller than the header size.

**When it goes wrong:** Opening a VDIF stream whose first frame header has a frame-length field that differs from the configured databytesperpacket and exceeds the data window. This could be a corrupt header or a mis-configured packet size.

**Suggested fix:** Compare `(ms->frame + dataframelength) <= (ms->datawindow + ms->datawindowsize)`, and reject `dataframelength <= f->frameheadersize`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-13: new_mark5_format_vdif divides by zero when databytesperpacket is 0
<!-- review:issue MARK5ACCESS-13 key=9a0ec0cfe078 unit=mark5access-formats -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** integer
- **Where:** [`libraries/mark5access/mark5access/format_vdif.c:7689`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L7684-L7693) in `new_mark5_format_vdif` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
struct mark5_format_generic *new_mark5_format_vdif(int Mbps,
        int nchan, int nbit, int decimation,
        int databytesperpacket, int frameheadersize, int usecomplex)
{
	int alignmentseconds = 1;
	int framesperperiod = (int)(((uint64_t)1000000)*Mbps/(databytesperpacket*8));

	return new_mark5_format_generalized_vdif(framesperperiod, alignmentseconds, nchan,
		nbit, decimation, databytesperpacket, frameheadersize, usecomplex);
}
```

`framesperperiod = 1000000*Mbps/(databytesperpacket*8)` is evaluated before any validation. The init code explicitly supports databytesperpacket==0 meaning 'derive it from the data header' (see 7551). With 0 here the integer division raises SIGFPE. `databytesperpacket*8` can also overflow int for very large packets. In the generalized constructor, a failed `calloc` of `v`/`f` is dereferenced immediately (7765), and the 'framegranularity *= 2' loop in init (7463) can miss valid non-power-of-two granularities. CODIF uses `++` there.

**When it goes wrong:** Calling new_mark5_format_vdif(Mbps, nchan, nbit, 1, 0, ...) to auto-detect the packet size, or a mark5_stream_open() format string with a zero data size.

**Suggested fix:** Return 0 (with a message) if databytesperpacket <= 0, or compute framesperperiod only if it is non-zero.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-14: CODIF init returns 0 (success) when no decoder can be set
<!-- review:issue MARK5ACCESS-14 key=b01d222a0f07 unit=mark5access-formats -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`libraries/mark5access/mark5access/format_codif.c:4237`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_codif.c#L4232-L4238) in `mark5_format_codif_init` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		status = set_decoder(ms->nbit, ms->nchan, header->iscomplex, &ms->decode, &ms->complex_decode, &ms->count);
	
		if (!status) {
		  fprintf(m5stderr, "CODIF: Unsupported combination channels=%d and bits=%d for %s\n", ms->nchan, ms->nbit,
			  ms->streamname);
		  return 0;
		}
```

When set_decoder() fails for the combination of nbit/nchan/complex found in the first frame header, the function prints a message and `return 0`. Every other failure path in this function returns -1, and 0 means success. The caller proceeds with `decode` and `complex_decode` NULL, and the first decode call then jumps through a NULL pointer. The mismatch warning at 4210 also prints `header->nbits` (raw field, nbit-1) instead of the decoded bits. Also, `ms->nchan`/`ms->nbit` are overwritten before the decoder is validated, so the structure is left half-initialised.

**When it goes wrong:** A CODIF stream whose header says e.g. 3 channels at 8 bits, 16 channels at 4 bits, or any other combination absent from set_decoder's table.

**Suggested fix:** `return -1;` at line 4237.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-15: get_vdif_threads / get_codif_threads underflow `length-32` and use a signed/unsigned frame size
<!-- review:issue MARK5ACCESS-15 key=43c1f6da2e42 unit=mark5access-formats -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** integer
- **Where:** [`libraries/mark5access/mark5access/format_vdif.c:8412`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_vdif.c#L8405-L8424) in `get_vdif_threads` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
int get_vdif_threads(const unsigned char *data, size_t length, int dataframesize)
{
	const int maxThreads = 128;
	size_t i;
	unsigned short int threads[maxThreads];
	unsigned int nThread = 0;

	for(i = 0; i < length-32; i += dataframesize)
	{
		const unsigned int *frame;
		unsigned short int thread;
		unsigned short int t; 
		
		frame = (unsigned int *)(data+i);

		// sanity check that we are still in sync
		if(dataframesize != (frame[2] & 0x00FFFFFF) << 3)
		{
			break;
		}
```

`length` is size_t, so `length-32` wraps when length < 32. The loop then reads frame headers far beyond the buffer. `i += dataframesize` is a size_t plus a signed int. With dataframesize <= 0, `i` never advances or wraps backwards. The loop also only requires 32 bytes remaining, not a whole frame (`i + dataframesize`), though only the header is read. The comparison `dataframesize != (frame[2] & 0x00FFFFFF) << 3` mixes int with unsigned. The same code is duplicated in get_codif_threads.

**When it goes wrong:** Calling with a short buffer (< 32 bytes) or dataframesize of 0 from a failed frame-size search.

**Suggested fix:** Return 0 if `length < 32 || dataframesize <= 0`; loop `while(i + 32 <= length)`.

**Same pattern at:** [`libraries/mark5access/mark5access/format_codif.c:4906`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/format_codif.c#L4906)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-16: Mark5B/D2K/KVN5B genheaders write every sync word to the same address
<!-- review:issue MARK5ACCESS-16 key=442d00dc2b0f unit=mark5access-formats -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/mark5_format_mark5b.c:198`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark5b.c#L192-L200) in `mark5_format_mark5b_genheaders` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	for(i = 0; i < n; i += ms->framegranularity)
	{
		int f;

		for(f = 0; f < ms->framegranularity; ++f)
		{
			*((unsigned int *)where) = mark5bSync;
		}
	}
```

The loops over `n` frames and `framegranularity` repeatedly store the sync word to `*where`, and `where` is never advanced by `framebytes`. Only the first frame header gets a sync word. All the others are left untouched. `i += framegranularity` with the inner loop also writes granularity words per step, which is not one per frame.

**When it goes wrong:** Any caller of ms->genheaders() with n > 1 to build a synthetic multi-frame buffer.

**Suggested fix:** `*((unsigned int*)(where + (i+f)*ms->framebytes)) = mark5bSync;` for i+f < n.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_format_d2k.c:204`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_d2k.c#L204), [`libraries/mark5access/mark5access/mark5_format_kvn5b.c:192`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_kvn5b.c#L192)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-17: Mark5B/D2K init: integer division loses the sample rate and 1e9 % framesperperiod may divide by zero
<!-- review:issue MARK5ACCESS-17 key=7ee830e94789 unit=mark5access-formats -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** units
- **Where:** [`libraries/mark5access/mark5access/mark5_format_mark5b.c:2906`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark5b.c#L2894-L2908) in `mark5_format_mark5b_init` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
			if(ns1 != ms->ns)
			{
				ms->framens = (ns1 - ms->ns)/k;

				/* get time again so ms->framens is used */
				ms->gettime(ms, &ms->mjd, &ms->sec, &dns);
				ms->ns = (int)(dns + 0.5);

				if(ms->framens <= 0)
				{
					ms->framens += 1000000000;
				}
				ms->samprate = ms->framesamples*(1000000000/ms->framens);
				datarate = ms->samprate*ms->nbit*ms->nchan/1000000;
				if(datarate != (int)(ms->Mbps + 0.5))
```

In the auto-detect branch, `ms->framens` is double but `(ns1 - ms->ns)/k` is int division, and `1000000000/ms->framens` is evaluated in a double context only because framens is double. The line is flagged as integer division. The result is truncated framens, so `samprate` and the derived `datarate` can be off for frame times that are not whole ns (e.g. 39062.5 ns for 2048 Mbps), and the 'data rate disagrees' warning triggers spuriously. In the D2K version (mark5_format_d2k.c:2917) `1000000000 % ms->framesperperiod` is evaluated unconditionally; framesperperiod is 0 when Mbps is 0, giving SIGFPE. The Mark5B version guards it with `framesperperiod > 0`.

**When it goes wrong:** D2K stream opened with Mbps=0 (auto-detect), or Mark5B auto-detect on a rate with a non-integer-ns frame time.

**Suggested fix:** Use `(double)(ns1 - ms->ns)/k`; in D2K guard with `ms->framesperperiod > 0` as Mark5B does.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_format_d2k.c:2877`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_d2k.c#L2877), [`libraries/mark5access/mark5access/mark5_format_d2k.c:2917`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_d2k.c#L2917), [`libraries/mark5access/mark5access/mark5_format_kvn5b.c:2917`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_kvn5b.c#L2917)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-18: Format constructors dereference unchecked calloc results and continue after invalid decimation
<!-- review:issue MARK5ACCESS-18 key=bd95c2083f24 unit=mark5access-formats -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`libraries/mark5access/mark5access/mark5_format_mark5b.c:3022`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark5b.c#L3014-L3025) in `new_mark5_format_mark5b` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	else if(decimation == 2)
	{
		decoderindex += 12;
	}
	else if(decimation % 4 == 0)  /* all multiples of 4 */
	{
		decoderindex += 24;
	}
	else
	{
		fprintf(m5stderr, "decimation must be 1, 2 or a multiple of 4\n");
	}
```

When decimation is not 1, 2 or a multiple of 4, only a message is printed and decoding continues with `decoderindex` unchanged. This silently selects the decimation-1 decoder (when nbit/nbitstream are valid) and yields wrong sample counts, since `ms->decimation` is still stored. The `calloc` results for `m` and `f` are used without a NULL check. The same constructor pattern is used in D2K, KVN5B, VDIF and CODIF.

**When it goes wrong:** decimation of 3, 5, 6, 7 etc. passed to new_mark5_format_mark5b / d2k / kvn5b; memory exhaustion for the allocation.

**Suggested fix:** Add `return 0;` after the decimation error message and check `m && f` after the callocs.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_format_d2k.c:2980`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_d2k.c#L2980), [`libraries/mark5access/mark5access/mark5_format_kvn5b.c:3110`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_kvn5b.c#L3110)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-19: Mark4 decimated 16/32/64-track decoders advance the frame counter by 1 per iteration, so they read past the payload
<!-- review:issue MARK5ACCESS-19 key=d5acc355414a unit=mark5access-formats-vlba -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/mark5_format_mark4.c:5503`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L5493-L5504) in `mark4_decode_2bit_32track_fanout1_decimation2` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		{
			fp0 = lut2bit2[buf[i]];
			i++;
			fp1 = lut2bit2[buf[i]];
			i++;
			fp2 = lut2bit2[buf[i]];
			i++;
			fp3 = lut2bit2[buf[i]];
			i += 5;
		}
		m++;

```

In these decoders `m` is the tick counter that triggers `mark5_stream_next_frame()` when it reaches PAYLOADSIZE. In the decimation 2 and 4 variants `i` advances 2 or `decimation` ticks per output sample, but `m` is only incremented by 1. The frame switch therefore comes after twice (or `decimation` times) the real payload, and `i` runs past the end of the payload into the next frame's header and data. The blank-zone arrays (`blankzonestartvalid[zone]`) are also indexed with a `zone` beyond the end of the table. The same functions in mark5_format_vlba.c and mark5_format_vlba_nomod.c use `m += 2` / `m += df2` (e.g. vlba.c:5582, 5659); mark4.c does this correctly only for 2-bit 64-track fanout1 (6134, 6230) and 64-track fanout2 dec4 (6499).

**When it goes wrong:** Opening Mark4 data with 16, 32 or 64 tracks, fanout 1 (or fanout 2 for decimation 4), decimation 2 or 4 (or 4 and higher), and decoding more than one frame. Examples are 2-bit 32-track fanout1 /2, or 1-bit 16-track fanout1 /2 or /4.

**Suggested fix:** Match the VLBA code: use `m += 2` in the decimation-2 variants and `m += df2` (decimation, or decimation/2 for fanout 2) in the decimation-4 variants, with `df2` set up as in vlba.c.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_format_mark4.c:5574`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L5574), [`libraries/mark5access/mark5access/mark5_format_mark4.c:5778`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L5778), [`libraries/mark5access/mark5access/mark5_format_mark4.c:1863`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L1863), [`libraries/mark5access/mark5access/mark5_format_mark4.c:1930`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L1930), [`libraries/mark5access/mark5access/mark5_format_mark4.c:2122`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L2122), [`libraries/mark5access/mark5access/mark5_format_mark4.c:2453`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L2453), [`libraries/mark5access/mark5access/mark5_format_mark4.c:2540`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L2540), [`libraries/mark5access/mark5access/mark5_format_mark4.c:2784`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L2784), [`libraries/mark5access/mark5access/mark5_format_mark4.c:3211`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L3211), [`libraries/mark5access/mark5access/mark5_format_mark4.c:3338`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L3338), [`libraries/mark5access/mark5access/mark5_format_mark4.c:3686`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L3686), [`libraries/mark5access/mark5access/mark5_format_mark4.c:4975`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L4975), [`libraries/mark5access/mark5access/mark5_format_mark4.c:5034`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L5034), [`libraries/mark5access/mark5access/mark5_format_mark4.c:5206`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L5206)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-20: Valid-sample count returned by decimated fanout decoders and counters is over-subtracted and can go negative
<!-- review:issue MARK5ACCESS-20 key=3f7d01e4036b unit=mark5access-formats-vlba -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark5access/mark5access/mark5_format_vlba.c:6855`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L6809-L6855) in `vlba_decode_2bit_64track_fanout4_decimation4` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	for(o = 0; o < nsamp; ++o)
	{
		zone = i >> l2;

		if(8*i <  ms->blankzonestartvalid[zone] || 
		   8*i >= ms->blankzoneendvalid[zone])
		{
			fp0 = fp1 = fp2 = fp3 = fp4 = fp5 = fp6 = fp7 = zeros;
			++nblank;
		}
		else
		{
			bits = reorder64(buf[i]);
			fp0 = lut2bit1[modulate[i]][bytes[0]];
			fp1 = lut2bit1[modulate[i]][bytes[1]];
			fp2 = lut2bit1[modulate[i]][bytes[2]];
			fp3 = lut2bit1[modulate[i]][bytes[3]];
			fp4 = lut2bit1[modulate[i]][bytes[4]];
			fp5 = lut2bit1[modulate[i]][bytes[5]];
			fp6 = lut2bit1[modulate[i]][bytes[6]];
			fp7 = lut2bit1[modulate[i]][bytes[7]];
		}
		i += df;
		
		data[0][o] = fp0[0];
		data[1][o] = fp2[0];
		data[2][o] = fp1[0];
		data[3][o] = fp3[0];
		data[4][o] = fp4[0];
		data[5][o] = fp6[0];
```

A blanked iteration costs `nblank` of one iteration, but the return value subtracts `4*nblank` (or `2*nblank`). In fanout4 decimation 4 each iteration produces exactly one sample, and in fanout4 decimation 2 it produces two. In the fanout2 decimation 2 and 4 decoders each iteration produces one sample but `2*nblank` is subtracted. The function returns `nsamp - 4*nblank`, which is wrong and can be negative. Callers that treat a negative return as an error, or use the count as a validity fraction, will mis-handle frames that are partly blanked. The corresponding vlba_count_* functions have the same pattern (e.g. 9414 and 9478 for 64-track fanout4 dec2/dec4).

**When it goes wrong:** Decimation 2 or 4 with fanout 4 (and decimation 2 or 4 with fanout 2), when the payload contains blanked (invalid) samples.

**Suggested fix:** Return `nsamp - nblank*(samples produced per iteration)`: 2 for fanout4 dec2, 1 for fanout4 dec4 and for fanout2 dec2/dec4.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_format_vlba.c:6789`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L6789), [`libraries/mark5access/mark5access/mark5_format_vlba.c:5895`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L5895), [`libraries/mark5access/mark5access/mark5_format_vlba.c:9414`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L9414), [`libraries/mark5access/mark5access/mark5_format_vlba.c:9478`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L9478), [`libraries/mark5access/mark5access/mark5_format_mark4.c:6698`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L6698), [`libraries/mark5access/mark5access/mark5_format_mark4.c:6764`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_mark4.c#L6764), `libraries/mark5access/mark5access/mark5_format_vlba_nomod.c`

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-21: Shared modulate table is published before it is filled, and its allocation is not checked
<!-- review:issue MARK5ACCESS-21 key=dda85b2b1fd9 unit=mark5access-formats-vlba -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** concurrency
- **Where:** [`libraries/mark5access/mark5access/mark5_format_vlba.c:164`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L157-L186) in `initmodulate` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
static void initmodulate()
{
	int i, n, k;
	unsigned int ff[16] = {1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1};
	
	if(!modulate) 
	{
		modulate = (unsigned int *)calloc(PAYLOADSIZE, sizeof(unsigned int));
	}
	
	for(i = 0; i < PAYLOADSIZE; ++i)
	{
		k = ff[10] ^ ff[12] ^ ff[13] ^ ff[15];
		for(n = 15; n > 0; --n)
		{
			ff[n] = ff[n-1];
		}
		ff[0] = k;
		modulate[i] = k;
		if(i % 8 == 7) /* Skip the parity bit */
		{
			k = ff[10] ^ ff[12] ^ ff[13] ^ ff[15];
			for(n = 15; n > 0; --n)
			{
				ff[n] = ff[n-1];
			}
			ff[0] = k;
		}
	}
}
```

`modulate` is a process-wide static, assigned from `calloc` before the LFSR loop fills it, and `new_mark5_format_vlba` uses `if(!modulate)` as the 'initialised' flag (9612). A second thread that opens a VLBA stream while the first is still inside `initmodulate()` sees a non-NULL, zero-filled table. It then skips `initmodulate()` and `initluts()` and can decode with all-zero modulation and uninitialised LUTs. The `calloc` result is never checked, so a failed allocation crashes at `modulate[i] = k`.

**When it goes wrong:** Several threads calling mark5_open_stream (or new_mark5_format_vlba) concurrently for the first time in a process.

**Suggested fix:** Guard initialisation with pthread_once or a mutex, build the table in a local array, and publish `modulate` last.

**Same pattern at:** [`libraries/mark5access/mark5access/mark5_format_vlba.c:9612`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba.c#L9612)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-22: vlba_nomod_final frees formatdata but leaves the pointer dangling
<!-- review:issue MARK5ACCESS-22 key=e2d2caf7e6be unit=mark5access-formats-vlba -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** memory
- **Where:** [`libraries/mark5access/mark5access/mark5_format_vlba_nomod.c:6852`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/mark5access/mark5_format_vlba_nomod.c#L6843-L6856) in `mark5_format_vlba_nomod_final` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
static int mark5_format_vlba_nomod_final(struct mark5_stream *ms)
{
	if(!ms)
	{
		return -1;
	}

	if(ms->formatdata)
	{
		free(ms->formatdata);
	}

	return 0;
}
```

Unlike the VLBA and Mark4 versions (vlba.c:9596, mark4.c:6885), which set `ms->formatdata = 0` after the free, this one does not. mark5_stream.c calls `final_format(ms)` on an init failure (e.g. lines 342-344, 1048-1050) and again from delete_mark5_stream (1388-1390). Any path that reaches both calls frees the same block twice.

**When it goes wrong:** The nomod format fails `init_format` (e.g. no frame found in the data window), and the caller then deletes the stream.

**Suggested fix:** Add `ms->formatdata = 0;` after `free(ms->formatdata);`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-23: m5bstate reads bstate[i][2] past the 2-element array for 1-bit data (and complex gain/percentages use the wrong sum)
<!-- review:issue MARK5ACCESS-23 key=e97203c2c4f2 unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark5access/examples/m5bstate.c:218`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5bstate.c#L215-L222) in `process_realdata` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    }
    /* Haystack gain correction calculation */
	      
    x = (double) (bstate[i][1] + bstate[i][2]) / sum;
    gfact[i] = sqrt (-4 / (M_PI * a) - log (1 - x*x)
		     + 2 * sqrt (pow (2 / (M_PI * a) + log (1 - x*x) / 2, 2)
				 - log (1-x*x)/a)) / 0.91;
    printf("%5.2lf", gfact[i]);  
```

For nbit==1, nstates is 2, so bstate[i] holds only 2 longs. The gain-factor calculation still reads bstate[i][1] + bstate[i][2], which is a heap over-read of uninitialised memory, so the printed gfact for 1-bit data is garbage. The 1-bit gain calculation should use only the two real states. process_complexdata has the same formula at line 375. It also computes 'sum' over only the first nstates entries (line 360) while printing percentages for all nstates*2 entries (line 371), so the imaginary-part percentages are wrong.

**When it goes wrong:** Run m5bstate on any 1-bit recording (e.g. MKIV1_4-128-2-1 or Mark5B-512-16-1). Complex 1-bit or 2-bit data (VDIFC) triggers the sum problem.

**Suggested fix:** Only compute gfact for nbit==2 (or index the 1-bit case with bstate[i][1] alone). In the complex case, sum over j < 2*nstates, or per real/imaginary half.

**Same pattern at:** [`libraries/mark5access/examples/m5bstate.c:375`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5bstate.c#L375), [`libraries/mark5access/examples/m5bstate.c:360`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5bstate.c#L360)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-24: m5pcal uses ms->nchan after delete_mark5_stream (use after free)
<!-- review:issue MARK5ACCESS-24 key=e3f60d7a7ade unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark5access/examples/m5pcal.c:514`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5pcal.c#L510-L519) in `pcal` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	/* Clean up */
	fclose(out);

	delete_mark5_stream(ms);
	for(i = 0; i < ms->nchan; ++i)
	{
		free(data[i]);
	}
	free(data);
	data = 0;
```

The cleanup code frees the stream with delete_mark5_stream(ms) and then loops `for(i = 0; i < ms->nchan; ++i) free(data[i])`. This reads freed memory, so the loop count can be garbage, which gives double frees or skipped frees. The same function also adds data[i][j] into bins[i] for i < nFreq (line 403), but data has only ms->nchan rows, so it reads out of bounds when more tone offsets than baseband channels are given.

**When it goes wrong:** Any normal run of m5pcal reaches the cleanup. Passing more frequency arguments than the format has channels triggers the out-of-bounds read at line 403.

**Suggested fix:** Free data[i] before delete_mark5_stream(ms), or save nchan in a local first. Reject nFreq > ms->nchan after opening the stream.

**Same pattern at:** [`libraries/mark5access/examples/m5pcal.c:403`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5pcal.c#L403)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-25: m5fb builds padded ifid/polid strings without a NUL terminator
<!-- review:issue MARK5ACCESS-25 key=d2e253c75a37 unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark5access/examples/m5fb.c:745`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5fb.c#L739-L761) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	if(npol != nif)
	{
		printf("These don't match assuming missing are same as last");
		if(npol < nif)
		{
			tmp=strdup(polid);
			polid=malloc(nif*sizeof(char));strcpy(polid,tmp);
			for(retval=npol; retval < nif; retval++)
			{
				polid[retval]=polid[npol-1];
			}
		}
		if(npol > nif)
		{
			tmp=strdup(ifid);
			ifid=malloc(npol*sizeof(char));
			strcpy(ifid,tmp);
			for(retval=nif; retval < npol; retval++)
			{
				ifid[retval]=ifid[npol-1];
			}
		}
	}
```

When the IF and pol strings differ in length, the shorter one is replaced by malloc(nif) or malloc(npol) bytes. The extended characters fill exactly that length and nothing writes a terminating NUL. The later strlen(ifid) / strncpy(..., polid, nif) and the %s printing of hi.polid then read past the heap block, so the IF count and the header are wrong or the read overruns. The strdup'd copies in 'tmp' are also never freed.

**When it goes wrong:** Run m5fb with -p and -i strings of different lengths, e.g. -i UL -p LLLL. The default ifid and polid are both 16 characters, so the default case is safe.

**Suggested fix:** Allocate nif+1 / npol+1 bytes and set the terminator, e.g. polid[nif]=0 and ifid[npol]=0.

**Same pattern at:** [`libraries/mark5access/examples/m5fb.c:754`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5fb.c#L754)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-26: m5fb leaks uplow every integration and indexes it past strlen(ifid) when the stream has more channels
<!-- review:issue MARK5ACCESS-26 key=56b744bdef5b unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** resource
- **Where:** [`libraries/mark5access/examples/m5fb.c:473`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5fb.c#L472-L520) in `spec` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		float *uplow;
		uplow=(float *) malloc(sizeof(float)*strlen(ifid));
		for(i=0; i < strlen(ifid); i++)
		{
			uplow[i] = (ifid[i]=='U')? 1 : -1;
		}

		int nif=ms->nchan; // nif is introduced so that we can have blank IFs or short reads
		if(strlen(ifid) < nif)
		{
			nif = strlen(ifid);
			if(first) { printf("Shortening IFs to %d\n",nif); }
		}
		//char *tmp;tmp=calloc(nchan*4,sizeof(char));

		if(!output_bin || first)
		{ // normalize across all ifs/channels
			max = sum = 0.0;
			min = 1e32;
			for(c = 0; c < nchan; ++c)
			{
				for(i = 0; i < ms->nchan; ++i)
				{
					sum += spec[i][c];
					if (spec[i][c]>max) max=spec[i][c];
					if (spec[i][c]<min) min=spec[i][c];
				}
			}
			f = ms->nchan*nchan/sum;
			// Add 10% to max and min
```

A new float array uplow of strlen(ifid) entries is malloc'd on every pass of the while loop and never freed, so a long file leaks memory with each integration. In the binary-output case it then reads uplow[ms->nchan-1] (line 518), which is out of bounds if the IF string is shorter than the number of baseband channels. The code does shorten nif for that case (lines 479-483), but it ignores the shortening when it picks the header frequency.

**When it goes wrong:** Run m5fb on a long file to see the leak grow. Run it on a stream with ms->nchan > strlen(ifid), e.g. -i UL on an 8-channel format, to hit the out-of-bounds read.

**Suggested fix:** Allocate uplow once before the loop and free it at the end. Use uplow[nif-1] for the header frequency.

**Same pattern at:** [`libraries/mark5access/examples/m5fb.c:518`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5fb.c#L518)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-27: m5subband vdifencap_close corrupts the output file when it ends exactly on a frame boundary
<!-- review:issue MARK5ACCESS-27 key=6438f8a58eda unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark5access/examples/m5subband.c:847`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5subband.c#L842-L860) in `vdifencap_close` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
int vdifencap_close(VDIFEncapsulator_t* t, int discard_partial)
{
	if (t->writepos < t->payloadbytes)
	{
		off_t sz;
		sz = lseek(t->fd, -(t->writepos + sizeof(t->hdr)), SEEK_CUR);
		if (sz > 0)
		{
			if (discard_partial == 1)
			{
				ftruncate(t->fd, sz);
			}
			else
			{
				ftruncate(t->fd, sz + t->payloadbytes + sizeof(t->hdr));
			}
		}
	}
	close(t->fd);
```

writepos is 0 after a frame has been completed, and the next header is only written on the next write. In that state the condition `writepos < payloadbytes` is still true, so the code seeks back writepos+32 = 32 bytes and treats the end of a complete frame as an incomplete one. With --trunc the final 32 bytes of a good frame are cut off. In the default zero-pad mode ftruncate extends the file by a whole payload with no header. Either way the VDIF file is no longer a whole number of frames.

**When it goes wrong:** Finish processing with the number of bytes written being an exact multiple of the frame size. The result is a truncated last frame (--trunc) or a headerless extra frame (default).

**Suggested fix:** Only adjust the file when t->writepos > 0, e.g. `if (t->writepos > 0 && t->writepos < t->payloadbytes)`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-28: m5d decode_short unpacks more samples than the single raw buffer it read
<!-- review:issue MARK5ACCESS-28 key=b545ca3119ce unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/mark5access/examples/m5d.c:169`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5d.c#L169-L203) in `decode_short` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	rawsize = ms->nchan*ms->nbit*ms->framebytes/(8LL*ms->databytes) + 2*ms->framebytes;
	raw = (unsigned char *)malloc(rawsize);
	invalid = (int *)calloc(ms->nchan, sizeof(int));
	validsum = (int *)calloc(ms->nchan, sizeof(int));

	r = fread(raw, 1, rawsize, in);
	if(r == 0)
	{
		fprintf(stderr, "Error: cannot read %d bytes for initialization.\n", rawsize);
		fclose(in);

		return EXIT_FAILURE;
	}
	if(strcmp(filename, "-") != 0)
	{
		fclose(in);
	}

	mark5_stream_print(ms);

	if(n % (long long)(ms->samplegranularity) > 0LL)
	{
		fprintf(stderr, "EOF reached; reducing read size from %d", n);
		n -= (n % (long long)(ms->samplegranularity));
		fprintf(stderr, " to %d\n", n);
	}

	start = bytes2samples(ms, offset);
	for(; n > 0; n -= chunk)
	{
```

raw is sized for about two frames (rawsize is approximately 2*framebytes) and read once with fread. The 'short' path is used for any n < 100000 and passes n samples (start + chunk, chunk up to 20000) to mark5_unpack_with_offset. That can need more bytes than rawsize, and the code never checks start+n against the buffer. The unpacker then reads past the end of the malloc'd buffer, which is a heap over-read, and the output contains garbage. The fread result r is also only checked for 0, so a short read leaves the rest of raw uninitialised. The early error return on r==0 leaks data, raw, invalid and validsum.

**When it goes wrong:** A small-frame format, e.g. VDIF_1000-64-1-2, with n of 20000 to 99999 samples (2 frames hold only 8000 samples). Also a file shorter than two frames.

**Suggested fix:** Compute rawsize from n, or use the streaming decode() path whenever offset samples + n exceed two frames. Check r against rawsize.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-29: m5findformats never deletes the streams it opens (leak and descriptor exhaustion)
<!-- review:issue MARK5ACCESS-29 key=698fd72993cd unit=mark5access-examples -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** resource
- **Where:** [`libraries/mark5access/examples/m5findformats.c:86`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5findformats.c#L85-L103) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
                         ++combinations_tested;
                         ms = new_mark5_stream(
                            new_mark5_stream_file(filename, 0),
                            new_mark5_format_generic_from_string(formatstring)
                         );
                         if (ms) {
                             decode_rc = mark5_stream_decode(ms, 1024LL, unpacked);
                         }
	                 if (ms && (decode_rc >= 0)) {
                             if (format == 3) {
                                 snprintf(formatstring, 256, "VDIF_%d-%.0f-%d-%d", ms->databytes, ms->Mbps, ms->nchan, ms->nbit);
                             }
                             fprintf(stdout, "OK: fmt = %s , decoded = %d/1024\n", formatstring, decode_rc);
                             longlist = strcat(longlist, formatstring);
                             longlist = strcat(longlist, "  ");
                             //mark5_stream_print(ms);
                         } else {
                             //fprintf(stdout, "FAIL: fmt = %s , rc = %d\n", formatstring, decode_rc);
                         }
```

Each of the roughly 2700 format combinations tried opens a stream with new_mark5_stream_file, and delete_mark5_stream(ms) is never called, on success or failure of the decode. Every successfully opened stream leaks its buffers and file handle. Once the process hits the open-file limit (commonly 1024), later combinations fail to open and are silently reported as non-matching, so the tool can miss the correct format.

**When it goes wrong:** Run m5findformats on a file where many guessed formats construct successfully.

**Suggested fix:** Call delete_mark5_stream(ms) at the end of each inner iteration when ms is non-NULL.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-30: zerocorr: NULL FILE* dereference on missing config, bad error-path cleanup, unchecked sub-band index
<!-- review:issue MARK5ACCESS-30 key=d4a3afa19ec1 unit=mark5access-examples -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/mark5access/examples/zerocorr.c:339`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/zerocorr.c#L339-L348) in `newBaseline` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	in = fopen(confFile, "r");
	if(!in)
	{
		fprintf(stderr, "Cannot open configuration file %s\n", confFile);
	}

	B = (Baseline *)calloc(1, sizeof(Baseline));
	B->confFile = strdup(confFile);
	B->ds1 = newDataStream(in);
	B->ds2 = newDataStream(in);
```

If fopen of the config file fails, the code prints a message but carries on and calls fgets(..., in) with in==NULL in newDataStream, which crashes. In deleteDataStream the cdata branch frees and clears ds->data[i] (NULL for complex streams) instead of ds->cdata[i], so it dereferences NULL, and it never frees cdata. The same function sets inputFile=0 in the dataFormat branch (line 260), which leaks dataFormat. newDataStream also never checks subBand against ms->nchan before using ds->data[subBand] / ds->cdata[subBand] for the FFT plan, which is an out-of-bounds read for a bad config line.

**When it goes wrong:** A wrong configuration file path, or a sub-band number >= nchan in the config.

**Suggested fix:** Return 0 after the fopen failure. In deleteDataStream use ds->cdata[i] = 0 and free(ds->cdata). Validate 0 <= subBand < ms->nchan.

**Same pattern at:** [`libraries/mark5access/examples/zerocorr.c:226`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/zerocorr.c#L226), [`libraries/mark5access/examples/zerocorr.c:260`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/zerocorr.c#L260), [`libraries/mark5access/examples/zerocorr.c:188`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/zerocorr.c#L188)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-31: m5pcal calcDelay reads tone entries beyond nTone when nTone == 2
<!-- review:issue MARK5ACCESS-31 key=9ca2520dda89 unit=mark5access-examples -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark5access/examples/m5pcal.c:116`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5pcal.c#L111-L148) in `calcDelay` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	if(nTone < 2)
	{
		return 0.0;
	}

	ref = tonePhase[nTone/2+1] - tonePhase[nTone/2];

	for(i = 1; i < nTone; ++i)
	{
		double f0 = toneFreq_MHz[i-1];
		double f1 = toneFreq_MHz[i];

		if( fabs(f0 - bandCenter) > bandValid ||
		    fabs(f1 - bandCenter) > bandValid )
		{
			continue;
		}

		d = tonePhase[i] - tonePhase[i-1];
		if(d - ref > M_PI)
		{
			d -= 2.0*M_PI;
		}
		if(ref - d > M_PI)
		{
			d += 2.0*M_PI;
		}
		sum += d/(f1 - f0);
		n++;
	}
```

The reference phase step uses tonePhase[nTone/2+1] and tonePhase[nTone/2], and the window uses toneFreq[nTone/2+1]. For nTone==2 the index nTone/2+1 is 2, which is one past the last valid tone. The value comes from stale data left over from a previous band, or is uninitialised on the first band. The phase-unwrapping reference and the delay ambiguity window are then wrong, and a zero frequency difference makes the window infinite.

**When it goes wrong:** A band that contains exactly two tones, for example a 2 MHz-wide band with a 1 MHz tone spacing.

**Suggested fix:** Use indices (nTone-1)/2 and (nTone-1)/2+1, or index 1 and 0 when nTone==2.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK5ACCESS-32: phxsel tests open() result with !out, so a failed output open is not detected
<!-- review:issue MARK5ACCESS-32 key=5b4e803e929b unit=mark5access-examples -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/mark5access/examples/phxsel.c:62`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/phxsel.c#L55-L67) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	in = open64(argv[2], O_RDONLY | O_LARGEFILE);
	if(in <= 0)
	{
		printf("Cannot open %s for read\n", argv[2]);
		return 0;
	}
	out = open64(argv[3], O_WRONLY | O_CREAT | O_LARGEFILE, S_IRUSR | S_IWUSR);
	if(!out)
	{
		close(in);
		printf("Cannot open %s for write\n", argv[3]);
		return 0;
	}
```

open64 returns -1 on failure, which is truthy, so `if(!out)` never fires, and the program then runs through the whole file with write() failing silently. The input check `in <= 0` is also wrong for a descriptor of 0. The output is opened without O_TRUNC, so an existing longer file keeps its stale tail. In select mode with an odd byte count, inbuf[i+1] is read past n, which uses stale data. The same kind of unchecked argument access appears in m5bsum (`-r` as the last argument reads argv[a+1]==NULL and atoi(NULL) crashes).

**When it goes wrong:** An unwritable output path or an existing longer output file. For m5bsum, run `m5bsum -r`.

**Suggested fix:** Use `if (out < 0)` and `in < 0`, add O_TRUNC, and check a+1 < argc in m5bsum.

**Same pattern at:** [`libraries/mark5access/examples/m5bsum.c:76`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark5access/examples/m5bsum.c#L76)

**Notes:** _(anyone: add what you find, with your name)_

---
