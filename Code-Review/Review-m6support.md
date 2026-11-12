<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: m6support

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

GBCrew takes ownership of these.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| m6support-vdifuse | 22 | 9,308 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-12 | claude-sonnet-5-5 | 10 |
| m6support-tools | 21 | 6,423 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-12 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**m6support-vdifuse**: vdifuse presents Mark6 scatter-gather and flat VDIF fragments as virtual files through FUSE. It scans directories into a cache, builds sequences, and serves reads from a time-ordered stripe of fragments. The riskiest parts are the in-memory vproc status directory (vdifprc.c), the trace and error helpers, the bus-error signal wrapper, and the fragment analysis in vdiftst.c. I found memory-safety bugs, NULL and uninitialised-pointer dereferences, and fd leaks there. I did not run anything; all findings come from reading the code.

Not reviewed: applications/m6support/vdif_epochs.h: only the table size was checked, not the 300 table values; applications/m6support/vdifsg2.h lines 1-60 (comments) and applications/m6support/vdifsig.h, applications/m6support/vdifthr.h: skimmed or not read, declarations only; sg_access.h / sg_access.c are outside the unit; assumed semantics of sg_access(), sg_pkt_by_blkall() and sg_close(); applications/m6support/vdifsg2.c stripe_* sorting and gap heuristics were read for crashes and memory safety, not for full algorithmic correctness

Files: `applications/m6support/vdif.h`, `applications/m6support/vdif_epochs.h`, `applications/m6support/vdiflat.c`, `applications/m6support/vdifopt.c`, `applications/m6support/vdiforr.c`, `applications/m6support/vdifpar.c`, `applications/m6support/vdifprc.c`, `applications/m6support/vdifprc.h`, `applications/m6support/vdifrex.c`, `applications/m6support/vdifseq.c`, `applications/m6support/vdifsg2.c`, `applications/m6support/vdifsg2.h`, `applications/m6support/vdifsig.c`, `applications/m6support/vdifsig.h`, `applications/m6support/vdifsp2.c`, `applications/m6support/vdifsup.c`, `applications/m6support/vdifthr.c`, `applications/m6support/vdifthr.h`, `applications/m6support/vdiftrc.c`, `applications/m6support/vdiftst.c`, `applications/m6support/vdifuse.c`, `applications/m6support/vdifuse.h`

**m6support-tools**: m6support is the Mark6 scatter-gather (sg v2) file access library and tools. It has the scan checker (per_file.c, sg_access.c, sc_stats.c), the extended-header GPS-PPS search (exthdr.c, almahdr.c, r2dbehdr.c), the file repair tool (fix_the_file.c), the read-ahead helpers, and a time-conversion utility. The code is mostly defensive but trusts on-disk header fields heavily. The riskiest parts are the read-ahead thread helper, which loops forever, the flat-file handling in the first/final time checks, the checker's per-file state when an open fails, and the pointer and unit handling in the packet-check loops.

Not reviewed: vdfxmsg.h and vdif_epochs.h (only the epoch-table size was checked); vdfxmsg.c was read in full; vdifuse.h and vdif.h, which are outside this unit; The extended-header search state machine (exthdr.c ehs_*) was read but not traced end to end against pkts_seqoffset

Files: `applications/m6support/almahdr.c`, `applications/m6support/exthdr.c`, `applications/m6support/exthdr.h`, `applications/m6support/fix_the_file.c`, `applications/m6support/fix_the_file.h`, `applications/m6support/m6scmodule.h`, `applications/m6support/per_file.c`, `applications/m6support/r2dbehdr.c`, `applications/m6support/sc_stats.c`, `applications/m6support/sc_stats.h`, `applications/m6support/scan_check.c`, `applications/m6support/scan_fixer.c`, `applications/m6support/sg_access.c`, `applications/m6support/sg_access.h`, `applications/m6support/sg_advice.c`, `applications/m6support/sg_spwrda.c`, `applications/m6support/vdfxmsg.c`, `applications/m6support/vdfxmsg.h`, `applications/m6support/vdif_time.c`, `applications/m6support/vdif_time_main.c`, `applications/m6support/vdif_time_util.h`

</details>
<!-- review:units:end -->

## Issues

