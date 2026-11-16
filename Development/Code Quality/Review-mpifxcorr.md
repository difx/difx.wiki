<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: mpifxcorr

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| mpifxcorr-control | 14 | 9,317 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-opus-5-5 | 10 |
| mpifxcorr-core | 11 | 9,532 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-opus-5-5 | 10 |
| mpifxcorr-datastreams | 42 | 14,492 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-opus-5-5 | 9 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**mpifxcorr-control**: This unit parses the .input/.calc/.im/polyco/pulsar files into Configuration, Model and Polyco, and runs the FxManager control loop (work hand-out, Visibility buffer locking, the writer and monitor threads). The parsing code mostly works but has many copy-paste and wrong-index mistakes. The biggest risks are in code that runs routinely: consistencyCheck indexes configs[-1] for skipped scans, the FxManager catch-up path compares nanoseconds with seconds, getDMatchingBand indexes zoom bands wrongly, and the linear-to-circular flag is never passed to most Mode types. The monitor socket code leaks file descriptors on every failed reconnect.

Not reviewed: configuration.h, polyco.h, fxmanager.h, model.h: only the struct definitions and the inline accessors that were needed were checked, not every accessor; mpifxcorr/utils/mpispeed.cpp and mpiinittest.cpp: read but only test tools; noted (not reported) that BufferSize (long long) is truncated to int when passed to senddata/recvdata; Most cppcheck/clang-tidy leads were checked and dropped as noise: uninitialised members that are set before use, casts through void*, rounding warnings, and leaks at program exit (Configuration is never deleted in mpifxcorr)

Files: `mpifxcorr/src/configuration.cpp`, `mpifxcorr/src/configuration.h`, `mpifxcorr/src/fraction.h`, `mpifxcorr/src/fxmanager.cpp`, `mpifxcorr/src/fxmanager.h`, `mpifxcorr/src/model.cpp`, `mpifxcorr/src/model.h`, `mpifxcorr/src/mpifxcorr.cpp`, `mpifxcorr/src/polyco.cpp`, `mpifxcorr/src/polyco.h`, `mpifxcorr/utils/checkmpifxcorr.cpp`, `mpifxcorr/utils/dedisperse_difx.cpp`, `mpifxcorr/utils/mpiinittest.cpp`, `mpifxcorr/utils/mpispeed.cpp`

**mpifxcorr-core**: This unit is the correlator core: Core (receive ring, process threads, cross-multiply, uv-shift and averaging, pulsar binning, STA/kurtosis dumps), Mode (unpack, fringe rotation, FFT, autocorrelations), the PCal extractors, Visibility (calibration and SWIN/PCAL output) and SwitchedPower. The normal single-config, non-pulsar, circular-feed path is consistent. The real defects sit in less-used paths: freeing per-config arrays when the config changes (a double free), pulsar scrunch buffers, linear-to-circular conversion, kurtosis STA dumps, the LBA 8/16-bit modes, phased-array mode and fractional pcal.

Not reviewed: pcal.cpp unit-test section (lines ~1780-2244) and the '#if 0' obsolete extractor code: skimmed only, it is not used in production; pcal_impl.h, core.h, visibility.h, switchedpower.h: only grepped for the declarations needed to verify findings; pcal.cpp DSB complex spectrum handling (pcal.cpp:1003, 1585): this reverses the array (n <-> N-1-n) where the comment says it swaps halves. It may be wrong but I could not confirm the intended tone ordering, so it is not reported

Files: `mpifxcorr/src/core.cpp`, `mpifxcorr/src/core.h`, `mpifxcorr/src/mode.cpp`, `mpifxcorr/src/mode.h`, `mpifxcorr/src/pcal.cpp`, `mpifxcorr/src/pcal.h`, `mpifxcorr/src/pcal_impl.h`, `mpifxcorr/src/switchedpower.cpp`, `mpifxcorr/src/switchedpower.h`, `mpifxcorr/src/visibility.cpp`, `mpifxcorr/src/visibility.h`

**mpifxcorr-datastreams**: These files are the mpifxcorr datastream layer: the DataStream base class (buffer ring, control-array setup, file/network/fake readers) and its format readers for Mark5 (Mk5, Mark5B), VDIF, Mark6 and the Mark5 module, plus the VDIF muxer, watchdog and helpers. The base buffer logic is old but mostly sound. The worst defects are in the per-format subclasses: a wrong scan-skip condition copied into three readers, swapped mark5bfix arguments at end of file, and a control-flag loop that throws away partly valid subints. Network sync recovery and the Mark5-module error paths are also fragile. Most static-analysis leads are uninitialised-member, cast-through-void or rounding noise. The two leads that matter here (mk5.cpp:887, mk5.cpp:98) were checked and are harmless as written.

Not reviewed: nativemk5.cpp: only the moduleRead/moduleToMemory paths and the read-pointer arithmetic were read in detail; the directory/scan-search and status code was skimmed; mark5bmark5.cpp and vdifmark5.cpp: initialiseFile scan search and the dataRead slot management were skimmed, not traced in full; vdifmark6_datastream.cpp, mark5bmark6_datastream.cpp dataRead/loop functions: skimmed; only the arguments and scan logic were compared against the file-based versions; Header-only and small files (alert, sysutil, mathutil, pthreadbarrier_osx, the *_stubs files and the headers) were only glanced at; datamuxer.cpp corner turners: checked the index and length arithmetic for the 2/4/8/16-thread cases; the bit-level output order was not fully verified

Files: `mpifxcorr/src/alert.cpp`, `mpifxcorr/src/alert.h`, `mpifxcorr/src/datamuxer.cpp`, `mpifxcorr/src/datamuxer.h`, `mpifxcorr/src/datastream.cpp`, `mpifxcorr/src/datastream.h`, `mpifxcorr/src/mark5bfile.cpp`, `mpifxcorr/src/mark5bfile.h`, `mpifxcorr/src/mark5bmark5.cpp`, `mpifxcorr/src/mark5bmark5.h`, `mpifxcorr/src/mark5bmark5_stubs.cpp`, `mpifxcorr/src/mark5bmark6_datastream.cpp`, `mpifxcorr/src/mark5bmark6_datastream.h`, `mpifxcorr/src/mark5utils.cpp`, `mpifxcorr/src/mark5utils.h`, `mpifxcorr/src/mathutil.cpp`, `mpifxcorr/src/mathutil.h`, `mpifxcorr/src/mk5.cpp`, `mpifxcorr/src/mk5.h`, `mpifxcorr/src/mk5mode.cpp`, `mpifxcorr/src/mk5mode.h`, `mpifxcorr/src/mpifxcorr.h`, `mpifxcorr/src/nativemk5.cpp`, `mpifxcorr/src/nativemk5.h`, `mpifxcorr/src/nativemk5_stubs.cpp`, `mpifxcorr/src/pthreadbarrier_osx.cpp`, `mpifxcorr/src/pthreadbarrier_osx.h`, `mpifxcorr/src/sysutil.cpp`, `mpifxcorr/src/sysutil.h`, `mpifxcorr/src/vdiffake.cpp`, `mpifxcorr/src/vdiffake.h`, `mpifxcorr/src/vdiffile.cpp`, `mpifxcorr/src/vdiffile.h`, `mpifxcorr/src/vdifmark5.cpp`, `mpifxcorr/src/vdifmark5.h`, `mpifxcorr/src/vdifmark5_stubs.cpp`, `mpifxcorr/src/vdifmark6_datastream.cpp`, `mpifxcorr/src/vdifmark6_datastream.h`, `mpifxcorr/src/vdifnetwork.cpp`, `mpifxcorr/src/vdifnetwork.h`, `mpifxcorr/src/watchdog.cpp`, `mpifxcorr/src/watchdog.h`

</details>
<!-- review:units:end -->

## Issues

