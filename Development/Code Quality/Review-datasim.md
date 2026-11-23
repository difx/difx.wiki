<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: datasim

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| datasim | 10 | 2,697 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-12 | claude-sonnet-5-5 | 9 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**datasim**: datasim is an MPI-based VLBI data simulator. It generates a common noise signal, derives per-station subbands from it, applies delay, fractional-sample and fringe corrections, quantizes to 2-bit VDIF, and then zips and concatenates the per-subband files. The subband DSP has a definite one-element heap overflow in the Hermitian fill. The spectral-resolution search is broken, and the command-line and MPI setup code has several unchecked-bounds and mismatched-delete problems. I only read the code; I did not build or run anything.

Not reviewed: catvdif.h, vdifzipper.h and datasim.h only skimmed or read in part (small headers). util.h was read but the main focus was the .cpp files.; The behaviour of the vdifio helpers (nextVDIFHeader, createVDIFHeader) and of the DiFX replacement vector library was not verified against their sources. So I did not report any frame-numbering offset between the subband files and vdifzipper.

Files: `applications/datasim/src/catvdif.cpp`, `applications/datasim/src/catvdif.h`, `applications/datasim/src/datasim.cpp`, `applications/datasim/src/datasim.h`, `applications/datasim/src/subband.cpp`, `applications/datasim/src/subband.h`, `applications/datasim/src/util.cpp`, `applications/datasim/src/util.h`, `applications/datasim/src/vdifzipper.cpp`, `applications/datasim/src/vdifzipper.h`

</details>
<!-- review:units:end -->

## Issues

