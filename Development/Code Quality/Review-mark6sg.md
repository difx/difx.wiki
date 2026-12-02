<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: mark6sg

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| mark6sg | 18 | 6,585 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-12 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**mark6sg**: libmark6sg and its tools read, gather and write Mark6 scatter-gather recordings: block-list building, an mmap-based virtual file layer, the older mark6gather reader, a FUSE front end, and small utilities. The library core is reasonably careful, but I found several certain defects. These are an unbounded loop in the DBBC3 FUSE example, an uninitialised `recvmmsg` array, a version-1 reader that always marks blocks corrupt, a wrong file index when adding files, a `group` metadata read that cannot succeed, and unchecked NULL results and untrusted sizes in the tools. Risk concentrates in `mark6_sg_vfs.c` (write path, concurrency), `mark6_sg_utils.c` (cache and JSON metadata) and the example tools. All 18 files were read; the `mark6_sg_vfs.c` write path was checked only by inspection, with nothing built or run.

Not reviewed: mark6sg.h and the remaining lines of mark6_sg_vfs.c after the writer thread (file ends at line 1271) were only skimmed; mark6Seeker block-position search heuristics in mark6gather.c were checked only for obvious errors, not proven correct; Nothing was compiled or run; every finding is from reading the code

Files: `libraries/mark6sg/extra/fuseDBBC3.c`, `libraries/mark6sg/extra/fuseMk6.c`, `libraries/mark6sg/extra/m6sg_blocknrs.c`, `libraries/mark6sg/extra/m6sg_gather.c`, `libraries/mark6sg/extra/mk6copy.c`, `libraries/mark6sg/mark6gather/mark6gather.c`, `libraries/mark6sg/mark6gather/mark6gather.h`, `libraries/mark6sg/mark6gather/mk6gather.c`, `libraries/mark6sg/mark6gather/mk6ls.c`, `libraries/mark6sg/mark6gather/mk6summary.c`, `libraries/mark6sg/mark6sg.h`, `libraries/mark6sg/mark6sg/mark6_sg_defines.h`, `libraries/mark6sg/mark6sg/mark6_sg_format.h`, `libraries/mark6sg/mark6sg/mark6_sg_utils.c`, `libraries/mark6sg/mark6sg/mark6_sg_utils.h`, `libraries/mark6sg/mark6sg/mark6_sg_vfs.c`, `libraries/mark6sg/mark6sg/mark6_sg_vfs.h`, `libraries/mark6sg/mark6sg/mark6_sg_vfs_impl.h`

</details>
<!-- review:units:end -->

## Issues

### MARK6SG-1: fusem6_get_scanindex loop has no bound; any unknown path runs off the end of scannames[]
<!-- review:issue MARK6SG-1 key=2a540f04f5ab unit=mark6sg -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark6sg/extra/fuseDBBC3.c:350`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/extra/fuseDBBC3.c#L350-L354) in `fusem6_get_scanindex` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
	for (scan = 0; module->nscans; scan++) {
		if (strcmp(scanname, module->scannames[scan]) == 0) {
			return scan;
		}
	}
```

The loop condition is `module->nscans` (a constant non-zero count) instead of `scan < module->nscans`. When the name is not found, `scan` keeps incrementing and `module->scannames[scan]` is read far past the array, so the program crashes. `myfs_getattr` calls this for every looked-up path, so a lookup of a non-existent name crashes the daemon instead of returning ENOENT.

**When it goes wrong:** Any `stat`/`ls`/`open` on a name in the mount point that is not a scan present on module 0..3, e.g. a typo, `.Trash`, or a scan missing on one module.

**Suggested fix:** for (scan = 0; scan < module->nscans; scan++)

**Notes:** confirmed (JanW), fix in branch hotfix-mark6sg-claudeIssues

---

### MARK6SG-2: mark6_sg_recvfile only zeroes 8 bytes of the mmsghdr array before recvmmsg
<!-- review:issue MARK6SG-2 key=87a03a7aa4e8 unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark6sg/mark6sg/mark6_sg_vfs.c:806`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6sg/mark6_sg_vfs.c#L804-L806) in `mark6_sg_recvfile` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    msgs = (struct mmsghdr*)malloc(nitems * sizeof(struct mmsghdr));
    iovecs = (struct iovec*)malloc(nitems * sizeof(struct iovec));
    memset(msgs, 0, sizeof(nitems * sizeof(struct mmsghdr)));
```