### MPIFXCORR-1: consistencyCheck reads configs[-1] for scans with no config (SKIP / no matching rule)
<!-- review:issue MPIFXCORR-1 key=5589a6b60d5e unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/src/configuration.cpp:3256`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L3253-L3266) in `Configuration::consistencyCheck` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  for(int i=initscan;i<model->getNumScans();i++)
  {
    confindex =  scanconfigindices[i];
    if(configs[confindex].pulsarbin)
    {
      for(int j=initsec;j<=model->getScanDuration(i);j++)
      {
        timesec = model->getScanStartSec(i, startmjd, startseconds) + startseconds + j;
        if(Polyco::getCurrentPolyco(confindex, startmjd, timesec/86400.0, configs[confindex].polycos, configs[confindex].numpolycos, false) == NULL) {
          if(mpiid == 0) //only write one copy of this error message
            cfatal << startl << "Could not find a polyco to cover MJD " << startmjd + timesec/86400 << ", sec " << timesec % 86400 << " - aborting!!!" << endl;
          return false;
        }
      }
```

populateScanConfigList deliberately leaves scanconfigindices[i] = -1 for scans that a SKIP rule matches or that no rule matches, and FxManager::execute skips those scans (fxmanager.cpp:312). The pulsar-polyco check here uses confindex = scanconfigindices[i] without checking it, so it reads configs[-1].pulsarbin from before the array. If that garbage is non-zero it then passes configs[-1].polycos/numpolycos to Polyco::getCurrentPolyco. That can crash, or it can abort a valid job with a false 'Could not find a polyco' error.

**When it goes wrong:** Any job where a scan inside the job time range has no applicable config (a SKIP rule, or a rule set that does not cover every scan).

**Suggested fix:** confindex = scanconfigindices[i]; if(confindex < 0) { initsec = 0; continue; }

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-2: locateVisIndex catch-up loop compares a nanosecond difference with inttime in seconds
<!-- review:issue MPIFXCORR-2 key=89afa8bc06ac unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** units
- **Where:** [`mpifxcorr/src/fxmanager.cpp:777`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L774-L808) in `FxManager::locateVisIndex` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
    //d'oh - its newer than we can handle - have to drop old data until we catch up
    cwarn << startl << "Data was received which is too recent (scan " << corescan << ", " << coresec << " sec + " << corens << "ns).  Will force existing data to be dropped until we have caught up coreid="<< coreid << endl;

    while(difference > inttime)
    {
      count = 0;
      //abandon the oldest vis, even though it hasn't been filled yet
      perr = pthread_mutex_unlock(&(bufferlock[oldestlockedvis]));
      if(perr != 0)
        csevere << startl << "Error in fxmanager locking visibility " << newestlockedvis << endl;
      islocked[oldestlockedvis] = false;
      while(!islocked[oldestlockedvis])
      {
        oldestlockedvis = (oldestlockedvis+1)%vblength;
        count++;
      }
      for(int j=0;j<count;j++)
      {
        newestlockedvis = (newestlockedvis+1)%vblength;
        perr = pthread_mutex_lock(&(bufferlock[newestlockedvis]));
        if(perr != 0)
          csevere << startl << "Error in fxmanager locking visibility " << newestlockedvis << endl;
        islocked[newestlockedvis] = true;
        vis = visbuffer[newestlockedvis];
        if(corescan > vis->getCurrentScan())
          difference = LLONG_MAX; //its in the future cf the start of this vis, but doesn't belong here
        else if (corescan < vis->getCurrentScan())
          difference = LLONG_MIN; //its in a previous scan, so definitely doesn't belong here
        else //does belong to this scan - safe to call timeDifference
          difference = vis->timeDifference(coresec, corens);
```

difference is an s64 in nanoseconds (from Visibility::timeDifference), and every other comparison in the function uses inttime*1e9. The outer while uses `difference > inttime`, i.e. seconds. Once the inner loop has found the right Visibility (difference < inttime*1e9 but still more than a few ns), the outer loop keeps going. It abandons more Visibilities and keeps locking newer ones until difference drops to <= inttime ns, which in practice means negative. The data is then returned into a Visibility whose start is later than the data's own time, so it is accumulated into the wrong integration, and good integrations are dropped as well.

**When it goes wrong:** The 'too recent' recovery path: a Core result arrives more than vblength-3 integrations ahead, e.g. after a slow writer, a stalled datastream or a network hiccup in real-time or e-VLBI.

**Suggested fix:** while(difference >= static_cast<s64>(inttime*1000000000.0)) { ... }

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-3: getDMatchingBand indexes zoom bands with the total band index (out-of-bounds, wrong band returned)
<!-- review:issue MPIFXCORR-3 key=54e7b93d30f3 unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/src/configuration.cpp:891`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L885-L904) in `Configuration::getDMatchingBand` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
int Configuration::getDMatchingBand(int configindex, int datastreamindex, int bandindex) const
{
  const datastreamdata& ds = datastreamtable[configs[configindex].datastreamindices[datastreamindex]];
  if(bandindex >= ds.numrecordedbands) {
    for(int i=0;i<ds.numzoombands;i++)
    {
      if(ds.zoombandlocalfreqindices[bandindex] == ds.zoombandlocalfreqindices[i] && (i != bandindex))
        return i;
    }
  }
  else {
    for(int i=0;i<ds.numrecordedbands;i++)
    {
      if(ds.recordedbandlocalfreqindices[bandindex] == ds.recordedbandlocalfreqindices[i] && (i != bandindex))
        return i;
    }
  }

  return -1;
}
```

Callers pass a total band index k (recorded bands first, then zoom bands; see visibility.cpp:599-612 and getDTotalFreqIndex). In the zoom branch, bandindex >= numrecordedbands is used directly as an index into zoombandlocalfreqindices, which has only numzoombands entries, so the read is out of bounds. The function also returns the zoom-local index i, not numrecordedbands+i, and the `i != bandindex` test can never exclude the band itself. Visibility then uses the result (or -1) as an index into autocorrcalibs[i][...], so cross-hand autocorrelation Tsys scaling for zoom bands is wrong and can read out of range.

**When it goes wrong:** A datastream with zoom bands, a TSYS > 0 entry in the .input (online Tsys calibration), and cross-polarisation autocorrelations.

**Suggested fix:** int z = bandindex - ds.numrecordedbands; compare ds.zoombandlocalfreqindices[z] with ds.zoombandlocalfreqindices[i] for i != z, and return ds.numrecordedbands + i.

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-4: getMode passes stream.filterbank as the linear2circular argument, so L2C is ignored for most formats
<!-- review:issue MPIFXCORR-4 key=31186d5413f5 unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/configuration.cpp:991`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L989-L991) in `Configuration::getMode` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
      }

      return new Mk5Mode(this, configindex, datastreamindex, streamrecbandchan, streamchanstoaverage, conf.blockspersend, guardsamples, stream.numrecordedfreqs, streamrecbandwidth, stream.recordedfreqclockoffsets, stream.recordedfreqclockoffsetsdelta, stream.recordedfreqphaseoffset, stream.recordedfreqlooffsets, stream.numrecordedbands, stream.numzoombands, stream.numbits, stream.sampling, stream.tcomplex, stream.filterbank, stream.filterbank, conf.fringerotationorder, conf.arraystridelen[datastreamindex], conf.writeautocorrs, framebytes, framesamples, stream.format);
```

The Mk5Mode, LBAMode(VSOP), LBA8BitMode and LBA16BitMode constructors take (..., bool fbank, bool linear2circular, ...), but getMode passes stream.filterbank twice. Only the LBASTD case (line 948) passes stream.linear2circular. If a datastream sets 'PROCESSING METHOD: L2C', the parser accepts it and logs 'Linear to Circular enabled' (line 1565), but for VDIF/Mark5B/Mark4/CODIF etc. no conversion is done, so linear-pol data is labelled and output as circular. If filterbank is ever set instead, L2C is wrongly switched on.

**When it goes wrong:** .input datastream with PROCESSING METHOD = L2C (or LINEAR2CIRCULAR) and any format other than LBASTD.

**Suggested fix:** Replace the second `stream.filterbank` argument with `stream.linear2circular` in all four constructor calls.

**Same pattern at:** [`mpifxcorr/src/configuration.cpp:953`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L953), [`mpifxcorr/src/configuration.cpp:960`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L960), [`mpifxcorr/src/configuration.cpp:967`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L967)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-5: anyusbxlsb is computed from raw baseline-table rows, not the config's baselines
<!-- review:issue MPIFXCORR-5 key=6c08f2ce123e unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`mpifxcorr/src/configuration.cpp:3198`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L3193-L3204) in `Configuration::consistencyCheck` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  for(int i=0;i<numconfigs;i++)
  {
    configs[i].anyusbxlsb = false;
    for(int j=0;j<numbaselines;j++)
    {
      for(int k=0;k<baselinetable[j].numfreqs;k++)
      {
        if(baselinetable[j].oddlsbfreqs[k] > 0)
          configs[i].anyusbxlsb = true;
      }
    }
  }
```

