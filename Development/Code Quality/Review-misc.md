<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: misc

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| misc | 1 | 378 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 3 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**misc**: A small standalone tool that writes a SIGPROC filterbank header to stdout from command-line options. It's mostly copied SIGPROC helper code. The main risks are unchecked argument parsing and a fixed-size source_name buffer. The send_coords checks are also wrong.

Files: `utilities/misc/m5fb_makeheader.c`

</details>
<!-- review:units:end -->

## Issues

### MISC-1: Unbounded strcpy of -source_name into 80-byte buffer
<!-- review:issue MISC-1 key=04103b00c9c5 unit=misc -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`utilities/misc/m5fb_makeheader.c:339`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/utilities/misc/m5fb_makeheader.c#L338-L339) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
    } else if (strings_equal(argv[i],"-source_name")) {
      strcpy(source_name,argv[++i]);
```

The -source_name argument is copied with strcpy into the global source_name[80] without a length check. A longer name overflows the buffer. Also, an option given as the last argument makes argv[++i] read argv[argc], which is NULL. atof/atoi/strcpy on NULL then crash (the same happens for every option that takes a value).

**When it goes wrong:** m5fb_makeheader -source_name <string longer than 79 chars>, or any value-taking option as the final argument.

**Suggested fix:** Use snprintf(source_name,sizeof(source_name),"%s",argv[i+1]) and check i+1<argc before consuming a value.

**Same pattern at:** [`utilities/misc/m5fb_makeheader.c:321`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/utilities/misc/m5fb_makeheader.c#L321)

**Notes:** _(anyone: add what you find, with your name)_

---

### MISC-2: send_coords conditions are always true (|| should be &&)
<!-- review:issue MISC-2 key=d0afd3cc8df1 unit=misc -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`utilities/misc/m5fb_makeheader.c:283`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/utilities/misc/m5fb_makeheader.c#L283-L286) in `send_coords` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  if ((raj != 0.0) || (raj != -1.0)) send_double("src_raj",raj);
  if ((dej != 0.0) || (dej != -1.0)) send_double("src_dej",dej);
  if ((az != 0.0)  || (az != -1.0))  send_double("az_start",az);
  if ((za != 0.0)  || (za != -1.0))  send_double("za_start",za);
```

Each condition `(x != 0.0) || (x != -1.0)` is always true, so the intended suppression of unset coordinates (0 or -1) never happens. The header always contains src_raj, src_dej, az_start and za_start, including zero or placeholder values, which downstream SIGPROC tools may treat as real pointing.

**When it goes wrong:** Any run with az_start or za_start left at the default 0.0, or with src_raj or src_dej set to -1.

**Suggested fix:** Use && in all four conditions.

**Notes:** _(anyone: add what you find, with your name)_

---

### MISC-3: send_long writes platform-dependent size; swap_long swaps only 4 bytes
<!-- review:issue MISC-3 key=29fd2a1ba5a7 unit=misc -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** format
- **Where:** [`utilities/misc/m5fb_makeheader.c:124`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/utilities/misc/m5fb_makeheader.c#L117-L131) in `swap_long` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
void swap_long( long *pi ) /* includefile */
{
  unsigned char t;
  unsigned char *pc;

  pc = (unsigned char *)pi;

  t = pc[0];
  pc[0] = pc[3];
  pc[3] = t;

  t = pc[1];
  pc[1] = pc[2];
  pc[2] = t;
}
```

On LP64 systems long is 8 bytes, but swap_long and swap_ulong swap only the first 4 bytes, and send_long writes sizeof(long) bytes. With swapout set the result would be corrupt. In practice swapout is never set and send_long is never called, so the effect is latent.

**When it goes wrong:** Use of send_long or swap_long with swapout on a 64-bit host.

**Suggested fix:** Use int32_t, or swap sizeof(long) bytes.

**Same pattern at:** [`utilities/misc/m5fb_makeheader.c:101`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/utilities/misc/m5fb_makeheader.c#L101)

**Notes:** _(anyone: add what you find, with your name)_

---