`memset(msgs, 0, sizeof(nitems * sizeof(struct mmsghdr)))` takes sizeof of the expression, which is 8 bytes, so almost all of `msgs` is uninitialised malloc memory. Only msg_iov and msg_iovlen are set later. recvmmsg then sees garbage msg_name, msg_namelen, msg_control and msg_controllen and may write through wild pointers or fail with EFAULT. The malloc results are also unchecked.

**When it goes wrong:** Any call to mark6_sg_recvfile (HAVE_MMSG build on Linux) with nitems>0.

**Suggested fix:** memset(msgs, 0, nitems * sizeof(struct mmsghdr)); and check msgs/iovecs for NULL

**Notes:** confirmed (JanW), fix in branch hotfix-mark6sg-claudeIssues

---

### MARK6SG-3: openMark6File sets readHeader.wb_size before maxBlockSize is known, so version-1 files are always treated as corrupt
<!-- review:issue MARK6SG-3 key=539aee5acd6f unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark6sg/mark6gather/mark6gather.c:498`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6gather/mark6gather.c#L490-L502) in `openMark6File` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
	m6f->version = header.version;
	m6f->blockHeaderSize = mark6BlockHeaderSize(header.version);
	if(m6f->blockHeaderSize <= 0)
	{
		deallocateMark6File(m6f);

		return -2;
	}
	m6f->readHeader.wb_size = m6f->maxBlockSize;
	m6f->maxBlockSize = header.block_size;
	m6f->packetSize = header.packet_size;
	m6f->packetFormat = header.packet_format;
	m6f->readBuffer = (char *)malloc(m6f->maxBlockSize-m6f->blockHeaderSize);
```

`m6f->readHeader.wb_size = m6f->maxBlockSize;` runs on line 498 before `m6f->maxBlockSize = header.block_size;` on line 499, so it stores 0 (the struct is memset). A version-1 block header is only 4 bytes, so mark6Reader (line 233) never fills wb_size. It then computes nrd = 0 - 4 <= 0 and flags every block as 'corrupt scatter-gather file', filling the buffer with 0xFF and returning no data. The readBuffer malloc on line 502 also happens before the `maxBlockSize <= 16` sanity check on line 510.

**When it goes wrong:** Gathering any Mark6 file whose file header has version == 1.

**Suggested fix:** Swap lines 498 and 499 so wb_size = maxBlockSize is assigned after maxBlockSize is set; move the packetSize/maxBlockSize validation before the malloc.

**Notes:** confirmed (JanW), fix in branch hotfix-mark6sg-claudeIssues

---

### MARK6SG-4: addMark6GathererFiles primes the wrong file's slots when files are added to an existing gatherer
<!-- review:issue MARK6SG-4 key=30b8cb67b8d0 unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark6sg/mark6gather/mark6gather.c:790`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6gather/mark6gather.c#L778-L791) in `addMark6GathererFiles` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
		v = openMark6File(m6g->mk6Files + startFile + i, fileList[i]);

		if(v < 0)
		{
			fprintf(stderr, "Mark6 file %s cannot be opened.  Error code = %d\n", fileList[i], v);
			++nBad;
		}
		else
		{
			int s;
			for(s = 0; s < MARK6_BUFFER_SLOTS; ++s)
			{
				Mark6FileReadBlock(m6g->mk6Files + i, s);
			}
```

The newly opened file is `m6g->mk6Files + startFile + i`, but the initial block load uses `m6g->mk6Files + i`. When startFile > 0 (a second call, or the template path), the already-open file i is read again, which consumes its blocks and corrupts the stream. The new file's slots are never filled, so its payloadBytes stay 0 and its data is silently dropped from mark6Gather output. It is also called on failed opens' neighbours with the wrong index in the error loop.

**When it goes wrong:** addMark6GathererFiles called on a gatherer that already has nFile > 0.

**Suggested fix:** Mark6FileReadBlock(m6g->mk6Files + startFile + i, s);

**Notes:** confirmed (JanW), fix in branch hotfix-mark6sg-claudeIssues

---