For each config, the loop runs j over 0..numbaselines-1 and reads baselinetable[j], not baselinetable[configs[i].baselineindices[j]]. In multi-config jobs, where configs use different baseline-table rows, a config's USB x LSB flag comes from another config's baselines. visibility.cpp:918 uses anyUsbXLsb() to decide whether LSB autocorrelations are relabelled to the opposite-sideband frequency, so autocorrelation frequency IDs can be wrong or missed.

**When it goes wrong:** A multi-config job where mixed-sideband correlation happens only in baseline-table rows not at positions 0..numbaselines-1, or the reverse.

**Suggested fix:** const baselinedata &bl = baselinetable[configs[i].baselineindices[j]]; for(k<bl.numfreqs) if(bl.oddlsbfreqs[k] > 0) ...

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-6: Rule matching: MJD STOP test is inverted and QUAL never matches
<!-- review:issue MPIFXCORR-6 key=0e36b07f68c9 unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/configuration.cpp:2096`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L2094-L2118) in `Configuration::populateScanConfigList` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
      if(r.mjdStart > 0 && r.mjdStart > model->getScanStartMJD(i))
        applies = false;
      if(r.mjdStop > 0 && r.mjdStop > model->getScanEndMJD(i))
        applies = false;
      //cout << "Looking at scan " << i+1 << "/" << model->getNumScans() << endl;
      srcnameapplies = false;
      calcodeapplies = false;
      qualapplies = false;
      if(r.sourcename.compare("") == 0)
        srcnameapplies = true;
      if(r.calcode.compare("") == 0)
        calcodeapplies = true;
      if(r.qual < 0)
        qualapplies = true;
      src = model->getScanPointingCentreSource(i);
      iss.str(r.sourcename);
      while(getline(iss, token, ',')) {
         if(token.compare(src->name) == 0)
           srcnameapplies = true;
      }
      iss.clear();
      if(r.calcode.compare(src->calcode) == 0)
        calcodeapplies = true;
      if(r.qual == src->qual)
        calcodeapplies = true;
```

A rule with MJD STOP should not apply when the scan ends after mjdStop, but the code rejects the scan when `r.mjdStop > scanEnd`, i.e. exactly the scans that lie inside the window. Separately, the source-qualifier comparisons set calcodeapplies instead of qualapplies (lines 2117 and 2130). qualapplies is only true when qual < 0, so any rule with a QUAL never applies. difxio writes both keys (difx_rule.c:136-151), so these rules give silently wrong config assignment or skipped scans.

**When it goes wrong:** .input rule containing 'RULE n MJD STOP' or 'RULE n QUAL'.

**Suggested fix:** if(r.mjdStop > 0 && r.mjdStop < model->getScanEndMJD(i)) applies = false; and use qualapplies = true for the r.qual == src->qual matches.

**Same pattern at:** [`mpifxcorr/src/configuration.cpp:2117`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L2117), [`mpifxcorr/src/configuration.cpp:2130`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/configuration.cpp#L2130)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-7: Monitor socket fd leaked on every failed connect / pending-connect failure
<!-- review:issue MPIFXCORR-7 key=0f64bc85cd1f unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** resource
- **Where:** [`mpifxcorr/src/fxmanager.cpp:951`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L937-L957) in `FxManager::checkSocketStatus` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
        /* Get the return code from the connect */
        int ret;
        socklen_t len=sizeof(ret);
        status=getsockopt(mon_socket,SOL_SOCKET,SO_ERROR,&ret,&len);
        if (status<0) {
          mon_socket = -1;
          monsockStatus=CLOSED;
          perror("getsockopt");
          cdebug << startl << "GETSOCKOPT FAILED" << endl;
          return false;
        }

        /* ret=0 means success, otherwise it contains the errno */
        if(ret) {
          mon_socket = -1;
          monsockStatus=CLOSED;
          errno=ret;
          //perror("connect");
          cinfo << startl << "Connection to monitor server failed" << endl;
          return false;
        }
```

When a pending non-blocking connect fails (getsockopt error or SO_ERROR != 0), mon_socket is set to -1 without close(). openMonitorSocket does the same when connect() fails immediately (line 1057) and when F_GETFL fails (line 1023). checkSocketStatus retries the connection on each monitor send, i.e. every monitor_skip visibilities. If the monitor server is down for a long correlation, the manager leaks one descriptor per attempt and can eventually hit EMFILE, which also breaks output-file and difxmessage socket opens.

**When it goes wrong:** mpifxcorr run with -M<host>:<port> while no monitor server is listening (connection refused) for a long job.

**Suggested fix:** close(mon_socket) before setting mon_socket = -1 in each failure branch (fxmanager.cpp:942, 951, 1023, 1057).

**Same pattern at:** [`mpifxcorr/src/fxmanager.cpp:942`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L942), [`mpifxcorr/src/fxmanager.cpp:1023`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L1023), [`mpifxcorr/src/fxmanager.cpp:1057`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L1057)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-8: Polyco coefficient array is sized from the first entry only, so later entries overflow it
<!-- review:issue MPIFXCORR-8 key=293e8ad81be7 unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`mpifxcorr/src/polyco.cpp:475`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/polyco.cpp#L472-L480) in `Polyco::loadPolycoFile` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
      //grab all the coefficients
      if(s == 0)
      {
        coefficients = new double[numcoefficients];
      }
      for(int i=0;i<numcoefficients;i++)
      {
        if(i%3 == 0) {
          iss.clear(); //clear the eof
```

To load sub-polyco `subcount`, the loop re-parses entries 0..subcount, but allocates coefficients only when s == 0, using that entry's numcoefficients. Later entries overwrite numcoefficients and write coefficients[0..numcoefficients-1]. freqcoefficientarray, phasecoefficientarray and timepowerarray are then sized from the final value, and the copy constructor copies that many elements. If any entry has more coefficients than the first, the heap buffer overflows. Also, if numcoefficients < 2, coefficients[1] is read out of bounds (line 509).

**When it goes wrong:** A polyco file that concatenates entries with different NCOEFF (e.g. polycos generated in separate tempo runs and merged).

**Suggested fix:** Reallocate when numcoefficients changes: `delete [] coefficients; coefficients = new double[numcoefficients];` on each iteration (and reject numcoefficients < 2).

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-9: Monitor thread can miss the shutdown signal and hang pthread_join
<!-- review:issue MPIFXCORR-9 key=8caf0ffe69ef unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** concurrency
- **Where:** [`mpifxcorr/src/fxmanager.cpp:833`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L830-L838) in `FxManager::MonitorThread` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  while(keepwriting) {

    pthread_mutex_lock(&moncondlock);
    perr = pthread_cond_wait(&writecond, &moncondlock);
    if (perr != 0)
      csevere << startl << "Error waiting on valid monitor data!!!!" << endl;
      // TODO QUIT HERE ON PERR?
    pthread_mutex_unlock(&moncondlock);
    if (!keepwriting) break;
```

MonitorThread calls pthread_cond_wait(&writecond, &moncondlock) with no predicate checked under the lock. keepwriting is tested before the lock is taken. In execute() (lines 367-382), keepwriting = false is set and a single cond_signal is sent. If the monitor thread is busy in send() or between the keepwriting test and the wait, the signal is lost and the thread blocks forever, so pthread_join(monthread) at line 389 hangs and the job never reports DONE.

**When it goes wrong:** Running with -M monitoring; shutdown happens while the monitor thread is sending data or between its loop test and its wait.

**Suggested fix:** Check `keepwriting` and a 'data ready' flag under moncondlock in a while loop around pthread_cond_wait, and set keepwriting=false while holding moncondlock (use pthread_cond_broadcast).

**Same pattern at:** [`mpifxcorr/src/fxmanager.cpp:377`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/fxmanager.cpp#L377)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-10: dedisperse_difx: snip duration has the wrong sign and the buffer bound check is off by one
<!-- review:issue MPIFXCORR-10 key=864cd690637e unit=mpifxcorr-control -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/utils/dedisperse_difx.cpp:156`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/utils/dedisperse_difx.cpp#L150-L160) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  for(int i=0;i<model->getNumScans();i++) {
    if(model->getScanDuration(i) > config->getExecuteSeconds())
       dur = model->getScanDuration(i);
     else
       dur = config->getExecuteSeconds();
     if(dotrim)
       dur = (snipstartmjd - snipendmjd)*86400.0 + maxdelayoffset - mindelayoffset;
     inttime = config->getIntTime(config->getScanConfigIndex(i));
     if(dur/inttime > maxnumintegrations)
       maxnumintegrations = (int)(dur/inttime + 0.99999); //round up if non-integer
  }
```

With the snip arguments, dur = (snipstartmjd - snipendmjd)*86400 + ... is negative for a valid start<end window. maxnumintegrations then stays 0 or comes out too small, and visibilities[] is allocated with too few rows. The guard at line 220 uses `offset > maxnumintegrations`, so offset == maxnumintegrations still passes, and line 235 then memcpy's into visibilities[offset], one past the end (a heap overflow even without trimming).

**When it goes wrong:** dedisperse_difx <input> <difx> <dm> <startmjd> <endmjd>; or any run where the data contains exactly one more integration than computed.

**Suggested fix:** dur = (snipendmjd - snipstartmjd)*86400.0 + maxdelayoffset - mindelayoffset; and use `if(offset >= maxnumintegrations)` at line 220.

**Same pattern at:** [`mpifxcorr/utils/dedisperse_difx.cpp:220`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/utils/dedisperse_difx.cpp#L220)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-11: allocateConfigSpecificThreadArrays frees baselineweight[i][b] inside the baseline loop (double free / use after free on every config change)
<!-- review:issue MPIFXCORR-11 key=14ff73f26c3f unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/src/core.cpp:2090`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L2080-L2106) in `Core::allocateConfigSpecificThreadArrays` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
        for(int b=0;b<binloop;b++)
        {
          for(int j=0;j<numbaselines;j++)
          {
            localfreqindex = config->getBLocalFreqIndex(oldconfigindex, j, i);
            if(localfreqindex > 0)
            {
              threadbytes[threadid] -= 4*config->getBNumPolProducts(oldconfigindex, j, localfreqindex);
              vectorFree(baselineweight[i][b][j]);
            }
            delete [] baselineweight[i][b];
          }
          delete [] baselineweight[i];
        }
        if(config->getMaxPhaseCentres(oldconfigindex) > 1)
        {
          for(int j=0;j<numbaselines;j++)
          {
            localfreqindex = config->getBLocalFreqIndex(oldconfigindex, j, i);
            if(localfreqindex > 0)
            {
              threadbytes[threadid] -= 4*config->getMaxPhaseCentres(oldconfigindex);
              vectorFree(baselineshiftdecorr[i][j]);
            }
            delete [] baselineshiftdecorr[i];
          }
        }