### M6SUPPORT-1: extend_dir_falloc reallocs only the increment, then memsets past the buffer (heap overflow)
<!-- review:issue M6SUPPORT-1 key=abfe82e95115 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** memory
- **Where:** [`applications/m6support/vdifprc.c:99`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L90-L114) in `extend_dir_falloc` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    if (ve->fcount >= ve->falloc) {
        if (ve == vp_cache) increase *= VPROC_ROOTDIR_MULT;
        ve->falloc += increase;
        ptr_bytes = increase * sizeof(VPROCEntry *);
        /* note, realloc() aborts on real issues */
        vdiftrace(-1,VDT("Extend %s falloc %p for %d->%d\n"),
            ve->name, ve->content.files, ve->fcount, ve->falloc);
        VDFT;
        /* in which case the above helps for gdb */
        ve->content.files = (VPROCEntry**)realloc(
            ve->content.files, ptr_bytes);
        if (!ve->content.files) {
            /* well, this directory is now blown */
            ve->flast = ve->fcount = ve->falloc = 0;
            memset(&ve->vpsb, 0, sizeof(struct stat));
            vdiftrace(-1,VDT("%s falloc %d fail\n"),
                ve->name, ve->falloc);
            return(perror("realloc:epsb"),1);
        } else {
            /* we should be in good shape */
            vdiftrace(-1,VDT("Extend %s falloc %p %d->%d pass\n"),
                ve->name, ve->content.files, ve->fcount, ve->falloc);
            /* nuke the newly allocated file pointers */
            memset(ve->content.files + ve->fcount, 0, ptr_bytes);
        }
```

When a directory is full, falloc is increased by `increase`, but the realloc size is `ptr_bytes = increase*sizeof(ptr)`, not `falloc*sizeof(ptr)`. The block therefore does not grow; it is exactly as large as `increase` pointers. The following memset(files+fcount, 0, ptr_bytes) then writes `increase` pointers starting at index fcount (= old falloc), which is past the end of the allocation. The directory later also indexes up to the new falloc. The root dir is created with falloc 8 (see create_vproc_entry: pve_delta is nonzero for the NULL parent), so it overflows when the 8th file/dir is added, i.e. after about 4 sequence opens.

**When it goes wrong:** Open (and thereby create vproc status subdirs for) a handful of sgv2 sequences; the top-level vdifproc dir reaches fcount==falloc==8 and the memset corrupts the heap.

**Suggested fix:** ptr_bytes = ve->falloc * sizeof(VPROCEntry *) for the realloc; memset only the new tail: memset(ve->content.files + ve->fcount, 0, (ve->falloc - ve->fcount) * sizeof(VPROCEntry *)).

**Same pattern at:** [`applications/m6support/vdifprc.c:126`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L126), [`applications/m6support/vdifprc.c:136`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L136)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-2: vdiferror writes to a NULL trace FILE (and NULL buf) when tracing is off
<!-- review:issue M6SUPPORT-2 key=35b1085a868d unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** error-handling
- **Where:** [`applications/m6support/vdiftrc.c:223`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftrc.c#L215-L231) in `vdiferror` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
void vdiferror(const FFInfo *ffi, char *fmt, ...)
{
    va_list args;
    char *buf = calloc(4096, 1);
    if (buf) {
        va_start(args, fmt);
        vdifuse_trace_args(buf, 4090, fmt, args);
        va_end(args);
        fputs(buf, vdtracefp);
    } else {
        vdifuse_trace_args(  0,    0, fmt, args);
    }
    strcat(buf, "===\n");
    vproc_update_file(ffi, "errors", buf, VPROC_LENGTHEN);
    if (buf) free(buf);
    vdifuse_flush_bread("error");
}
```

vdifuse_trace_args() returns immediately when vdtracefp is NULL (no -t option), leaving buf empty. vdiferror() then calls fputs(buf, vdtracefp) with a NULL stream, which segfaults in glibc. update_sgv2_seq() calls vdiferror(ffi, "opened\n") on every successful sgv2 open, and error paths in read/release call it too, so opening a Mark6 sequence without -t crashes the FUSE daemon. If calloc fails, buf is NULL and strcat(buf, ...) crashes; vdifuse_trace_args is also given an uninitialised va_list in that branch.

**When it goes wrong:** Run vdifuse without -t and open any sgv2 sequence file (update_sgv2_seq -> vdiferror).

**Suggested fix:** Guard with `if (vdtracefp) fputs(buf, vdtracefp);`, format into buf independently of vdtracefp (vsnprintf directly), and `return` early if buf is NULL before the strcat.

**Same pattern at:** [`applications/m6support/vdifsg2.c:1734`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsg2.c#L1734)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-3: vdifuse_open passes an uninitialised FFInfo; vdsig_open_prep has an inverted test
<!-- review:issue M6SUPPORT-3 key=d537e0b3d2d8 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/m6support/vdifsig.c:161`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsig.c#L158-L180) in `vdsig_open_prep` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
void vdsig_open_prep(FFInfo *ffi)
{
    VDSigContext *cp = init_sig_context(ffi);
    if (!cp || cp->catchbuserrs) return;
    open_ffi = ffi;
    if (sigaction(SIGBUS, &cp->siga_open, (struct sigaction*)0))
        vdiftrace(-1, VDT("sigaction nonzero return (open set)\n"));
    vdsig_trap_rv = 0;
    cp->valid_open = !getcontext(&cp->open_context); 
}
void vdsig_open_done(FFInfo *ffi, int result)
{
    VDSigContext *cp = (VDSigContext *)ffi->cntxt;
    if (result < 0) vdiftrace(-1, VDT("open result %d\n"), result);
    if (!cp || !cp->catchbuserrs) return;
    vdiftrace(-1, VDT("open done with fh %d\n"), ffi->fh);
    if (vdsig_trap_rv) vdiftrace(-1, VDT("rv open %d on %d\n"),
        vdsig_trap_rv, open_ffi->fh);
    open_ffi = 0;
    /* disable the handler and restore the default */
    if (sigaction(SIGBUS, &cp->defl, (struct sigaction*)0))
        vdiftrace(-1, VDT("sigaction nonzero return (open clr)\n"));
}
```

vdsig_open_prep returns when `cp->catchbuserrs` is set, the opposite of read_prep/release_prep (`!cp->catchbuserrs`). Since init_sig_context() always sets catchbuserrs=1 on a created context, the open handler and getcontext are never armed, so SIGBUS during open is not trapped. Separately, vdifuse_open() (vdifuse.c:244-253) builds `FFInfo ffi` on the stack and sets only fh/flags. When catchbuserrs==0 (the default unless -xm6sg), init_sig_context returns 0 without setting ffi->cntxt. vdsig_open_done then dereferences the uninitialised `ffi->cntxt` (`cp->catchbuserrs`). When catching is enabled, an open that fails never frees the calloc'ed context (open_done does not free it).

**When it goes wrong:** Mount with the default options (no -xm6sg, so catchbuserrs=0) and open any file under /sequences; the stack garbage in ffi.cntxt is dereferenced.

**Suggested fix:** In vdifuse_open etc. `FFInfo ffi; memset(&ffi, 0, sizeof ffi);`. In vdsig_open_prep use `if (!cp || !cp->catchbuserrs) return;`. Free the context in open_done if the open failed.

**Same pattern at:** [`applications/m6support/vdifuse.c:244`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifuse.c#L244), [`applications/m6support/vdifsig.c:168`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsig.c#L168)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-4: create_a_dir dereferences NULL parent when creating the top-level vproc dir
<!-- review:issue M6SUPPORT-4 key=d4fea1a812f3 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/m6support/vdifprc.c:343`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L322-L346) in `create_a_dir` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
static VPROCEntry *create_a_dir(char *dirname, struct stat *sb, VPROCEntry *ve)
{
    VPROCEntry *dce;
    if (!dirname || !sb || strlen(dirname) > VPROC_MAX_PATH) return(NULL);
    dce = create_vproc_entry(VPROC_ENTRY_ISDIR, &ve);
    if (!dce || extend_dir_falloc(ve)) return(NULL);
    /* we now have the new dir and its parent has room */
    strncpy(dce->name, dirname, sizeof(dce->name)-1);
    dce->nlen = strlen(dce->name);
    dce->ctype = VPROC_ENTRY_ISDIR;
    dce->vpsb = *sb;
    dce->vpsb.st_mode = S_IFDIR | 0555;
    dce->vpsb.st_nlink = 3;
    if (ve) {
        vdiftrace(VPX,VDT("fcount %d/%d now %s in vp[%05d]\n"),
            ve->fcount, ve->vpsb.st_nlink, dce->name, ve - vp_cache);
        ve->vpsb.st_nlink ++;
        ve->content.files[ve->fcount++] = dce;
    }
    vp_mod_counter ++;
    vdiftrace(-1,
        VDT("Created adir %s(%d) in %s\n"), dce->name, dce->nlen, ve->name);
    VDFT;
    return(dce);
}
```

create_vproc_dir() calls create_a_dir(..., NULL) for the root. The code guards the parent with `if (ve)` earlier, but the final vdiftrace(-1, ...) evaluates `ve->name` unconditionally. With the default vdifuse_debug=0 the gate `(-1<VDIFTRACE_MAX && debug>-1)` is true, so the arguments are evaluated. The NULL parent is then dereferenced in create_vproc_cache() at mount time. Related: create_vproc_entry decides `pve_delta == 0` (root-sized allocation) from the PARENT pointer, so the root gets falloc 8 while every child directory gets 8192 pointers (64 KB each).

**When it goes wrong:** Starting vdifuse -u (fuse_main path), i.e. create_vproc_cache().

**Suggested fix:** Use `ve ? ve->name : "(top)"` in the trace; in create_vproc_entry use `vpe == vp_cache` (new entry is the first one) to choose the root allocation instead of the parent delta.

**Same pattern at:** [`applications/m6support/vdifprc.c:126`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L126), [`applications/m6support/vdifprc.c:136`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L136)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-5: Listing an empty /sequences (or /vthreads) dir indexes the cache with garbage
<!-- review:issue M6SUPPORT-5 key=5704701b29a7 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/m6support/vdifsup.c:725`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsup.c#L716-L746) in `get_vdifuse_seq_or_vthr` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
static int get_vdifuse_seq_or_vthr(
    int ii, char **name, struct stat **stbuf, int ee)
{
    VDIFUSEntry * vd_cache = current_cache_start();
    static uint32_t sndx, sdir;
    static VDIFUSEntry *vseq;
    VDIFUSEntry *vc;

    if (ii == 0) {                  /* first time through */
        vseq = &vd_cache[vd_cache[ee].cindex];
        sdir = vseq->u.vseqi[sndx = 0];
    } else {                        /* pick up where we left off */
        if (++sndx == VDIFUSE_MAX_SEQI) {
            if (vseq->cindex == 0) return(0);
            vseq = &vd_cache[vseq->cindex];
            sndx = 0;
        }
        sdir = vseq->u.vseqi[sndx];
    }

    if (sdir == 0) {
        ii = 0;                     /* no more entries */
    } else {
        vc = &vd_cache[sdir];
        *name = strrchr(vc->fuse, '/');
        if (!*name) *name = "/.damaged-sequence";
        (*name) ++;
        *stbuf = &vc->u.vfuse;
        ii = vseq - vd_cache;       /* index of current entry */
    }
```

On the first call, `vseq = &vd_cache[vd_cache[ee].cindex]` is used without checking cindex != 0 (get_vdifuse_subdir does check this). If no sequence was ever added, the top-level entry's cindex stays 0, so vseq points at vd_cache[0], the params entry. `vseqi[0]` then aliases the float vdifuse_vers bits, which is used as an index `vd_cache[sdir]` (~1e9). That reads far outside the cache, giving a SIGSEGV or garbage names. The static sndx/sdir/vseq state is also shared by concurrent readdir calls.

**When it goes wrong:** Cache built from a directory with no accepted fragments (or all rejected), then `ls mnt/sequences`.

**Suggested fix:** `if (vd_cache[ee].cindex == 0) return 0;` before computing vseq; keep iteration state per call (e.g. in fuse_file_info) instead of statics.

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-6: get_vprocdir_subdir_item takes the stat of the wrong entry
<!-- review:issue M6SUPPORT-6 key=97fc81786d2e unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/m6support/vdifprc.c:311`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifprc.c#L304-L313) in `get_vprocdir_subdir_item` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
int get_vprocdir_subdir_item(int nn, int nx, char **name, struct stat **stbuf)
{
    VPROCEntry *vpe = vp_cache+nn, *vfe;
    if (nn == 0) return(0);     /* not top-level */
    if (!vpe || nx >= vpe->fcount) return(0);
    vfe = vpe->content.files[nx];
    assign_basename(*name,vfe->name,".damaged-item");
    *stbuf = &((vfe[nx++]).vpsb);
    return(nx);     /* yes, a file in this directory for filler() */
}
```

`vfe = vpe->content.files[nx]` already points at the nx-th file entry, but the stat pointer is computed as `&((vfe[nx++]).vpsb)`. That indexes nx elements past vfe in the vp_cache array. For nx>0 the stbuf and attributes come from an unrelated (or out-of-range) VPROCEntry, so readdir in a vproc subdir returns wrong sizes and modes for every file but the first.

**When it goes wrong:** `ls -l` on a /vdifproc/NNNNN-xxxxxxxx directory with more than one file.

**Suggested fix:** `*stbuf = &vfe->vpsb; return nx+1;`

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-7: packet_time_seq mis-scales pointer arithmetic when peeking at the neighbouring packet
<!-- review:issue M6SUPPORT-7 key=c1269735538d unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/m6support/vdifsg2.c:157`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsg2.c#L153-L175) in `packet_time_seq` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    if (pt < pl) {          /* start, ptbe case */
      while (pt < pl) {   /* want start time, forward advance */
        frames = frames_fw;
        if (((VDIFHeader *)pt)->w1.invalid ||
            ((VDIFHeader *)pt+dp)->w1.invalid ||
            (((VDIFHeader *)(pt))->w2.df_num_insec ==
             ((VDIFHeader *)(pt+dp))->w2.df_num_insec))
                { pt += dp; frames_fw ++; }
        else break;
      }
      /* shift once more to pt+dp which is not invalid */
      pt += dp; frames_fw ++;
      frames = frames_fw / nvthreads;
    } else if (pt > pl) {   /* end, pten case */
      while (pt > pl) {   /* want end time, backward advance */
        frames = frames_bw;
        if (((VDIFHeader *)pt)->w1.invalid ||
            ((VDIFHeader *)pt-dp)->w1.invalid ||
            (((VDIFHeader *)(pt))->w2.df_num_insec ==
             ((VDIFHeader *)(pt-dp))->w2.df_num_insec))
                { pt -= dp; frames_bw --; }
        else break;
      }
```

`((VDIFHeader *)pt+dp)` casts first, so dp advances in units of sizeof(VDIFHeader) (32 bytes) rather than uint32_t words. The next line correctly uses `(VDIFHeader *)(pt+dp)`. The invalid-bit test therefore reads the wrong packet, possibly beyond the block or mapping. The backward case has the same mistake with `pt-dp`. For multi-thread (NOEMA, vtps>1) sequences the start/end block times, and thus the stripe ordering and gap detection, are computed from the wrong packets.

**When it goes wrong:** NOEMA/vthreads_seq files (nvthreads >= 2) read through vdifuse.

**Suggested fix:** Use `((VDIFHeader *)(pt+dp))->w1.invalid` and `((VDIFHeader *)(pt-dp))->w1.invalid`.

**Same pattern at:** [`applications/m6support/vdifsg2.c:170`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsg2.c#L170)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-8: first/final_sgv2_harder extrapolate over invalid packets but never store the corrected frame number
<!-- review:issue M6SUPPORT-8 key=1cabec3622b8 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/m6support/vdiftst.c:632`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L631-L637) in `first_sgv2_harder` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    if (cnt > 0) {                          /* extrapolated first */
        nb = v0.w2.df_num_insec - cnt;
        if (nb < 0) {
            v0.w1.secs_inre --;
            v0.w2.df_num_insec = nb + pkt_rate;
        }
    }
```

After skipping `cnt` invalid packets, `nb = df_num_insec - cnt` is computed, but df_num_insec is only updated when nb<0 (second rollover). In the normal case the first-packet time is left cnt frames too late. In final_sgv2_harder cnt starts at 1 for the very last packet, so the extrapolation should use cnt-1. It also never writes `nb` back, and when the last packet is valid with df==pkt_rate-1 it wrongly increments secs and sets df to df-pkt_rate (negative, wrapping in the 24-bit field). Fragment start/end times (and so sequence ordering and duration) are wrong for files with fill packets at the edges.

**When it goes wrong:** An sg2 file whose first or last block contains invalid (fill) packets, which sends analyze_fragment_sgv2 to the 'harder' path.

**Suggested fix:** First: `v0.w2.df_num_insec = nb<0 ? nb+pkt_rate : nb` (adjusting secs on wrap). Final: use `nb = df + (cnt-1)`, then `if (nb >= pkt_rate) {secs++; nb -= pkt_rate;} vf.w2.df_num_insec = nb;`

**Same pattern at:** [`applications/m6support/vdiftst.c:665`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L665)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-9: FILE handles leaked on fragment-analysis error paths
<!-- review:issue M6SUPPORT-9 key=6b78cd180cb5 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** resource
- **Where:** [`applications/m6support/vdiftst.c:457`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L450-L460) in `analyze_fragment_vdif` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    if (fseeko(fp, head_off, SEEK_SET))
        return(perror("fseeko"), 2);
    /* don't know the packet length, so we have a weak test here */
    if ((nb = fread(buf, 1, BUF_SIZ-1, fp)) < BUF_SIZ-1)
        return(perror("fread"), 3 + fclose(fp));
    v0 = (VDIFHeader *)buf;
    pkt_len = 8 * v0->w3.df_len;
    if ((pkt_len < 32) || (pkt_len > (BUF_SIZ - 32)))
        return(vdiflog(-1,
            "Error: unusual frame length of %lu(>%d) bytes in %s\n",
            pkt_len, BUF_SIZ-32, path), 4);
```

Several early returns do not fclose(fp). `unusual frame length` (the usual result for a non-VDIF file that passes the name test) is one; the fseeko failure and the `Corrupt pkt rate` return at 491-492 are others. analyze_fragment_sgv2 has the same leaks at the `unusual frame length` return (532-534) and at 573-574. vdif_rigor_by_magic leaks fp when fewer than 5 words can be read. Each rejected file therefore leaks one descriptor, so scanning a directory with a few hundred to a thousand non-VDIF files exhausts the fd limit and later fopen/stat calls fail.

**When it goes wrong:** Run `vdifuse -c ... -xfiles dir` on a directory tree with many *_*_*.vdif-named files that are not valid VDIF.

**Suggested fix:** Funnel all returns through a single exit that fcloses fp (e.g. `err: fclose(fp); return rv;`).

**Same pattern at:** [`applications/m6support/vdiftst.c:491`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L491), [`applications/m6support/vdiftst.c:532`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L532), [`applications/m6support/vdiftst.c:573`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L573), [`applications/m6support/vdiftst.c:96`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiftst.c#L96)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-10: Bus-error context freed too late: release_done sees a zeroed FFInfo, leaking the context and leaving the handler armed
<!-- review:issue M6SUPPORT-10 key=65ab91cd0316 unit=m6support-vdifuse -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** resource
- **Where:** [`applications/m6support/vdifsig.c:219`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdifsig.c#L215-L227) in `vdsig_release_done` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
void vdsig_release_done(FFInfo *ffi, int result)
{
    VDSigContext *cp = (VDSigContext *)ffi->cntxt;
    if (result < 0) vdiftrace(-1, VDT("release result %d\n"), result);
    if (!cp || !cp->catchbuserrs) return;
    if (vdsig_trap_rv) vdiftrace(-1, VDT("rv release %d on fh %d\n"),
        vdsig_trap_rv, release_ffi->fh);
    release_ffi = 0;
    /* disable the handler and restore the default */
    if (sigaction(SIGBUS, &cp->defl, (struct sigaction*)0))
        vdiftrace(-1, VDT("sigaction nonzero return (release clr)\n"));
    vdsig_free(ffi);
}
```

do_vorr_release() memsets the FFIcache entry to 0 (vdiforr.c:226) before vorr_release() calls vdsig_release_done(&FFIcache[fh], res). At that point ffi->cntxt is NULL, so release_done returns at line 219 before restoring SIGBUS to SIG_DFL, clearing release_ffi, and calling vdsig_free(). Every opened/released sequence with bus-error catching enabled (default for -xm6sg) leaks a VDSigContext (three ucontext_t). The release SIGBUS handler also stays installed with release_ffi pointing at a zeroed entry. A later SIGBUS then exits with code 107, bypassing the intended read/open handlers' behaviour.

**When it goes wrong:** Open and close any sgv2 sequence repeatedly with -xm6sg; observe growth, or a SIGBUS after the first release.

**Suggested fix:** Save `void *cntxt = ffp->cntxt` before do_vorr_release and pass the saved context to release_done (or free it inside do_vorr_release before the memset), and restore SIG_DFL unconditionally.

**Same pattern at:** [`applications/m6support/vdiforr.c:226`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiforr.c#L226), [`applications/m6support/vdiforr.c:353`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/vdiforr.c#L353)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-11: toucher_task loop never increments its counter and walks off the mapping; task data lives on a returned stack frame
<!-- review:issue M6SUPPORT-11 key=bc670873da99 unit=m6support-tools -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/m6support/sg_spwrda.c:95`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sg_spwrda.c#L93-L97) in `toucher_task / spawn_toucher_thread` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    for (cc = 0; ++cc < cnt/10; ) {
        pthread_mutex_lock(&sg_advice_pthreads[f].tmx);
        for (ii = 0; ii < 10; addr += page)
            tot += *(char *)addr;
        pthread_mutex_unlock(&sg_advice_pthreads[f].tmx);
```

The inner loop is `for (ii = 0; ii < 10; addr += page) tot += *(char *)addr;`. `ii` is never incremented, so the loop never ends. `addr` advances a page per iteration until it leaves the mapped file and the thread takes SIGSEGV, which kills the whole process. In addition, `spawn_toucher_thread` and `spawn_readahead_thread` pass the address of a local `task_data` to a new thread and then return, so the thread reads a dead stack frame. The threads are never detached or joined (`sg_advice_term` joins only the toucher tid), and the readahead threads leak. The same stack-address pattern is at sg_spwrda.c:68.

**When it goes wrong:** SG_ACCESS_ADVICE=5 (toucher) or 4 (readahead) set in the environment, then any call to sg_advice().

**Suggested fix:** Use `for (ii = 0; ii < 10; ii++, addr += page)`; malloc the task struct and free it in the thread; create the threads detached or join them.

**Same pattern at:** [`applications/m6support/sg_spwrda.c:68`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sg_spwrda.c#L68)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-12: sg_first_time_check / sg_final_time_check dereference NULL from sg_pkt_by_num (always NULL for flat files)
<!-- review:issue M6SUPPORT-12 key=f3d7f2d3ee36 unit=m6support-tools -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** error-handling
- **Where:** [`applications/m6support/sg_access.c:1158`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sg_access.c#L1156-L1160) in `sg_first_time_check` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    do {
        vx = (VDIFHeader *)sg_pkt_by_num(sgi, cnt, &nl, &endp);
        if (!vx->w1.invalid) {
            sgi->ref_epoch = vx->w2.ref_epoch;
            first_secs = vx->w1.secs_inre;
```

Both functions run for SG_VERSION_FLAT as well as OK_2. They call sg_pkt_by_num() and use `vx->w1.invalid` without a NULL check. For flat files all the sg_*_pkts counts are zero (see flat_final_update), so sg_pkt_by_num() always falls through to `ii == 4` and returns NULL. The first-time check is entered whenever the first or final packet was invalid, which sets the times to 0. The final check also passes `total_pkts - cnt`, which goes negative for files with fewer than 1200 packets, and that also returns NULL.

**When it goes wrong:** A flat VDIF file whose first or last packet is an invalid/fill packet, or an sg file with fewer than 1200 packets whose final packets are all invalid.

**Suggested fix:** `if (!vx) break;` (or `continue`) after each sg_pkt_by_num call; implement a flat-file branch that indexes by read_size.

**Same pattern at:** [`applications/m6support/sg_access.c:1189`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sg_access.c#L1189)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-13: m6sc_per_file ignores sg_open failure and reuses stale SGInfo; flat picker then returns a bogus near-NULL pointer
<!-- review:issue M6SUPPORT-13 key=77ce052aa40b unit=m6support-tools -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/m6support/per_file.c:1088`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/per_file.c#L1086-L1112) in `m6sc_per_file / random_packet_fl` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    work.file_start_secs = sg_current_or_elapsed_secs((double *)0);

    (void)sg_open(file, &work.sgi);
    bump_logfile();
    if (verb>1) fprintf(stdout, "file: Have Opened-%d: %s\n", n, file);

    stats_chmask(&work.bsi, work.stat_chans);
    work.bsi.packet_octets = work.sgi.vdif_signature.bits.df_len - 4;
    if (work.bsi.packet_octets > work.stat_octets)
        work.bsi.packet_octets = work.stat_octets;
    work.bsi.bits_sample = work.sgi.vdif_signature.bits.bps + 1;

    if (work.pps_search > 0) {
        if (verb>1) fprintf(stdout, "mode: pps-search-%d\n", work.pps_search);
        switch (work.sgi.sg_version) {
        case SG_VERSION_OK_2: picker = search_packet_sg; break;
        case SG_VERSION_FLAT: picker = search_packet_fl; break;
        default:              picker = search_packet_er; break;
        }
        work.pickername = picker_name(picker);
        check_search(picker);
    } else if (work.pkts_loops > 0) {
        if (verb>1) fprintf(stdout, "mode: pkt-loops-%d\n", work.pkts_loops);
        switch (work.sgi.sg_version) {
        case SG_VERSION_OK_2: picker = random_packet_sg; break;
        case SG_VERSION_FLAT: picker = random_packet_fl; break;
        default:              picker = random_packet_er; break;
```

The return value of `sg_open()` is discarded. When mm_init fails (empty or unreadable file), `sg_info()` is not run, so `work.sgi` keeps the previous file's sg_version, read_size and packet counts. After the previous file's sg_close, `smi.start` is NULL. For a previous flat file, `random_packet_fl` and `sequence_packet_fl` compute `smi.start + ww*read_size` with a NULL start and return that non-NULL pointer. `seq_pkt_check` then dereferences it. Statistics and the summary for the failed file also report the previous file's data.

**When it goes wrong:** scan_check on a list of files where a flat file is followed by an empty or unopenable file.

**Suggested fix:** `if (!sg_open(file, &work.sgi)) { work.sgi.sg_version = SG_VERSION_NOT; ... report failure and return }`; also reject `!smi.start` in the flat pickers.

**Same pattern at:** [`applications/m6support/per_file.c:250`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/per_file.c#L250)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-14: stats_check_1bit counts 32 samples per octet but accumulates 64
<!-- review:issue M6SUPPORT-14 key=bff727e17d36 unit=m6support-tools -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/m6support/sc_stats.c:76`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sc_stats.c#L68-L78) in `stats_check_1bit` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
void stats_check_1bit(BSInfo *bsi, uint64_t *optr)
{
    int ii, ss, ch;
    uint64_t val;
    for (ii = 0; ii < (int)bsi->packet_octets; ii++)
        for (val = *optr++, ss = 0, ch = 1; ss < 64; ss++, val >>= 1, ch <<= 1)
            if (bsi->channel_bits == 0 || bsi->channel_mask & ch)
                bsi->bstates[val & 0x1] ++;
    bsi->bcounts += ((bsi->channel_bits == 0) ? 32 : bsi->channel_bits) *
        bsi->packet_octets;
}
```

Each 64-bit octet holds 64 one-bit samples and the loop increments bstates 64 times per octet. `bcounts` is incremented by 32*packet_octets (copy-paste from the 2-bit version). The state percentages in stats_repstr and accum_stats' pc[] therefore sum to about 200%. accum_stats then compares them with the 0.5 targets and flags stat_err, so 1-bit data is reported as 'data?'. Also `ch` is an int shifted up to 63 times, which is undefined behaviour above bit 31, so the channel mask cannot work past 32 channels. In stats_chmask `1 << atoi(s)` has the same limit.

**When it goes wrong:** Scan checking of 1-bit VDIF data (bps=0).

**Suggested fix:** Use 64 (not 32) as the default per-octet sample count in stats_check_1bit, and use a uint64_t for `ch`.

**Same pattern at:** [`applications/m6support/sc_stats.c:96`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sc_stats.c#L96)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-15: check_random uses the pkt pointer after it has been advanced past the checked run
<!-- review:issue M6SUPPORT-15 key=91bd226074c5 unit=m6support-tools -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/m6support/per_file.c:314`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/per_file.c#L312-L322) in `check_random` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
        if (fails == 0 && work.stat_octets > 0) {
            int dp = work.sgi.read_size/sizeof(uint32_t);
            for (ii = 0; ii < nl; ii++, pkt += dp)
                stats_check(&work.bsi, (uint64_t*)(pkt + 8));
        }
#if EXTEND_HCHK
        if (work.extend_hchk) extended_hdr_chk(pkt);
#endif /* EXTEND_HCHK */
        if (work.stat_delta)
            stats_delta(&work.bsi, &work.blst, &work.bdel,
                pkt, nl, work.cur_numb, work.sgi.smi.start);
```

The statistics loop `for (ii = 0; ii < nl; ii++, pkt += dp)` leaves `pkt` one packet beyond the last checked packet. The following `extended_hdr_chk(pkt)` and `stats_delta(..., pkt, ...)` (which calls stats_timestamp() and reads the header) then use that pointer. When the run ends at the end of a block or file, that is beyond the data, or beyond eomem. At the file end this is an out-of-bounds read of the mmap, which can raise SIGBUS or SEGV. The timestamp and offset reported are also for the wrong packet. A related problem: random_packet_sg case 3 sets `*endp = pkt + nlp*read_size`, which scales by 4 because pkt is a uint32_t*, so end is far too large and the `pkt >= end` check in seq_pkt_check never fires.

**When it goes wrong:** sdelta= or exthdr= enabled in random mode, with a random run ending at the last packet of the file or block.

**Suggested fix:** Keep the original pointer (`uint32_t *p0 = pkt;`) for the stats loop and pass p0 to stats_delta/extended_hdr_chk; use `(char*)pkt + nl*read_size` for end.

**Same pattern at:** [`applications/m6support/per_file.c:181`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/per_file.c#L181)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-16: fix_the_file reads past the end of the input mapping on truncated trailing packet and when stepping
<!-- review:issue M6SUPPORT-16 key=d0c991a620ed unit=m6support-tools -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/m6support/fix_the_file.c:256`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/fix_the_file.c#L250-L281) in `fx_copy / fx_init` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    while (in < fxp->smi.eomem && ou < fxp->smo.eomem) {
        /* check signature */
        vscheck = sg_get_vsig((uint32_t *)in, (void *)0,
            fxp->verb > 1 ? fxp->verb - 2 : 0,
            "copy:  ", &fxp->vsign, (short *)0);
        if (vscheck == fxp->vsign.word) {   /* -> valid: copy, update */
            memcpy(ou, in, fxp->pktsize);
            fxp->good ++;
            if (!first) {
                first = ou;
                fxp->patches ++;
            }
            final = ou;
            lastin = in;
            if (++goodpkts >= fxp->prate) {
                if (fxp->verb)
                    fprintf(stdout, "a run of %ld goodpkts\n", goodpkts);
                goodpkts = 0;
            }
        } else {                            /* -> invalid: search & fill */
            goodpkts = 0;
            report_good(fxp, first, final);
            for (steps = 0; in < fxp->smi.eomem; steps++) {
                /* we will assume we are at least word aligned */
                in += sizeof(uint32_t);
                vscheck = sg_get_vsig((uint32_t *)in, (void *)0,
                    fxp->verb > 1 ? fxp->verb - 2 : 0,
                    "step:  ", &fxp->vsign, (short *)0);
                if (vscheck == fxp->vsign.word) break;
            }
```

The loop tests only `in < eomem`. It then reads a header at `in` and, if the signature matches, memcpy()s `pktsize` bytes without checking `in + pktsize <= eomem`. The recovery loop `in += 4` can also leave `in == eomem` and call sg_get_vsig() there before the end check. A file truncated mid-packet is exactly the case this tool is for, and it produces SIGBUS or a garbage copy past the file. Also, fx_init sets `pktsize = df_len*8` from the first header with no check that it is nonzero or fits in the file. A zero df_len gives zero-size copies and an endless loop.

**When it goes wrong:** A damaged input file ending in a partial VDIF packet, or whose first header has df_len == 0.

**Suggested fix:** Require `in + pktsize <= eomem` before sg_get_vsig/memcpy in the loops; break when `in + 32 > eomem`; validate pktsize in fx_init.

**Same pattern at:** [`applications/m6support/fix_the_file.c:274`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/fix_the_file.c#L274), [`applications/m6support/fix_the_file.c:101`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/fix_the_file.c#L101)

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-17: Unsigned underflow of num_check in check_sequence (and mixed units)
<!-- review:issue M6SUPPORT-17 key=687336f202df unit=m6support-tools -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** integer
- **Where:** [`applications/m6support/per_file.c:341`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/per_file.c#L337-L343) in `check_sequence` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    num_check = (work.pkts_runs == 0)
              ? work.sgi.total_pkts / work.pkts_seqdelta
              : (uint32_t)work.pkts_runs;
    if (work.pkts_seqoffset + num_check > work.sgi.total_pkts)
        num_check = work.sgi.total_pkts / work.pkts_seqdelta
            - work.pkts_seqoffset - 1;
    for (tt = 0; tt < num_check; ) {
```

`num_check` is uint32_t. The clamp `total_pkts / seqdelta - seqoffset - 1` mixes a step count with a packet offset. It underflows to about 4 billion whenever `starter >= total_pkts/delta - 1`. For example, delta=10, starter=5000 and 10000 packets gives (1000 - 5000 - 1). The loop then spins, counting NULL packets as failures, until the alarm or time limit. The same applies if starter is beyond the end of the file with delta=1. In block mode (delta == wr_block) seqoffset counts blocks but is compared with total_pkts.

**When it goes wrong:** -c starter=N -c delta=D with N >= total_pkts/D - 1 (loops=0).

**Suggested fix:** Compute remaining = (total_pkts > offset) ? (total_pkts - offset)/delta : 0 and clamp num_check to that.

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-18: update_ehs_his increments count on the unused history slot instead of the previous one
<!-- review:issue M6SUPPORT-18 key=b5df07394b84 unit=m6support-tools -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`applications/m6support/exthdr.c:217`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/exthdr.c#L215-L224) in `update_ehs_his` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    if (wss->srch_hwrite > 0 &&
        wss->srch_history[wss->srch_hwrite - 1].offset == wss->srch_next) {
        wss->srch_history[wss->srch_hwrite].count ++;
    } else {
        wss->srch_history[wss->srch_hwrite].offset = wss->srch_next;
        wss->last_datum =
        wss->srch_history[wss->srch_hwrite].zdatum = ext_hdr_work.last_datum;
        wss->srch_history[wss->srch_hwrite].count = 1;
        if (++ wss->srch_hwrite >= wss->srch_halloc) ehs_more(wss, 0);
    }
```

When the previous entry has the same offset (`history[hwrite-1].offset == srch_next`), the code does `history[hwrite].count++`. Slot `hwrite` is the next, not yet written entry, and it comes from an unzeroed realloc. The repeat count of the real entry is never incremented, and the garbage in the spare slot is modified. The next real write overwrites it, so the visit counts reported by extended_report are wrong.

**When it goes wrong:** Search revisiting the same packet offset twice in a row (e.g. while stepping over invalid packets in ehs_search).

**Suggested fix:** `wss->srch_history[wss->srch_hwrite - 1].count++;`

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-19: sg_vthreadsdone does not count thread id 0 as a thread
<!-- review:issue M6SUPPORT-19 key=287582a936b0 unit=m6support-tools -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/m6support/sg_access.c:1105`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sg_access.c#L1104-L1111) in `sg_vthreadsdone` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
    for (vv = 0; vv < MAX_VDIF_THREADS; vv++) {
        if (sgi->vthreads[vv] > 0) {
            if (sgi->verbose>1) fprintf(sgalog,
                "sg_vthreadsdone thread[%d] is %d\n", vv, sgi->vthreads[vv]);
            sgi->nvthreads++;
        }
        pkt[vv] = (VDIFHeader*)sg_pkt_by_num(sgi, vv, 0, 0);
    }
```

sg_vthreads() treats entries with `0 <= id <= max_legal` as valid. This loop counts only `vthreads[vv] > 0`, so a stream with threads {0,1,2,3} reports nvthreads = 3, and a single-thread-0 stream reports 0. The `check_vthread_seq(nvthreads, pkt, ...)` call therefore skips the last pair, and the `notseq < nvthreads/2` decision and vthreadsep used by vdifuse are computed with the wrong count.

**When it goes wrong:** Any multi-thread VDIF file whose thread ids start at 0 (the normal case).

**Suggested fix:** `if (sgi->vthreads[vv] >= 0)`

**Notes:** _(anyone: add what you find, with your name)_

---

### M6SUPPORT-20: sg_final_time_check extrapolation is off by one frame
<!-- review:issue M6SUPPORT-20 key=f992b02d69af unit=m6support-tools -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/m6support/sg_access.c:1193`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/m6support/sg_access.c#L1189-L1198) in `sg_final_time_check` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```c
        vx = (VDIFHeader *)sg_pkt_by_num(sgi,
            sgi->total_pkts - cnt, &nl, &endp);
        if (!vx->w1.invalid) {
            final_secs = vx->w1.secs_inre;
            final_frame = vx->w2.df_num_insec + cnt;
            update_fr_cnt_max_fr_frame(vx->w2.df_num_insec,sgi->frame_cnt_max);
            if (final_frame > (int)sgi->frame_cnt_max) {
                final_frame -= (sgi->frame_cnt_max + 1);
                final_secs ++;
            }
```

`cnt` starts at 1 for the last packet, so the packet at `total_pkts - cnt` is `cnt-1` frames before the final one. The code computes `final_frame = df_num_insec + cnt`, which is one frame too many. The first-packet version correctly uses cnt starting at 0 with `- cnt`. When the final packet is invalid, the reported final time and frame (and hence scan duration) are off by one frame.

**When it goes wrong:** Fill/invalid packets at the end of a file.

**Suggested fix:** `final_frame = vx->w2.df_num_insec + (cnt - 1);`

**Notes:** _(anyone: add what you find, with your name)_

---