### MARK6SG-5: mark6_sg_collect_metadata: 'group' file is read with fread(size=511, count=1), so it never succeeds on a normal short file
<!-- review:issue MARK6SG-5 key=abebacf964b0 unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark6sg/mark6sg/mark6_sg_utils.c:793`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6sg/mark6_sg_utils.c#L787-L799) in `mark6_sg_collect_metadata` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
        memset(group_meta_str, 0, sizeof(group_meta_str));
        memset(tmppath, 0, sizeof(tmppath));
        sprintf(tmppath, "%s/%d/%d/group", mark6_sg_get_metapath(), group, gdisk);
        f = fopen(tmppath, "r");
        if (f != NULL)
        {
            nrd = fread(group_meta_str, sizeof(group_meta_str)-1, 1, f);
            if (nrd != 1)
            {
                if (m_m6sg_dbglevel > 0) { printf("mark6_sg_collect_metadata: %s read failed\n", tmppath); }
                memset(group_meta_str, 0, sizeof(group_meta_str));
            }
            fclose(f);
```

The code reads the group file with `fread(buf, sizeof(buf)-1, 1, f)` and treats a return other than 1 as failure. The file is a single short line (the comment says like `2:KVN00500/32000/4/8:...`), so fread returns 0 and the buffer is cleared. Every entry's `group` is therefore an empty string. Further down, `slistentry.scanname` can be NULL when the JSON has no 'sn', and the duplicate check on line 936 then calls `strcmp(NULL, ...)`. `json` and `tok` are leaked on every continue/break path, and `json` is not checked for NULL after malloc. The key comparisons use `strncmp(key, "sn", key_strlen)`, which matches any key that is a prefix of 'sn'/'size'/'start_tm' (for example 's').

**When it goes wrong:** Any real Mark6 metadata directory (group text shorter than 511 bytes); malformed slist JSON for the NULL deref.

**Suggested fix:** nrd = fread(group_meta_str, 1, sizeof(group_meta_str)-1, f); if (nrd == 0) clear it; guard scanname != NULL; free(json)/free(tok) on all paths.