### DATASIM-1: fillBuffreqtemp writes one element past the end of d_buffreqtemp
<!-- review:issue DATASIM-1 key=37e9b657a7fe unit=datasim -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** memory
- **Where:** [`applications/datasim/src/subband.cpp:817`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/subband.cpp#L807-L824) in `Subband::fillBuffreqtemp` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
void Subband::fillBuffreqtemp()
{
  // copy data from d_procbuffreq to the first half of d_buffreqtemp
  for(size_t i = 0; i < d_vpsamps; i++)
  {
    // copy data
    d_buffreqtemp[i].re = d_procbuffreq[i].re;
    d_buffreqtemp[i].im = d_procbuffreq[i].im;

    // the second half of d_buffreqtemp possesses the Hermitian property of the signal
    d_buffreqtemp[2*d_vpsamps - i].re = d_buffreqtemp[i].re;
    d_buffreqtemp[2*d_vpsamps - i].im = -d_buffreqtemp[i].im;
  }
  // set the value at DC and Nyquist to 0
  // will this cause problem?
  d_buffreqtemp[d_vpsamps].re = d_buffreqtemp[0].re = 0.0;
  d_buffreqtemp[d_vpsamps].im = d_buffreqtemp[0].im = 0.0;
}
```

d_buffreqtemp is allocated with 2*d_vpsamps elements (subband.cpp:107). The loop runs i from 0 to d_vpsamps-1 and writes d_buffreqtemp[2*d_vpsamps - i]. At i=0 that is index 2*d_vpsamps, one past the end, so every processed packet writes 8 bytes beyond the heap block. Indices d_vpsamps+1..2*d_vpsamps-1 are what the Hermitian fill should cover, and [2N-i] for i=0 should be skipped, since it aliases DC.

**When it goes wrong:** Every call to processdata(), that is every VDIF packet of every subband.

**Suggested fix:** Loop `for(i=1;i<d_vpsamps;i++)` for the mirror write (set [0] and [vpsamps] to zero separately), or allocate 2*d_vpsamps+1 elements.

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-2: getSpecRes never resets isGCD, so only 0.5 MHz can ever succeed
<!-- review:issue DATASIM-2 key=7c2e09fa6ffa unit=datasim -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/datasim/src/util.cpp:196`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/util.cpp#L191-L209) in `getSpecRes` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
  do
  {
    cnt++; // the highest chosen specRes is 0.5MHz, therefore, cnt starts from 1
    tempSpecRes = 1.0 / pow(2, cnt);
    for(it = freqdiff.begin(); it != freqdiff.end(); it++)
      isGCD &= is_integer(*it / tempSpecRes);
    for(it = bandwidth.begin(); it != bandwidth.end(); it++)
      isGCD &= is_integer(*it / tempSpecRes);

  // if one or more results are not integers
  // divide the value of tempSpecRes by 2
  // if GCD cannot be found at 1/(2^10), stop the calculation
  }while(!isGCD && (cnt < 10));

  if(cnt == 10)
  {
    cout << "Failed to calculate spectral resoluation ..." << endl;
    return EXIT_FAILURE;
  }
```

isGCD is initialised to true outside the do/while loop and only ever AND-ed. Once a test fails at cnt=1 (0.5 MHz) it stays false for every finer resolution. The loop then runs to cnt==10 and reports failure, although 0.25, 0.125 and so on would have worked. The `cnt == 10` check also rejects a success found exactly at cnt=10. Only band 0 of each antenna is examined, but initSubbands later requires every recorded band's offset to be a multiple of specRes. Its failure return is ignored by the caller (datasim.cpp:498).

**When it goes wrong:** Any observation where band frequencies or bandwidths are not integer multiples of 0.5 MHz (for example offsets of 0.25 MHz), or where non-first bands have odd offsets.

**Suggested fix:** Reset `isGCD = true` at the top of each iteration, and test `isGCD` rather than `cnt==10` to decide success. Include every recorded band in the checks, and check the return value of initSubbands.

**Same pattern at:** [`applications/datasim/src/datasim.cpp:498`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L498)

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-3: -s option writes antSEFDs[] without a bound; antidx also indexes it unchecked
<!-- review:issue DATASIM-3 key=fbb0eeb7fddc unit=datasim -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`applications/datasim/src/datasim.cpp:132`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L125-L135) in `cmdparser` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
        else
        {
          istringstream ss(optarg);
          string token;
          int cnt = 0;
          while(getline(ss, token, ','))
          {
            setupinfo.antSEFDs[cnt] = atoi(token.c_str());
            cnt++;
          }
        }
```

The comma-separated SEFD list is stored in setupinfo.antSEFDs[cnt] with no check against MAXANT (20). A longer list overruns the array and corrupts the following fields of the setup struct (inputfilename, linesignal and so on). Separately, initSubbands indexes setupinfo.antSEFDs[antidx] (util.cpp:129) and main prints antSEFDs[i] (datasim.cpp:410) with no check that the number of datastreams is at most MAXANT. More than 20 antennas therefore read out of bounds.

**When it goes wrong:** `-s` with more than 20 values, or an input with more than 20 datastreams.

**Suggested fix:** Stop at cnt<MAXANT (error out otherwise), and verify numdatastreams <= MAXANT after the config is loaded.

**Same pattern at:** [`applications/datasim/src/util.cpp:129`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/util.cpp#L129), [`applications/datasim/src/datasim.cpp:410`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L410)

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-4: strcpy of the input file name into a 50-byte field
<!-- review:issue DATASIM-4 key=ec2829d61ff7 unit=datasim -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`applications/datasim/src/datasim.cpp:226`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L224-L227) in `cmdparser` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
  else
  {
    strcpy(setupinfo.inputfilename, argv[optind]);
  }
```

setupinfo.inputfilename has size MAXLEN=50 (util.h:36) and is filled with an unchecked strcpy from argv. A path of 50 or more characters overflows into linesignal and the later fields of the setup struct, or beyond. Absolute paths to .input files are routinely this long.

**When it goes wrong:** Running with an input path of 50 or more characters.

**Suggested fix:** Check strlen(argv[optind]) < MAXLEN, or use strncpy and terminate the string explicitly.

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-5: getopt_long result stored in a `char`; the loop never ends on platforms where char is unsigned
<!-- review:issue DATASIM-5 key=19a292c62bb8 unit=datasim -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** integer
- **Where:** [`applications/datasim/src/datasim.cpp:101`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L86-L102) in `cmdparser` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
  char tmp;
  static struct option long_options[] = {
    {"help",      no_argument,        0,  'h'},
    {"flux",      required_argument,  0,  'f'},
    {"sefd",      required_argument,  0,  's'},
    {"seed",      required_argument,  0,  'd'},
    {"verbose",   no_argument,        0,  'v'},
    {"test",      no_argument,        0,  't'},
    {"specline",  required_argument,  0,  'l'},
    {"numdivs",   required_argument,  0,  'n'},
    {"pcal",      required_argument,  0,  'p'},
    {"specres",   required_argument,  0,  'r'},
    {0,           0,                  0,   0 }
  };
  int long_index = 0;
  while((tmp=getopt_long(argc,argv,"hf:s:d:vtl:n:p:r:",
              long_options, &long_index)) != -1)
```

`char tmp` receives getopt_long()'s int return. On platforms where plain char is unsigned (ARM/aarch64, PowerPC) the value -1 becomes 255, so `!= -1` is always true. The while loop then never terminates and falls into `default: usage(); exit`, so the program exits with an error even for valid arguments.

**When it goes wrong:** Building and running on aarch64 or ppc64 Linux.

**Suggested fix:** Declare `int tmp`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-6: catvdif phase indexes the telescope table with myid before checking myid < numdatastreams
<!-- review:issue DATASIM-6 key=69c5238b228c unit=datasim -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/datasim/src/datasim.cpp:643`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L641-L646) in `main` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
  else
  {
    string antname = config->getTelescopeName(myid);
    if(myid < numdatastreams)
      catvdif(antname, setupinfo.verbose, myid, div);
  }
```

When numprocs >= numdatastreams, every rank calls config->getTelescopeName(myid) before testing `myid < numdatastreams`. That indexes telescopetable with an index outside the table, which is undefined behaviour (a crash is likely) for the extra ranks. The same pattern is used with antidx in the per-subband setup (`antname.at(size()-1)` on an empty name is also unguarded). Running with more MPI ranks than stations is the normal way to get subband parallelism.

**When it goes wrong:** mpirun with np greater than the number of stations (for example np=8 with 3 stations and time-based div=1).

**Suggested fix:** Move the getTelescopeName call inside the `if(myid < numdatastreams)` block.

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-7: Mismatched delete / delete[] on arrays
<!-- review:issue DATASIM-7 key=81b69be2eb51 unit=datasim -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`applications/datasim/src/subband.cpp:741`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/subband.cpp#L730-L741) in `Subband::addstationnoise` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
  float* noise = new float [d_blksize*2];
  // generate station noise with the same variance as the common signal
  gencplx(noise, d_blksize*2, STDEV, rng_inst, d_verbose);

  // add station noise to d_temp
  for(size_t idx = 0; idx < d_blksize; idx++)
  {
    d_temp[idx].re += sqrt(d_antSEFD) * noise[2*idx];
    d_temp[idx].im += sqrt(d_antSEFD) * noise[2*idx+1];
  }

  delete noise;
```

`noise` is allocated with new[] and released with plain `delete`, which is undefined behaviour. It happens for every subband and every time step. The same mistake occurs in main, where commFreqSig is allocated with new[] and released with `delete`. The memory is also leaked (gaussianfilter, sbinfo and subbandsinfo are never freed).

**When it goes wrong:** Every call to fabricatedata().

**Suggested fix:** Use `delete [] noise;` (and `delete [] commFreqSig;`), or use std::vector.

**Same pattern at:** [`applications/datasim/src/datasim.cpp:602`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/datasim.cpp#L602)

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-8: vdifzipper ignores failed opens and short reads; the try/catch is dead code
<!-- review:issue DATASIM-8 key=bb8e4cda7593 unit=datasim -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/datasim/src/vdifzipper.cpp:154`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/vdifzipper.cpp#L120-L184) in `vdifzipper` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
  try
  {
    // open multi-channel vdif file to write to
    outputvdif.open((antname + "-" + cc.str() + ".vdif").c_str(), ios::binary);
    if(verbose >= 2)
    {
      cout << " Opened " << antname+ "-" + cc.str() << ".vdif for writing ..." << endl;
    }
    // open vdif file of each channel
    for(size_t ch = 0; ch < numrecordedbands; ch++)
    {
      stringstream ss;
      ss << ch;
      ostringstream filename;
      filename << antname << "_" << ss.str() << "-" << cc.str() << ".vdif";
      chfile[ch].open(filename.str().c_str(), ios::binary);
      if(verbose >= 2)
      {
        cout << " Opened input file " << filename.str() << endl;
      }
    }

    for(size_t idx = 0; idx < totalnumframes; idx++)
    {
      //update VDIF Header for the next packet
      if(idx != totalnumframes - 1)
        nextVDIFHeader((vdif_header *)outputvdifbuf, (int) framespersec);
      // loop through all the channels
      for(size_t ch = 0; ch < numrecordedbands; ch++)
      {
```

No exceptions are enabled on the ofstream/ifstream objects, so the catch clause is never executed. If a per-channel input file is missing or truncated (for example because another rank failed, or the frame count was rounded differently from the subband writer), read() silently fails. Zero-filled buffers are then packed and written, producing a bad output file without any error message. totalnumframes is also computed from the float durus and truncated, so the final frame may be dropped for non-exact durations.

**When it goes wrong:** A missing or short subband file, or durus/1e6*framespersec falling just below an integer due to float rounding.

**Suggested fix:** Check `chfile[ch]` and `outputvdif` after open and read, and abort or report on failure. Compute the frame count in double with rounding.

**Notes:** _(anyone: add what you find, with your name)_

---

### DATASIM-9: getNumSamps casts before dividing, truncating the band coverage
<!-- review:issue DATASIM-9 key=78225a66351c unit=datasim -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** integer
- **Where:** [`applications/datasim/src/util.cpp:242`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/datasim/src/util.cpp#L238-L243) in `getNumSamps` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
int getNumSamps(Configuration* config, int configindex, float specRes, size_t verbose)
{
  float maxChanFreq = getMaxChanFreq(config, configindex, verbose);
  assert(is_integer(maxChanFreq / specRes));
  return (int)maxChanFreq / specRes;
}
```

`(int)maxChanFreq / specRes` truncates maxChanFreq to an integer before the division, instead of casting the quotient. For a non-integer total bandwidth (for example 0.5*N MHz, which getSpecRes allows) the result is too small. Subband copyToTemp would then read past commFreqSig (startIdx+blksize > numSamps). The assert on the previous line is compiled out under NDEBUG.

**When it goes wrong:** Non-integer maxChanFreq, such as an antenna with 0.5 MHz bandwidth and an odd number of bands.

**Suggested fix:** `return (int)(maxChanFreq / specRes + 0.5);`

**Notes:** _(anyone: add what you find, with your name)_

---