```

In the old-config cleanup, `delete [] baselineweight[i][b]` sits inside `for(j<numbaselines)`, so it runs numbaselines times. From j=1 on, the loop also reads `baselineweight[i][b][j]` from memory it has already freed. Likewise `delete [] baselineweight[i]` runs once per bin inside the b loop, and `delete [] baselineshiftdecorr[i]` (line 2104) runs once per baseline. Separately, the test `localfreqindex > 0` should be `>= 0`, so the vectors for local freq 0 are leaked.

**When it goes wrong:** Any job with more than one configuration (e.g. different setups, pulsar or non-pulsar sources, multiple phase centres) and at least 2 baselines. Each process thread calls this from loopprocess (core.cpp:542) at the config change.

**Suggested fix:** Move `delete [] baselineweight[i][b]` after the j loop and `delete [] baselineweight[i]` after the b loop. Move `delete [] baselineshiftdecorr[i]` after its j loop. Change both `localfreqindex > 0` tests to `>= 0`.

**Same pattern at:** [`mpifxcorr/src/core.cpp:2104`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L2104), [`mpifxcorr/src/core.cpp:2085`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L2085), [`mpifxcorr/src/core.cpp:2099`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L2099)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-12: linear2circular 'break' leaves the frequency loop, so only the first dual-pol frequency is processed
<!-- review:issue MPIFXCORR-12 key=ac1ec7ff491d unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/mode.cpp:1317`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mode.cpp#L1290-L1318) in `Mode::process` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
    if (count>1) {
      // Do linear to circular conversion if required
      if (linear2circular) {

	// FIXME: Apply gain correction

	if (config->getDRecordedBandPol(configindex, datastreamindex, indices[0])=='R') {
	    RcpIndex = indices[0];
	    LcpIndex = indices[1];
	  } else {
	    RcpIndex = indices[1];
	    LcpIndex = indices[0];
	  }
	  
	  // Rotate Lcp by 90deg
	  vectorMulC_cf32_I(phasecorrA[i], fftoutputs[LcpIndex][subloopindex], recordedbandchannels);
	  vectorMulC_cf32_I(phasecorrconjA[i], conjfftoutputs[LcpIndex][subloopindex], recordedbandchannels);

	  // Add and subtract
	  vectorSub_cf32(fftoutputs[LcpIndex][subloopindex], fftoutputs[RcpIndex][subloopindex], tmpvec, recordedbandchannels);
	  vectorAdd_cf32_I(fftoutputs[LcpIndex][subloopindex], fftoutputs[RcpIndex][subloopindex], recordedbandchannels);
	  vectorCopy_cf32(tmpvec, fftoutputs[LcpIndex][subloopindex], recordedbandchannels);

	  vectorSub_cf32(conjfftoutputs[LcpIndex][subloopindex], conjfftoutputs[RcpIndex][subloopindex], tmpvec, recordedbandchannels);
	  vectorAdd_cf32_I(conjfftoutputs[LcpIndex][subloopindex], conjfftoutputs[RcpIndex][subloopindex], recordedbandchannels);
	  vectorCopy_cf32(tmpvec, conjfftoutputs[LcpIndex][subloopindex], recordedbandchannels);

	  break; 
      } else if (phasepoloffset) {
```

The `break;` after the linear-to-circular add/subtract is not inside a switch or inner loop. It exits the enclosing `for(int i=0;i<numrecordedfreqs;i++)` loop. All later recorded frequencies are never fringe-rotated or FFT'd in that call, so their fftoutputs keep stale data from an earlier FFT. The deferred autocorrelation and weight block at lines 1355-1372 is also skipped, even for the frequency that was converted. Its own comment says it is meant to run after the conversion.

**When it goes wrong:** A datastream with linear2circular enabled and dual-pol data at more than one recorded frequency. Every FFT gives wrong cross-correlations for frequencies after the first, and zero autocorrelations/weights for all of them.

**Suggested fix:** Remove the `break;` (or replace the intent with a flag that skips only the cross-pol autocorrelation), so the loop continues and the linear2circular autocorr block runs.

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-13: createPulsarVaryingSpace deletes uninitialised pulsaraccumspace[f][x][i] for baselines without that frequency
<!-- review:issue MPIFXCORR-13 key=7a7d1c5ad03c unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/src/core.cpp:1993`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L1974-L1995) in `Core::createPulsarVaryingSpace` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
            for(int i=0;i<numbaselines;i++)
            {
              localfreqindex = config->getBLocalFreqIndex(oldconfigindex, i, f);
              if(localfreqindex >= 0)
              {
                for(int s=0;s<1;s++) //forced to single pulsar ephemeris for now
                {
                  for(int j=0;j<config->getBNumPolProducts(oldconfigindex,i,localfreqindex);j++)
                  {
                    for(int k=0;k<config->getNumPulsarBins(oldconfigindex);k++)
                    {
                      threadbytes[threadid] -= 8*freqchannels;
                      vectorFree(pulsaraccumspace[f][x][i][s][j][k]);
                    }
                    delete [] pulsaraccumspace[f][x][i][s][j];
                  }
                  delete [] pulsaraccumspace[f][x][i][s];
                }
              }
              delete [] pulsaraccumspace[f][x][i];
            }
            delete [] pulsaraccumspace[f][x];
```

Allocation does `pulsaraccumspace[f][x] = new cf32****[numbaselines]` without value-initialisation and sets entry i only when `localfreqindex >= 0`. The cleanup runs `delete [] pulsaraccumspace[f][x][i]` outside that test, so it calls delete[] on garbage pointers. The cleanup also runs at every thread exit (core.cpp:566). There it passes the configindex of slot (numprocessed+1), not lastconfigindex, so after a recent config change the arrays can be freed with the wrong config's dimensions.

**When it goes wrong:** Pulsar binning with scrunch output, where some frequency is not correlated on every baseline (e.g. a station with a subset of bands, or zoom bands). The process thread crashes at shutdown or at the config change.

**Suggested fix:** Move `delete [] pulsaraccumspace[f][x][i]` inside `if(localfreqindex >= 0)` (or use `new cf32****[numbaselines]()`). At line 566, pass `lastconfigindex` as the old config.

**Same pattern at:** [`mpifxcorr/src/core.cpp:2029`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L2029), [`mpifxcorr/src/core.cpp:566`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L566)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-14: Kurtosis STA dump writes past the MTU-sized starecordbuffer
<!-- review:issue MPIFXCORR-14 key=75a3d0762642 unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`mpifxcorr/src/core.cpp:1395`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L1389-L1424) in `Core::averageAndSendKurtosis` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  recordsize = sizeof(DifxMessageSTARecord) + sizeof(f32)*config->getSTADumpChannels();
  for (int i=0;i<numdatastreams;i++) {
    bytecount = 0;
    starecord = scratchspace->starecordbuffer;
    if(valid[i]) {
      for (int j=0;j<config->getDNumRecordedBands(procslots[index].configindex, i);j++) {
        if(bytecount + recordsize > config->getMTU()) {
          difxMessageSendBinary((const char *)(scratchspace->starecordbuffer), BINARY_STA, bytecount);
          bytecount = 0;
        }
        starecord = (DifxMessageSTARecord *)((char*)scratchspace->starecordbuffer + bytecount);
        starecord->messageType = STA_KURTOSIS;
        starecord->dsindex = i;
        starecord->coreindex = mpiid - (config->getNumDataStreams()+1);
        starecord->threadindex = threadid;
        sprintf(starecord->identifier, "%s", config->getJobName().substr(0,DIFX_MESSAGE_PARAM_LENGTH-1).c_str());
        starecord->nChan = config->getSTADumpChannels();
        starecord->scan = procslots[index].offsets[0];
        starecord->sec = model->getScanStartSec(procslots[index].offsets[0], startmjd, startseconds) + procslots[index].offsets[1];
        starecord->ns = procslots[index].offsets[2] + int(nsoffset);
        if(starecord->ns >= 1000000000) {
          starecord->ns -= 1000000000;
          starecord->sec++;
        }
        starecord->nswidth = int(nswidth);
        freqindex = config->getDRecordedFreqIndex(procslots[index].configindex, i, j);
        freqchannels = config->getFNumChannels(freqindex);
        if (freqchannels < starecord->nChan)
          starecord->nChan = freqchannels;
        starecord->bandindex = j;
```

starecordbuffer is `malloc(config->getMTU())`; when one record does not fit, line 522 only logs an error. averageAndSendAutocorrs guards with `recordsize <= getMTU()` (line 1192), but the kurtosis path does not. When recordsize > MTU, the first band sends a zero-length message and then writes a header plus nChan floats into a buffer smaller than that, overrunning the heap.

**When it goes wrong:** Kurtosis dumping is enabled at run time and sizeof(DifxMessageSTARecord)+4*min(STADumpChannels, nchan) > MTU, e.g. MTU 1500 and 512 STA channels.

**Suggested fix:** Add `if(recordsize > config->getMTU()) { delete [] valid; return; }` before the loop, as the autocorrelation path does (or allocate max(MTU, recordsize)).

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-15: LBA8BitMode/LBA16BitMode::unpack(int) never overrides Mode::unpack(int,int); 8/16-bit LBA data is unpacked through an empty lookup table
<!-- review:issue MPIFXCORR-15 key=4f88192cc18b unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/mode.cpp:1634`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mode.cpp#L1630-L1647) in `LBA8BitMode::unpack` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
LBA8BitMode::LBA8BitMode(Configuration * conf, int confindex, int dsindex, int recordedbandchan, int chanstoavg, int bpersend, int gsamples, int nrecordedfreqs, double recordedbw, double * recordedfreqclkoffs, double * recordedfreqclkoffsdelta, double * recordedfreqphaseoffs, double * recordedfreqlooffs, int nrecordedbands, int nzoombands, int nbits, bool fbank, bool linear2circular, int fringerotorder, int arraystridelen, bool cacorrs)
: Mode(conf,confindex,dsindex,recordedbandchan,chanstoavg,bpersend,gsamples,nrecordedfreqs,recordedbw,recordedfreqclkoffs,recordedfreqclkoffsdelta,recordedfreqphaseoffs,recordedfreqlooffs,nrecordedbands,nzoombands,nbits,Configuration::REAL,Configuration::SINGLE,recordedbandchan*2,fbank,linear2circular,fringerotorder,arraystridelen,cacorrs,recordedbw*2.0)
{}

float LBA8BitMode::unpack(int sampleoffset)
{
  unsigned char * packed = (unsigned char *)(&(data[((unpackstartsamples/samplesperblock)*bytesperblocknumerator)/bytesperblockdenominator]));

  for(int i=0;i<unpacksamples;i++)
  {
    for(int j=0;j<numrecordedbands;j++)
    {
      unpackedarrays[j][i] = (float)(*packed) - 128.0;
      packed++;
    }
  }
  return 1.0;
}
```

Mode::process calls the virtual `unpack(nearestsample, subloopindex)`. The 8- and 16-bit LBA subclasses declare `unpack(int sampleoffset)`, which hides the base function instead of overriding it (the compiler gives -Woverloaded-virtual for mode.h:234). So Mode::unpack runs and copies from `lookup`. The LBA8Bit/16Bit constructors never fill that table (vectorAlloc'd, uninitialised), so the unpacked samples are garbage. Even if the overrides were called, they read the stale `unpackstartsamples` without setting it from sampleoffset.

**When it goes wrong:** Correlating LBA8BIT or LBA16BIT format data (configuration.cpp:960, 967).

**Suggested fix:** Change both signatures to `virtual float unpack(int sampleoffset, int subloopindex)` (in mode.h too), and set `unpackstartsamples = sampleoffset` before computing `packed`.

**Same pattern at:** [`mpifxcorr/src/mode.cpp:1653`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mode.cpp#L1653), [`mpifxcorr/src/mode.h:400`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mode.h#L400), [`mpifxcorr/src/mode.h:415`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mode.h#L415)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-16: Phased-array path takes the channel count from freqtable[configindex] instead of freqtable[f]
<!-- review:issue MPIFXCORR-16 key=a34705c7269a unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/core.cpp:820`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/core.cpp#L818-L823) in `Core::processdata` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
      if(config->phasedArrayOn(procslots[index].configindex)) //phased array processing
      {
        freqchannels = config->getFNumChannels(procslots[index].configindex);
        for(int j=0;j<config->getFPhasedArrayNumPols(procslots[index].configindex, f);j++)
        {
          papol = config->getFPhaseArrayPol(procslots[index].configindex, f, j);
```

`freqchannels = config->getFNumChannels(procslots[index].configindex)` passes a config index to a function indexed by freq-table entry (configuration.h:342). The weighted add (lines 853-858) and the resultindex advance (line 864) then use the wrong length. If that entry has more channels than f, this reads past fftoutputs and writes past scratchspace->rotated (allocated maxchan) or threadcrosscorrs. If it has fewer, part of the spectrum is dropped.

**When it goes wrong:** Phased-array mode with freq-table entries that have different channel counts, or configindex >= freq table length (an out-of-bounds read of freqtable).

**Suggested fix:** `freqchannels = config->getFNumChannels(f);`

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-17: PCal::getNew can return NULL, and Mode dereferences it without a check
<!-- review:issue MPIFXCORR-17 key=2acbfa36e33a unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`mpifxcorr/src/mode.cpp:415`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mode.cpp#L409-L418) in `Mode::Mode` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
      localfreqindex = conf->getDLocalRecordedFreqIndex(confindex, dsindex, i);
      const long denom = config->getDPhaseCalDenominator(configindex, datastreamindex);
      const fraction tonespacing(config->getDPhaseCalIntervalHz(configindex, datastreamindex), denom);
      const fraction toneoffset(config->getDRecordedFreqPCalOffsetsHz(configindex, dsindex, localfreqindex), denom);
      pcalresults[i] = new cf32[conf->getDRecordedFreqNumPCalTones(configindex, dsindex, localfreqindex)]();
      extractor[i] = PCal::getNew(1e6*recordedbandwidth, tonespacing, toneoffset, 0, sampling, tcomplex);
      if (extractor[i]->getLength() != conf->getDRecordedFreqNumPCalTones(configindex, dsindex, localfreqindex))
        csevere << startl << "Developer Error: configuration.cpp and pcal.cpp do not agree on the number of tones: " << extractor[i]->getLength() << " != " << conf->getDRecordedFreqNumPCalTones(configindex, dsindex, localfreqindex) << " ." << endl;
      estimatedbytes += extractor[i]->getEstimatedBytes();
    }
```

PCal::getNew returns NULL (pcal.cpp:273) for fractional tone spacing (denom > 1) with complex data, or when No % Np != 0 for fractional spacing; both cases are marked TODO there. Mode immediately calls `extractor[i]->getLength()` and later `adjustSampleOffset`, `extractAndIntegrate`, `clear` and `getFinalPCal` on the pointer. The process thread segfaults while building the Mode, so the job dies with no useful message.

**When it goes wrong:** Pcal extraction on complex-sampled data (e.g. VGOS) with a photonic comb whose spacing is not an integer number of Hz (e.g. 700/9 MHz), or a fractional spacing/offset combination where No%Np != 0.

**Suggested fix:** After getNew: `if(extractor[i]==NULL){ cfatal << ... ; initok=false; extractor[i]=new PCalExtractorDummy(...) or abort; }`.

**Same pattern at:** [`mpifxcorr/src/pcal.cpp:273`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/pcal.cpp#L273)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-18: Visibility constructor subtracts half a subint where updateTime subtracts a full one, so the subint-to-integration mapping drifts
<!-- review:issue MPIFXCORR-18 key=5a73522c7bc6 unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`mpifxcorr/src/visibility.cpp:99`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/visibility.cpp#L95-L101) in `Visibility::Visibility` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  offsetns = offsetns + offsetnsperintegration;
  subintsthisintegration = (int)(((long long)(config->getIntTime(currentconfigindex)*1000000000.0))/config->getSubintNS(currentconfigindex));
  if(offsetns > config->getSubintNS(currentconfigindex)/2)
  {
    offsetns -= config->getSubintNS(currentconfigindex)/2;
    subintsthisintegration++;
  }
```

offsetns tracks how far an integration boundary falls into a subint. In the constructor, when it exceeds subint/2 the code adds one subint to the count but subtracts only `getSubintNS/2`. updateTime (lines 268-271, 285-288) subtracts the full `getSubintNS`. The leftover half subint changes the pattern of which integrations get an extra subint, for the first integration of every Visibility and all its later updateTime calls. Visibilities can then expect a different number of subints than FxManager sends them, giving mis-timed or wrongly normalised dumps and 'Somehow Visibility ... ended up with' warnings.

**When it goes wrong:** Integration time is not a multiple of the subint, with remainder (offsetnsperintegration) > subint/2, e.g. tInt = 1.0 s and subint = 0.16 s (remainder 0.04 s; 2x remainder over subint/2 on a later step).

**Suggested fix:** `offsetns -= config->getSubintNS(currentconfigindex);` to match updateTime.

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-19: Visibility::changeConfig dereferences polyco after detecting it is NULL
<!-- review:issue MPIFXCORR-19 key=274f3530d994 unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`mpifxcorr/src/visibility.cpp:1383`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/visibility.cpp#L1369-L1392) in `Visibility::changeConfig` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
    polyco = Polyco::getCurrentPolyco(configindex, expermjd + (experseconds + model->getScanStartSec(currentscan, expermjd, experseconds) + currentstartseconds)/86400, double((experseconds + model->getScanStartSec(currentscan, expermjd, experseconds) + currentstartseconds)%86400)/86400.0, config->getPolycos(configindex), config->getNumPolycos(configindex), false);
    if (polyco == NULL) {
      cfatal << startl << "Could not locate a Polyco to cover the timerange MJD " << expermjd + (experseconds + model->getScanStartSec(currentscan, expermjd, experseconds) + currentstartseconds)/86400 << ", seconds " << (experseconds + model->getScanStartSec(currentscan, expermjd, experseconds) + currentstartseconds)%86400 << " - aborting" << endl;
      Polyco::getCurrentPolyco(configindex, expermjd + (experseconds + model->getScanStartSec(currentscan, expermjd, experseconds) + currentstartseconds)/86400, double((experseconds + model->getScanStartSec(currentscan, expermjd, experseconds) + currentstartseconds)%86400)/86400.0, config->getPolycos(configindex), config->getNumPolycos(configindex), true);
      configuredok = false;
    }
    //polyco->setTime(expermjd + (experseconds + currentstartseconds)/86400, double((experseconds + currentstartseconds)%86400)/86400.0);
    if(config->scrunchOutputOn(configindex)) {
      //binweightdivisor is redundant except for scrunching now - should clean it up
      binweightdivisor = vectorAlloc_f32(1);
      binweightdivisor[0] = 0.0;
      for (int i=0;i<config->getNumPulsarBins(configindex);i++)
      {
        //binweightdivisor[0] += polyco->getBinWeightTimesWidth(i)*fftsperintegration;
        binweightdivisor[0] += polyco->getBinWeightTimesWidth(i);
      }
      //binweightdivisor[0] /= double(config->getNumPulsarBins(configindex));
    }
    else {
      binweightdivisor = vectorAlloc_f32(config->getNumPulsarBins(configindex));
      for (int i=0;i<config->getNumPulsarBins(configindex);i++)
      {
        binweightdivisor[i] = polyco->getBinWeightTimesWidth(i)*fftsperintegration;
      }
```

When no polyco covers the start of the visibility, the code logs a fatal error and sets configuredok=false. It then still calls `polyco->getBinWeightTimesWidth(i)` in both the scrunch and non-scrunch branches, which dereferences NULL. The manager node crashes before the graceful configuredok shutdown can happen.

**When it goes wrong:** A pulsar-binning config whose polyco files do not cover the start time of some integration, e.g. a polyco span that is too short or starts after the scan.

**Suggested fix:** Return (or skip the bin-weight setup) right after `configuredok = false;`, or guard the loops with `if(polyco != NULL)`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-20: SwitchedPower::feed subtracts sampleNumStart twice when rounding up to the sample granularity
<!-- review:issue MPIFXCORR-20 key=a486bb112282 unit=mpifxcorr-core -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`mpifxcorr/src/switchedpower.cpp:239`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/switchedpower.cpp#L236-L247) in `SwitchedPower::feed` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
		nextPhaseStart = ms->samprate*(phase+1LL)/(2*frequency) - sampleNumStart;
		if(nextPhaseStart % ms->samplegranularity > 0)
		{
			nextPhaseStart += ms->samplegranularity-(nextPhaseStart % ms->samplegranularity) - sampleNumStart;
		}

		for(int i = 0; i < nchan; i++)
		{
			counts[i] = 0;
		}
		status = mark5_stream_count_high_states(ms, nextPhaseStart - phaseStart, counts);
		if(status > 0)
```

nextPhaseStart has already been made relative to the frame start (`- sampleNumStart`, line 236). The granularity round-up on line 239 subtracts sampleNumStart again. Phase boundaries move earlier by sampleNumStart samples, and can end up before phaseStart. The count passed to mark5_stream_count_high_states is then wrong or negative, so on/off powers are misassigned or the loop breaks early and drops data.

**When it goes wrong:** Switched-power extraction on a format with samplegranularity > 1 where frames do not start on a second boundary (sampleNumStart > 0) and the phase boundary is not a multiple of the granularity.

**Suggested fix:** `nextPhaseStart += ms->samplegranularity - (nextPhaseStart % ms->samplegranularity);`

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-21: Next-scan search skips every scan whose config index is not 0
<!-- review:issue MPIFXCORR-21 key=f42cf932c894 unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/vdiffile.cpp:912`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/vdiffile.cpp#L908-L913) in `VDIFDataStream::diskToMemory` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
		// find next valid schedule scan
		do
		{
			++readscan;
		} while(readscan < model->getNumScans() && config->getScanConfigIndex(readscan));

```

When the read crosses the end of a schedule scan, the loop is meant to step past scans with no configuration, where getScanConfigIndex() returns -1. The condition `config->getScanConfigIndex(readscan)` is true for any nonzero value, so the loop also steps past every valid scan whose config index is 1, 2, and so on. readscan then points at the wrong scan or at the end of the job. Segment times are computed relative to the wrong scan start, and data for those scans is mislabelled or dropped, or the stream stops early. The same code is in the Mark5B file and Mark5B-on-Mark6 readers.

**When it goes wrong:** A job with more than one configuration (e.g. two setups, or a different config for some sources) where a VDIF/Mark5B file stream crosses from one scan into a scan using config index >= 1.

**Suggested fix:** } while(readscan < model->getNumScans() && config->getScanConfigIndex(readscan) < 0);

**Same pattern at:** [`mpifxcorr/src/mark5bfile.cpp:574`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mark5bfile.cpp#L574), [`mpifxcorr/src/mark5bmark6_datastream.cpp:423`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mark5bmark6_datastream.cpp#L423)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-22: mark5bfix called with framesPerSecond and startOutputFrameNumber swapped on the end-of-file path
<!-- review:issue MPIFXCORR-22 key=65be832bc563 unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/mark5bfile.cpp:429`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mark5bfile.cpp#L424-L434) in `Mark5BDataStream::dataRead` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
	if(input.eof())
	{
		// If there is some data left over, just demux that and send it out
		if(readbufferleftover > minleftoverdata)
		{
			mark5bfix(reinterpret_cast<unsigned char *>(destination), readbytes, readbuffer, readbufferleftover, startOutputFrameNumber, framespersecond, &m5bstats);
			readbufferleftover = 0;
			bufferinfo[buffersegment].validbytes = m5bstats.destUsed;

			startOutputFrameNumber = -1;
		}
```

The prototype is mark5bfix(dest, destSize, src, srcSize, framesPerSecond, startOutputFrameNumber, stats). The normal call at line 452 passes the arguments in that order, but the EOF/leftover call at line 429 passes startOutputFrameNumber first and framespersecond second. Inside mark5bfix, `startOutputFrameNumber % framesPerSecond` (mark5bfix.c:106) and `startOutputFrame*1e9/framesPerSecond` (mark5bfix.c:351) then divide by the caller's frame number. That value is often 0 (line 489 sets it modulo framespersecond), which gives SIGFPE. When it is -1 or another small number, the frame times and fill decisions for the last part of every file are garbage.

**When it goes wrong:** Any Mark5B file whose last read leaves more than minleftoverdata (20000) bytes. dataremaining then stays true, and the next call takes the input.eof() branch.

**Suggested fix:** mark5bfix(reinterpret_cast<unsigned char *>(destination), readbytes, readbuffer, readbufferleftover, framespersecond, startOutputFrameNumber, &m5bstats);

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-23: Partly valid subints are always discarded when blockspersend < 30 (last control word never checked)
<!-- review:issue MPIFXCORR-23 key=342133b6a044 unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`mpifxcorr/src/datastream.cpp:611`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/datastream.cpp#L607-L619) in `DataStream::calculateControlParams` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
    bool somegooddata = false;
    int numcontrolints = bufferinfo[atsegment].blockspersend/FLAGS_PER_INT;
    if(bufferinfo[atsegment].blockspersend%FLAGS_PER_INT > 0)
      numcontrolints++;
    for(int i=0;i<bufferinfo[atsegment].blockspersend/FLAGS_PER_INT;i++)
    {
      if(bufferinfo[atsegment].controlbuffer[bufferinfo[atsegment].numsent][3 + i] > 0)
        somegooddata = true;
    }
    if(!somegooddata) {
      bufferinfo[atsegment].controlbuffer[bufferinfo[atsegment].numsent][1] = Mode::INVALID_SUBINT;
      return 0;
    }
```

numcontrolints is computed correctly (rounded up), but the 'any good data' loop iterates only to blockspersend/FLAGS_PER_INT, which rounds down (FLAGS_PER_INT = 30). With fewer than 30 FFTs per send the loop runs zero times, somegooddata stays false, and every subint that is only partly valid is marked INVALID_SUBINT. With e.g. 45 blocks, the valid flags for blocks 30-44 are never checked. Partly valid data at scan starts, after gaps and at segment ends is lost.

**When it goes wrong:** High spectral resolution or long FFT setups (e.g. 32k+ channels, so fewer than 30 FFTs per subint), or a blockspersend that is not a multiple of 30, together with any partial data validity.

**Suggested fix:** for(int i=0;i<numcontrolints;i++)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-24: Network resync reads the catch-up bytes over the start of the realigned segment
<!-- review:issue MPIFXCORR-24 key=f5205406c5e8 unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/src/datastream.cpp:1595`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/datastream.cpp#L1592-L1604) in `DataStream::networkToMemory` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
  synccatchbytes = testForSync(bufferinfo[buffersegment].configindex, buffersegment);
  if(synccatchbytes > 0) {
    consumedbytes += synccatchbytes;
    status = readnetwork(socketnumber, ptr, synccatchbytes, &nread);
    if (status==-1) { // Error reading socket
      cerror << startl << "Datastream " << mpiid << ": Error reading socket" << endl;
      keepreading=false;
    } else if (status==0) {  // Socket closed remotely
      keepreading=false;
    } else {
      bufferinfo[buffersegment].validbytes -= (synccatchbytes - nread);
      framebytesremaining -= nread;
    }
```

Mk5DataStream::testForSync memmoves the segment left by `offset` bytes so it starts on a frame, and expects the caller to fill the last `offset` bytes. diskToMemory does that correctly at line 1931 (segment end - synccatchbytes). The network version reads synccatchbytes into `ptr`, the segment start, instead. That overwrites the newly aligned frame header and data with later stream bytes and leaves stale bytes at the end. The segment is then corrupt: the first frame is broken, and the data is out of time order.

**When it goes wrong:** TCP Mark5/VLBA/Mark4 eVLBI (Mk5DataStream with tcp) after any loss of frame sync, which makes testForSync return a non-zero offset.

**Suggested fix:** status = readnetwork(socketnumber, ptr + readbytes - synccatchbytes, synccatchbytes, &nread);

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-25: Mark5 reader thread exits holding a slot mutex after a 'recoverable' DMA timeout
<!-- review:issue MPIFXCORR-25 key=92d3a00230ad unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** concurrency
- **Where:** [`mpifxcorr/src/mark5bmark5.cpp:280`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mark5bmark5.cpp#L266-L281) in `Mark5BMark5DataStream::mark5threadfunction` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
					resetStreamstor();
				}
				else
				{
					cerror << startl << "Cannot read data from Mark5 module: position=" << readpointer << ", length=" << bytes << ", XLRErrorCode=" << xlrEC << ", error=" << errStr << endl;
					dataremaining = false;
					keepreading = false;

					double errorTime = corrstartday + (readseconds + corrstartseconds + readnanoseconds*1.0e-9)/86400.0;
					sendMark5Status(MARK5_STATE_ERROR, readpointer, errorTime, 0.0);
					++nError;
					mark5xlrfail = true;
				}

				return;
			}
```

Both the DMA-timeout branch (described as recoverable, after resetStreamstor()) and the fatal branch fall through to `return;`. The thread exits while still holding mark5threadmutex[readbufferwriteslot % lockmod], and on the DMA path without setting mark5xlrfail. The main thread's dataRead then blocks forever trying to lock that slot. The destructor's pthread_barrier_wait pair also never completes because the partner thread is gone. The VDIF-on-Mark5 reader has the same structure, and there it also skips closeStreamstor/stopWatchdog.

**When it goes wrong:** A Streamstor 'DMA Timeout' (or any other XLR read error) during Mark5 module playback.

**Suggested fix:** On DMA timeout, `continue` to retry the read instead of returning. On fatal errors, unlock the held slot mutex (and do the barrier/cleanup) before returning.

**Same pattern at:** [`mpifxcorr/src/vdifmark5.cpp:179`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/vdifmark5.cpp#L179)

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-26: 32-bit overflow in read-position correction for large time offsets
<!-- review:issue MPIFXCORR-26 key=56efe04feace unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** integer
- **Where:** [`mpifxcorr/src/nativemk5.cpp:887`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/nativemk5.cpp#L881-L892) in `NativeMk5DataStream::moduleToMemory` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
			long long origreadpointer = readpointer;
			fbytes = scanPointer->getFrameBytes();
			if(datamuxer)
			{
				fbytes *= datamuxer->getNumThreads();
			}
			readpointer -= (sec-sec2)*fbytes*scanPointer->getFramesPerSecond();
			readpointer -= (readpointer % 4);
			if(readpointer < scanPointer->getStart())
			{
				readpointer = scanPointer->getStart();
			}
```

(sec-sec2), fbytes and scanPointer->getFramesPerSecond() are all int, so the byte jump is computed in 32-bit before it is subtracted from the long long readpointer. At 1 Gbps Mark5B (10016 B x 12800 frames/s ≈ 1.28e8 B/s), any offset of 17 s or more overflows, and the read pointer jumps to a garbage position. The equivalent code at nativemk5.cpp:1081 casts each factor to long long, which shows the intent.

**When it goes wrong:** Module playback where the data time differs from the expected time by more than about 17 s (fewer at higher rates) for more than 3 consecutive reads, on the same MJD as the correlation start.

**Suggested fix:** readpointer -= static_cast<long long>(sec-sec2)*fbytes*static_cast<long long>(scanPointer->getFramesPerSecond());

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-27: Mark5B-module read buffer size computed in 32-bit int and can overflow
<!-- review:issue MPIFXCORR-27 key=533d9506d97c unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** integer
- **Where:** [`mpifxcorr/src/mark5bmark5.cpp:68`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mark5bmark5.cpp#L67-L70) in `Mark5BMark5DataStream::Mark5BMark5DataStream` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
	readbufferslots = 8;
	readbufferslotsize = (bufferfactor/numsegments)*conf->getMaxDataBytes(streamnum)*21/10;
	readbufferslotsize -= (readbufferslotsize % 8); // make it a multiple of 8 bytes
	readbuffersize = readbufferslots * readbufferslotsize;
```

(bufferfactor/numsegments)*getMaxDataBytes()*21/10 is evaluated entirely in int. The file-based versions (vdiffile.cpp:78, vdifnetwork.cpp:50) use 21LL/10LL. With the default bufferfactor/numsegments = 4, overflow happens once max data bytes per send exceeds about 25.5 MB. The signed result wraps negative, is converted to a huge unsigned readbufferslotsize, and readbuffersize is then wrong, so allocation fails or ring-buffer indexing is corrupted.

**When it goes wrong:** 2 Gbps Mark5B module playback with subints of about 0.1 s or longer (bytes per send > 25.5 MB).

**Suggested fix:** readbufferslotsize = (bufferfactor/numsegments)*conf->getMaxDataBytes(streamnum)*21LL/10LL;

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-28: Mk5DataStream TCP read ignores socket error/close status
<!-- review:issue MPIFXCORR-28 key=f5a1c4cf9302 unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`mpifxcorr/src/mk5.cpp:735`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/mk5.cpp#L730-L736) in `Mk5DataStream::readnetwork` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
int Mk5DataStream::readnetwork(int sock, char* ptr, int bytestoread, unsigned int* nread)
{
  ssize_t nr;

  if (tcp) {
    DataStream::readnetwork(sock, ptr, bytestoread, nread);
  } else { // UDP or Raw
```

In the TCP branch, the return value of DataStream::readnetwork (-1 on error, 0 on remote close) is thrown away and the function always returns 1. networkToMemory therefore never sets keepreading=false when the sender closes or errors. It keeps calling recv on a dead socket and marks every following segment as read with short or zero validbytes until the execute time runs out.

**When it goes wrong:** TCP eVLBI with a Mark5/VLBA format stream where the sender disconnects or the socket errors.

**Suggested fix:** if (tcp) { return DataStream::readnetwork(sock, ptr, bytestoread, nread); }

**Notes:** _(anyone: add what you find, with your name)_

---

### MPIFXCORR-29: Fatal diagnostics in VDIFMuxer::deinterlace use pointer arithmetic on vdif_header* and read far out of bounds
<!-- review:issue MPIFXCORR-29 key=7ab2d37d2083 unit=mpifxcorr-datastreams -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`mpifxcorr/src/datamuxer.cpp:816`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/mpifxcorr/src/datamuxer.cpp#L816-L821) in `VDIFMuxer::deinterlace` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```cpp
      cfatal << startl << "The preceding frame had frame number = " << getVDIFFrameNumber(inputptr-inputframebytes) << ", framesecond = " << getVDIFFrameSecond(inputptr+inputframebytes) << endl;
      cfatal << startl << "The following frame would have had information: frame number = " << getVDIFFrameNumber(inputptr+inputframebytes) << ", framesecond = " << getVDIFFrameSecond(inputptr+inputframebytes) << endl;
      cfatal << startl << "The following+1 frame would have had information: frame number = " << getVDIFFrameNumber(inputptr+2*inputframebytes) << ", framesecond = " << getVDIFFrameSecond(inputptr+2*inputframebytes) << endl;
      cfatal << startl << "The following+2 frame would have had information: frame number = " << getVDIFFrameNumber(inputptr+3*inputframebytes) << ", framesecond = " << getVDIFFrameSecond(inputptr+3*inputframebytes) << endl;
      cfatal << startl << "The following+3 frame would have had information: frame number = " << getVDIFFrameNumber(inputptr+4*inputframebytes) << ", framesecond = " << getVDIFFrameSecond(inputptr+4*inputframebytes) << endl;
      cfatal << startl << "The following+4 frame would have had information: frame number = " << getVDIFFrameNumber(inputptr+5*inputframebytes) << ", framesecond = " << getVDIFFrameSecond(inputptr+5*inputframebytes) << endl;
```

inputptr is a vdif_header*, so `inputptr + inputframebytes` moves forward by inputframebytes*sizeof(vdif_header) bytes (32x the intended distance), and `inputptr - inputframebytes` moves backwards by the same amount. These headers are read well outside demuxbuffer and can segfault before the fatal message and the return false. The 'preceding frame' line also prints the framesecond of the following frame (inputptr+...).

**When it goes wrong:** A muxed VDIF stream with a frame timestamped more than the buffer depth ahead of the current frame (a large time jump in the file).

**Suggested fix:** Use byte arithmetic: (vdif_header*)((char*)inputptr + k*inputframebytes), and check that it stays inside demuxbuffer.

**Notes:** _(anyone: add what you find, with your name)_

---