**Same pattern at:** [`libraries/mark6sg/mark6sg/mark6_sg_utils.c:936`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6sg/mark6_sg_utils.c#L936), [`libraries/mark6sg/extra/fuseMk6.c:351`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/extra/fuseMk6.c#L351)

**Notes:** confirmed (JanW), fix in branch hotfix-mark6sg-claudeIssues

---

### MARK6SG-6: mk6summary trusts wb_size/packet_size from the file: heap overflow and divide by zero
<!-- review:issue MARK6SG-6 key=5a7d2847893f unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark6sg/mark6gather/mk6summary.c:116`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6gather/mk6summary.c#L96-L120) in `summarize` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
	s = sizeof(Mark6BlockHeader_ver2);
	buffer = (char *)malloc(H.block_size);
	h = (Mark6BlockHeader_ver2 *)buffer;
	data = buffer + s;

	// VDIF first packet
	v1 = (vdif_header *)data;

	for(i = 0; ; ++i)
	{
		int j, n;
		int nSize;

		nSize = 0;
		v = fread(buffer, s, 1, in); // read mark6 block header
		if(v < 1)
		{
			break;
		}
		n = (h->wb_size-s)/H.packet_size;
		v = fread(buffer+s, 1, h->wb_size-s, in); // read block
		if(v < s)
		{
			printf("Early EOF: only %lu bytes read.  %d bytes expected.\n", v, h->wb_size-s);
		}
```

The buffer is malloc(H.block_size) but each block reads `h->wb_size - s` bytes into it. wb_size comes from the block header and is never checked against block_size or for being less than s, so a block larger than the file header's block_size (or a negative size cast to size_t) overflows the heap. `n = (wb_size-s)/H.packet_size` divides by zero when packet_size is 0 (the source comments in mark6gather.c say such files exist). The early-EOF test `v < s` compares the byte count with the header size (8) instead of the expected payload size, and v is printed with %lu.

**When it goes wrong:** A truncated or corrupt scatter-gather file, or one with packet_size=0 or a block whose wb_size exceeds block_size.

**Suggested fix:** Reject H.packet_size<=0 and H.block_size<=s; skip/abort when h->wb_size < s or > H.block_size; compare v with wb_size-s.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6SG-7: mk6gather dereferences a NULL gatherer when no files match or a file is invalid
<!-- review:issue MARK6SG-7 key=dc698b69b875 unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/mark6sg/mark6gather/mk6gather.c:171`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6gather/mk6gather.c#L171-L176) in `main` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
	G = openMark6GathererFromTemplate(fileset);

	if(verbose > 0)
	{
		fprintf(stderr, "Gathered file size %Ld\n", (long long int)(getMark6GathererFileSize(G)));
	}
```

openMark6GathererFromTemplate returns NULL when the glob matches nothing or any file cannot be opened. `G` is then passed unchecked to getMark6GathererFileSize (verbose), to `G->mk6Files` (append) and to seekMark6Gather/mark6Gather. In the common mistake case (wrong scan name) the program segfaults instead of printing an error.

**When it goes wrong:** mk6gather with a scan name that matches no files, or that has a corrupt file header.

**Suggested fix:** if(!G) { fprintf(stderr, "Error: cannot open %s\n", fileset); exit(EXIT_FAILURE); }

**Notes:** confirmed (JanW), fix in branch hotfix-mark6sg-claudeIssues

---

### MARK6SG-8: Block list cache in /tmp is keyed only by file names and never validated against the files
<!-- review:issue MARK6SG-8 key=a1490c4bd49b unit=mark6sg -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark6sg/mark6sg/mark6_sg_utils.c:547`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6sg/mark6_sg_utils.c#L541-L573) in `mark6_sg_blocklist_load` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    // Check existence of per-scan cache file
    cachefilename = sg_blocklist_cachefilename(nfiles, filenamelist);
    if (!cachefilename)
    {
        return 0;
    }
    cf = fopen(cachefilename, "rb");
    if (cf == NULL)
    {
        free(cachefilename);
        return 0;
    }

    // Check nr of blocks in cache
    nrd = fread(&nblks, sizeof(nblks), 1, cf);
    if ((nrd < 1) || (nblks < 1))
    {
        fclose(cf);
        free(cachefilename);
        return 0;
    }

    // Read the cache
    *blocklist = malloc(nblks*sizeof(m6sg_blockmeta_t));
    memset(*blocklist, 0x00, nblks*sizeof(m6sg_blockmeta_t));
    nrd = fread(*blocklist, sizeof(m6sg_blockmeta_t), nblks, cf);
    if (nrd < nblks)
    {
        free(*blocklist);
	fclose(cf);
```

The cache name is a djb2-style hash of the path list, and mark6_sg_blocklist_load trusts its contents without checking file sizes, mtimes or the number of files. If a scan with the same name and paths is re-recorded, was still being written when first opened, or a module is swapped, the stale blocklist (offsets, datalen, file_id) is used. mark6_sg_pread then returns data from wrong or out-of-range mmap offsets, which gives silently wrong data or a SIGBUS. The cache also lives in world-writable /tmp with a predictable name. `nblks` read from the file is used unchecked in `malloc(nblks*sizeof(...))`, and the malloc result is not checked.

**When it goes wrong:** Re-recording over an existing scan name, or opening a scan while it is being recorded and again later.

**Suggested fix:** Store per-file size+mtime in the cache and fall back to rebuild on mismatch; sanity-check nblks against the cache file size; check malloc.

**Same pattern at:** [`libraries/mark6sg/mark6sg/mark6_sg_utils.c:648`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6sg/mark6_sg_utils.c#L648)

**Notes:** confirmed and known (JanW), might fix, postponed...

---

### MARK6SG-9: Writer thread rewrites other files' headers through shared fds while their writer threads run
<!-- review:issue MARK6SG-9 key=9afbea3b438e unit=mark6sg -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** concurrency
- **Where:** [`libraries/mark6sg/mark6sg/mark6_sg_vfs.c:1236`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/mark6sg/mark6_sg_vfs.c#L1217-L1250) in `writer_thread` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
        if (m6blk.blocknum == 0)
        {
            struct file_header_tag m6hdr;
            size_t vdifsize;

            // Get size from (presumed) VDIF header
            vdifsize = ((size_t)area[8]) + (((size_t)area[9])<<8) + (((size_t)area[10])<<16); // VDIF spec: "in units of 8 bytes"
            vdifsize = 8 * vdifsize;
            assert(vdifsize <= vfd->framesize); // because buffer allocations are upto N*default_framesize only...

            // Remember it
            pthread_mutex_lock(&vfd->lock);
            vfd->framesize = vdifsize;
            pthread_mutex_unlock(&vfd->lock);

            // Update metadata in scatter-gather files
            for (n = 0; n < vfd->nfiles; n++)
            {
                // maybe not the tidiest method... alternative is delayed creat() to launch threads etc only after the first write
                lseek(vfd->fds[n], 0, SEEK_SET);
                read(vfd->fds[n], &m6hdr, sizeof(m6hdr));
                m6hdr.packet_size = vfd->framesize;
                m6hdr.block_size  = m6blk.wb_size;
                lseek(vfd->fds[n], 0, SEEK_SET);
                write(vfd->fds[n], &m6hdr, sizeof(m6hdr));
            }
            if (m_m6sg_dbglevel>2) { printf("io %d with block#%zu found VDIF frame size %zu, and blocken %zd\n", id, (size_t)m6blk.blocknum, (size_t)m6hdr.packet_size, (size_t)m6blk.wb_size); }
        }

        // Write block header
```

The thread that gets blocknum 0 does lseek(0)/read/lseek(0)/write on every other file's fd, without any lock. Another writer thread that has already been handed block 1 can concurrently write its own block header and data on the same fd. The two interleave on the shared file offset, so block data can overwrite the file header or land at wrong offsets. The return values of all these read/write/lseek calls are ignored, so disk-full or I/O errors silently produce truncated recordings.

**When it goes wrong:** Recording via fuseMk6/mark6_sg_creat with several files when a second area is flushed before thread 0 finishes patching headers.

**Suggested fix:** Use pwrite()/pread() at offset 0 for header patching and for block writes, or defer other threads' writes until the header is patched; check return values.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6SG-10: fusem6_make_scanlist leaks its lists on each inotify refresh and re-reads uninitialised data on NULL names
<!-- review:issue MARK6SG-10 key=6a9224712a47 unit=mark6sg -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** resource
- **Where:** [`libraries/mark6sg/extra/fuseMk6.c:315`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6sg/extra/fuseMk6.c#L312-L352) in `fusem6_make_scanlist` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
	pthread_mutex_lock(&dirlock);

	/* Get scan list from Mark6sg library */
	m_nscans = mark6_sg_list_all_scans(&m_scannamelist);

	/* Prepare entries to be shown in the FUSE root directory */
	m_scanstatlist = malloc(m_nscans*sizeof(struct stat));
	memset(m_scanstatlist, 0, m_nscans*sizeof(struct stat));
	for (i=0; i<m_nscans; i++)
	{
		// NOTE 1: file time stamps are not easily known without
		// inspecting the JSON metadata files (those contain some kind of timestamp)
		// NOTE 2: file size is not well known until opening all the files associated
		// with the SG recording, although the JSON metadata has an estimate in GByte of
		// the total file size (based on the assumption that no disks failed)
		// Due to the above reasons for now we use fake file size and time...
		time_t t0 = time(NULL);
		m_scanstatlist[i].st_nlink = 1;
		m_scanstatlist[i].st_uid   = m_uid;
		m_scanstatlist[i].st_gid   = m_gid;
		m_scanstatlist[i].st_atime = t0;
		m_scanstatlist[i].st_mtime = t0;
		m_scanstatlist[i].st_ctime = t0;
		m_scanstatlist[i].st_mode  = 0444 | S_IFREG;
		m_scanstatlist[i].st_size  = 0;
	}

	/* Augment the scan information using the Mark6 JSON metadata files */
#if (USE_JSON_INFOS)
	rc = mark6_sg_collect_metadata(&m_json_scanlist);
```

Each call overwrites m_scannamelist, m_scanstatlist and m_json_scanlist without freeing the previous ones (including each strdup'd name and each JSON entry's scanname/group strings). The directory watcher calls it on every file-change event, so a long-running mount leaks steadily. In the JSON matching loop `strncmp(s1, s2, strlen(s1))` crashes if an entry has no scanname.

**When it goes wrong:** A long-running fuseMk6 mount while recordings are created or deleted (each inotify event).

**Suggested fix:** Free the old arrays and JSON list before reassigning, and skip entries with NULL scanname.

**Notes:** confirmed (JanW), partial fix in branch hotfix-mark6sg-claudeIssues to handle the potential m_scanstatlist leak, but not m_scannamelist

---
