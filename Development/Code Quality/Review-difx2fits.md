<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: difx2fits

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| difx2fits-main | 8 | 7,636 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |
| difx2fits-tables | 31 | 7,671 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**difx2fits-main**: difx2fits turns DiFX visibility, model, Tsys and phase-cal data into FITS-IDI tables. The main driver (difx2fits.c), the FITS writer (fits.c) and the UV, TS and PH table writers were all read in full. The riskiest code is in the text-file parsers for external Tsys and pcal files (fitsTS.c, fitsPH.c). They have an end-of-file loop bug, unchecked error codes and fixed-size buffers. The merge error path in difx2fits.c and the per-record error handling in fitsUV.c also have real defects.

Not reviewed: difx2fits.c lines 1-180 (usage text only, skimmed); difx2fits.h, fits.h and fitsUV.h (declarations only, skimmed); Library code called from these files (difxio, delay-cal and bandpass loaders, sniffer, jobmatrix) was not read; Whether D->nOutChan, specAvg and the DiFX file's channel count agree when --specavg is used was not traced

Files: `applications/difx2fits/src/difx2fits.c`, `applications/difx2fits/src/difx2fits.h`, `applications/difx2fits/src/fits.c`, `applications/difx2fits/src/fits.h`, `applications/difx2fits/src/fitsPH.c`, `applications/difx2fits/src/fitsTS.c`, `applications/difx2fits/src/fitsUV.c`, `applications/difx2fits/src/fitsUV.h`

**difx2fits-tables**: This unit holds the FITS-IDI table writers (AG, AN, CT, FL, FR, GM, GN, MC, ML, SO, SU, WR), the FITS header and history code, the sniffer (fringe-fit diagnostics), the job matrix, bandpass and delay-cal readers, and date/time helpers. The table writers mostly follow one safe pattern (fill a buffer, `testFitsBufBytes`, byte-swap, write). The real defects are in the less-exercised paths: an uninitialised ARRAY id in AN, wrong indices in the history writer, jobmatrix and sniffer, and a delay-cal formula that mixes phase into delay. The flag-reason string handling and the optional bandpass/delaycal readers are also fragile. Most of the 83 static-analysis leads were unchecked-malloc noise and were not reported.

Not reviewed: fitsGD.c (29 lines), the headers (bandpass.h, delaycal.h, jobmatrix.h, other.h, sniffer.h, snifferoptions.h, util.h) and mjd2str.c/time2str.c were only skimmed; no defects found in them; sniffer.c lines 1-40 (includes/typedefs) were not read; I did not check whether the .bandpass file written by the sniffer is meant to be read by bandpass.c, or whether another writer produces the 8-token format the reader expects

Files: `applications/difx2fits/src/bandpass.c`, `applications/difx2fits/src/bandpass.h`, `applications/difx2fits/src/delaycal.c`, `applications/difx2fits/src/delaycal.h`, `applications/difx2fits/src/fitsAG.c`, `applications/difx2fits/src/fitsAN.c`, `applications/difx2fits/src/fitsCT.c`, `applications/difx2fits/src/fitsFL.c`, `applications/difx2fits/src/fitsFR.c`, `applications/difx2fits/src/fitsGD.c`, `applications/difx2fits/src/fitsGM.c`, `applications/difx2fits/src/fitsGN.c`, `applications/difx2fits/src/fitsHeader.c`, `applications/difx2fits/src/fitsMC.c`, `applications/difx2fits/src/fitsML.c`, `applications/difx2fits/src/fitsSO.c`, `applications/difx2fits/src/fitsSU.c`, `applications/difx2fits/src/fitsWR.c`, `applications/difx2fits/src/jobmatrix.c`, `applications/difx2fits/src/jobmatrix.h`, `applications/difx2fits/src/mjd2str.c`, `applications/difx2fits/src/other.h`, `applications/difx2fits/src/sniffer.c`, `applications/difx2fits/src/sniffer.h`, `applications/difx2fits/src/snifferoptions.c`, `applications/difx2fits/src/snifferoptions.h`, `applications/difx2fits/src/textutils.c`, `applications/difx2fits/src/time2str.c`, `applications/difx2fits/src/util.c`, `applications/difx2fits/src/util.h`, `applications/difx2fits/src/ymd2mjd.c`

</details>
<!-- review:units:end -->

## Issues

### DIFX2FITS-1: PH table: TSM/pcal reader never stops at EOF and re-parses the last line
<!-- review:issue DIFX2FITS-1 key=b1489f0ecf4c unit=difx2fits-main -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/difx2fits/src/fitsPH.c:1541`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsPH.c#L1538-L1568) in `DifxInput2FitsPH` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
				if(inTSM && !nDifxTone)	/* try reading pcal file if no DiFX-supplied pulse cal is available */
				{
					rv = fgets(line, MaxLineLength, inTSM);
					if(rv)
					nLine++;
					{
						/* ignore possible comment lines */
						if(line[0] == '#')
						{
							continue;	/* to next line in file */
						}
						else 
						{
							if(FITSPH_DEBUG > 1)
							{
								printf("%s line %4d %.64s \n", __FILE__, __LINE__, line);
							}
							n = sscanf(line, "%31s", antName);
							if(n != 1 || strcmp(antName, D->antenna[antennaId].name))
							{
								continue;	/* to next line in file */	
							}
							v = parsePulseCal(line, antennaId, &sourceId, &time, &timeInt, &cableCal, pulseCalFreqAcc, pulseCalReAcc, pulseCalImAcc, pulseCalDeltaT, stateCount, pulseCalRate, refDay, D, &configId, doAll, year, opts);
							if(v < 0)
							{
								continue;	/* to next line in file */
							}
						}
					}
					doDump = 1;	/* write out every line for pcal file -- i.e., no averaging */
```

The fgets() result is tested only to bump nLine (`if(rv) nLine++;`). The following block is not guarded by rv, so at EOF the stale `line` buffer is processed again. If the last line starts with '#', belongs to another antenna, or fails parsePulseCal (for example it is outside the job's time range), the loop executes `continue` forever. fgets() keeps returning NULL, so the program hangs. If the last line is valid, it is written twice. The `if(!rv) break;` at line 1901 is only reached in that second case.

**When it goes wrong:** Antenna-specific `*.pcal`/`*.cablecal` file, or a multi-antenna `pcal` file, with no DiFX-extracted tones (nDifxTone == 0), where the final line is a comment, belongs to another antenna, or is rejected by parsePulseCal.

**Suggested fix:** Write `if(!rv) { doDump = 1; /* flush */ } else { nLine++; ...parse... }`, or `if(!rv) break;` right after fgets().

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-2: Tsys text file: negative parse codes ignored, producing junk rows with stale or uninitialised time/antenna
<!-- review:issue DIFX2FITS-2 key=0b4420c63d41 unit=difx2fits-main -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/difx2fits/src/fitsTS.c:694`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsTS.c#L688-L702) in `processTsysFile` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
			nRecBand = parseTsys(line, antName, &time, &timeInt, tSysRecBand);
			if(antennaName && strcasecmp(antennaName, antName) != 0)
			{
				/* antenna name mismatch */
				continue;
			}
			if(nRecBand == -1)
			{
				continue;
			}

			if(time > 50000.0)	/* must be an MJD */
			{
				mjd = time;
				time = mjd - (int)(D->mjdStart);
```

parseTsys returns -3..-7 for blank lines, comments ('!', '*', '/'), a `TSYS=` line and malformed lines. processTsysFile only skips -1, so the other codes carry on with stale or uninitialised `time`, `timeInt` and `antName`. A NaN-Tsys row is then written to the SYSTEM_TEMPERATURE table. In the TSM-format branch, parseTsys never sets `antName`, so the antenna match and DifxInputGetAntennaId use garbage. That branch also does `*time = p` after `%n` has overwritten p with a character count, instead of the day number. Records with fewer than one band (return 0) are written too.

**When it goes wrong:** A `tsys` or `<obs>.<ant>.tsys` file containing a blank line, an `!`/`*`/`/` comment, or TSM-format records.

**Suggested fix:** Use `if(nRecBand <= 0) continue;`. In parseTsys, copy tsmAntName to antName and keep the day number (`p = atoi(firstWord)`) separate from the %n count.

**Same pattern at:** [`applications/difx2fits/src/fitsTS.c:105`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsTS.c#L105), [`applications/difx2fits/src/fitsTS.c:110`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsTS.c#L110)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-3: Merge failure dereferences NULL and leaves a dangling Dset entry (double free)
<!-- review:issue DIFX2FITS-3 key=62c3d0305aa9 unit=difx2fits-main -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/difx2fits/src/difx2fits.c:1318`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/difx2fits.c#L1316-L1332) in `convertFits` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
			D = mergeDifxInputs(D1, D2, &opts->mergeOptions);

			if(D->nEOP < D1->nEOP || D->nEOP < D2->nEOP)
			{
				fprintf(stderr, "  Warning: merging of EOP table from file %s failed.  EOP data will be lost for entire merged job set.\n", opts->baseFile[i]);
			}

			deleteDifxInput(D1);
			deleteDifxInput(D2);
			D1 = D2 = 0;

			if(!D)
			{
				fprintf(stderr, "Merging failed on <%s>.\n", opts->baseFile[i]);

				return 0;
			}
```

`D->nEOP` is read before the `if(!D)` check, so a NULL result from mergeDifxInputs crashes. D1 and D2 are also deleted before the check. On the failure path `Dset[i]` is not cleared (that happens only at line 1341), so deleteDifxInputSet() in main() frees D2 again. In loadDifxInputSet, the result of updateDifxInput() is used without a NULL check (`Dset[i]->specAvg`). convertFits itself treats a NULL return from that function as possible (line 1366).

**When it goes wrong:** Two inputs for which areDifxInputsCompatible() passes but mergeDifxInputs() fails (for example on allocation failure or an inconsistent EOP/clock table). Separately, any input for which updateDifxInput() returns NULL.

**Suggested fix:** Check `if(!D)` immediately after merging. Set `Dset[i] = 0` before returning, and only delete D1 and D2 after a successful merge. Check the updateDifxInput() result in loadDifxInputSet.

**Same pattern at:** [`applications/difx2fits/src/difx2fits.c:1162`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/difx2fits.c#L1162)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-4: A single recoverable bad visibility record terminates reading of the whole job
<!-- review:issue DIFX2FITS-4 key=55318d74eed6 unit=difx2fits-main -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/difx2fits/src/fitsUV.c:1375`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsUV.c#L1364-L1383) in `readvisrecord / DifxInput2FitsUV` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	while(dv->changed == 0 || dv->changed == SKIPPED_RECORD)
	{
		if(!dv->first && dv->changed >= 0)
		{
			storevis(dv);
		}
		dv->changed = DifxVisNewUVData(dv, opts, DC, DCC, B);
		if(opts->verbose > 3)
		{
			printf("readvisrecord: changed is %d\n", dv->changed);
		}
		if(dv->changed == HEADER_READ_ERROR)
		{
			return -1;
		}
		if(dv->changed == SKIPPED_RECORD)
		{
			(*nSkipped_recs)++;
		}
	}
```

readvisrecord loops only while `changed` is 0 or SKIPPED_RECORD. DifxVisNewUVData also returns CONFIG_CHANGE_ERROR, BAND_ID_ERROR, POL_ID_ERROR, NFLOAT_ERROR, -8 and -9. These messages say 'skipping!' or 'Parameter problem', but they exit the loop. In DifxInput2FitsUV (line 1830) `dv->changed < 0` then deletes the DifxVis. All remaining records of that job are silently dropped, and the final summary only reports FITS MJD range and counts.

**When it goes wrong:** One autocorrelation with a polarisation not in the correlation (when --skip-extra-autocorrs is not given), or one record whose baseline or antenna index is bad. Every later record in that job is lost.

**Suggested fix:** Treat these per-record errors like SKIPPED_RECORD (count them and continue). Reserve termination for HEADER_READ_ERROR, DATA_READ_ERROR and NEXT_FILE_ERROR.

**Same pattern at:** [`applications/difx2fits/src/fitsUV.c:1830`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsUV.c#L1830)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-5: parseTsys overflows fixed buffers on long lines or large band counts
<!-- review:issue DIFX2FITS-5 key=5088afe1fc4a unit=difx2fits-main -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/fitsTS.c:152`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsTS.c#L148-L158) in `parseTsys` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		nRecBand = 0;
		for(i = 0;; ++i)
		{
			line += p;
			n = sscanf(line, "%f%n", tSys + i, &p);
			if(n != 1)
			{
				break;
			}
			++nRecBand;
		}
```

In the TSM branch, `tSys + i` is filled for as many floats as the line holds. The destination `tSysRecBand` has only 2*array_MAX_BANDS elements, and the loop has no bound. In the DiFX-style branch, `nRecBand` comes straight from the file and is also unbounded (lines 168-176). `static char tsmAntName[10]` receives `%s` with no width at line 93, which overflows for an antenna name longer than 9 characters.

**When it goes wrong:** A tsys file line with more than 2*array_MAX_BANDS values, or an nRecBand field larger than that, or a `TSYS = <long name>` line.

**Suggested fix:** Pass the array size in and stop at it (`i < max`, `nRecBand <= max`). Use `%9s` for tsmAntName.

**Same pattern at:** [`applications/difx2fits/src/fitsTS.c:93`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsTS.c#L93), [`applications/difx2fits/src/fitsTS.c:168`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsTS.c#L168)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-6: pcal tone index can run past its band slot or the arrays
<!-- review:issue DIFX2FITS-6 key=45ae49a2642a unit=difx2fits-main -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/fitsPH.c:892`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsPH.c#L890-L905) in `parseDifxPulseCal / parsePulseCal` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
					if(df->sideband == 'U')
					{
						toneIndex = IFs[i]*nTone + toneCount;
					}
					else
					{
						toneIndex = (IFs[i]+1)*nTone - toneCount - 1;	/* make LSB ascend in frequency */
					}
					pulseCalFreq[bandPol][toneIndex] = toneFreq[tone]*1.0e6;	/* MHz to Hz */
					pulseCalRe[bandPol][toneIndex] = B;
					pulseCalIm[bandPol][toneIndex] = C;
				}
			}
			++toneCount;

			if(toneCount > nTone)
```

toneIndex is `IFs[i]*nTone + toneCount` (or `(IFs[i]+1)*nTone - toneCount - 1` for LSB). The pulseCal arrays are written before the `toneCount > nTone` check, and that check only prints a warning. If a datastream yields more tones than the global nTone, USB writes spill into the next IF's slot, or past array_MAX_TONES for the last IF. LSB gives a negative index for IF 0. In parsePulseCal, `toneIndex = tone + IFs[i]*nt` uses the per-line `nt` read from the file, with no bound against nTone or array_MAX_TONES. If a line's nt exceeds the nTone derived by getNTone, the indices are wrong or out of range.

**When it goes wrong:** A pcal file whose later lines carry more tones per band than the maximum computed in the first pass (for example, changing tone selection between scans or jobs).

**Suggested fix:** Test `toneCount < nTone` (and toneIndex < nTone*nBand) before writing and skip otherwise. In parsePulseCal, check `nt <= nTone` and the resulting toneIndex against array_MAX_TONES.

**Same pattern at:** [`applications/difx2fits/src/fitsPH.c:419`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsPH.c#L419)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-7: fitsWriteString/fitsWriteComment overflow 81-byte card buffers with long values
<!-- review:issue DIFX2FITS-7 key=0939aa9e458b unit=difx2fits-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/fits.c:463`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fits.c#L458-L472) in `fitsWriteString` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	char string[81];
	char format[30];
	char card[81];
	int i;

	sprintf(string, "%-8s= '%-8s'", key, value);
	i = strlen(string);
	if(i < 30)
	{
		i = 30;
	}
	sprintf(format, "%%-30s / %%%ds", i-77);
	sprintf(card, format, string, comment);

	return fitsWriteData(pFile, 80, card);
```

`string[81]` receives `%-8s= '%-8s'` with an unbounded value. `card[81]` receives `%-8s%-72s` (fitsWriteComment) or the formatted string+comment, again with no truncation. Callers pass user-controlled text: `--primary-band` (PRIBAND), `--history` file lines (HISTORY) and D->job->calcServer. A value longer than about 68 characters overflows the stack buffer. For fitsWriteString, a string longer than 77 characters also makes the generated format width positive.

**When it goes wrong:** `--primary-band` with a value of about 70 or more characters, or a HISTORY line longer than 72 characters.

**Suggested fix:** Use snprintf with a precision, for example `%-8.8s` for the key and `%.68s` for the value, and `%-.72s` for comments.

**Same pattern at:** [`applications/difx2fits/src/fits.c:384`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fits.c#L384)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-8: --sourcelist with repeated names overflows the include-id array
<!-- review:issue DIFX2FITS-8 key=12eb89003ce6 unit=difx2fits-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/fitsUV.c:1405`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsUV.c#L1396-L1418) in `generateExcludedSourceList` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	l = (int *)calloc(D->nSource + 1, sizeof(int));

	p = includeSourceList;
	while(sscanf(p, "%31s%n", srcName, &q) == 1)
	{
		for(i = 0; i < D->nSource; ++i)
		{
			if(strcasecmp(srcName, D->source[i].name) == 0)
			{
				l[n++] = i;
				break;
			}
		}
		
		if(i == D->nSource)
		{
			fprintf(stderr, "Warning: requested source '%s' is not in any of the contributing files\n", srcName);
		}

		p += q;
	}

	l[n] = -1;	/* terminator */
```

`l` is allocated for nSource+1 ints. Each name in the list that matches adds an entry (`l[n++] = i`), and duplicates are not removed. Naming the same source more than nSource+1 times overflows the heap array. The calloc result is also unchecked.

**When it goes wrong:** `--sourcelist 0552+398,0552+398,...` with more repeats than nSource.

**Suggested fix:** Stop when `n >= D->nSource`, or skip ids already in the list. Check the calloc result.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-9: Output file name copied into too-small fixed buffers
<!-- review:issue DIFX2FITS-9 key=1846efc00dd8 unit=difx2fits-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/fitsUV.c:1626`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsUV.c#L1626-L1635) in `DifxInput2FitsUV` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	strcpy(fileBase, out->filename);
	l = strlen(fileBase);
	for(i = l-1; i > 0; --i)
	{
		if(fileBase[i] == '.')
		{
			fileBase[i] = 0;
			break;
		}
	}
```

`strcpy(fileBase, out->filename)` copies a name of up to 255 characters (fitsPrivate.filename[256]) into `char fileBase[200]`. In convertFits, the user-supplied FITS name is copied with strcpy/sprintf (`%s_setup%d`) into outFitsName[DIFXIO_FILENAME_LENGTH] without a length check.

**When it goes wrong:** An output FITS path of 200 or more characters, for example a deep absolute path.

**Suggested fix:** Use snprintf(fileBase, sizeof fileBase, ...) and snprintf for outFitsName, and reject names that do not fit.

**Same pattern at:** [`applications/difx2fits/src/difx2fits.c:1455`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/difx2fits.c#L1455), [`applications/difx2fits/src/difx2fits.c:1460`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/difx2fits.c#L1460)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-10: Antenna-based polarisation lookup returns 3 instead of the error code when nothing matches
<!-- review:issue DIFX2FITS-10 key=36d66988f27e unit=difx2fits-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/difx2fits/src/fitsUV.c:628`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsUV.c#L625-L664) in `getPolProdId` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		ind_1st = 0;
		ind_2nd = 0;
		p = -2; /* intialize with the error code */
		for(p = 0; p < 3; ++p)
		{
			if(polPair[0] == pol1st[p])
			{
				ind_1st = 1;
			}
			if(polPair[1] == pol1st[p])
			{
				ind_2nd = 1;
			}
			if(polPair[0] == pol2nd[p])
			{
				ind_1st = 2;
			}
			if(polPair[1] == pol2nd[p])
			{
				ind_2nd = 2;
			}
		}
		if(ind_1st == 1 && ind_2nd == 1)
		{
			p = 0;
		}
		if(ind_1st == 2 && ind_2nd == 2)
		{
			p = 1;
		}
```

`p` is set to -2 as the error code, but the `for(p = 0; p < 3; ++p)` loop reuses it and leaves it at 3. If neither polarisation character matches (ind_1st or ind_2nd stay 0), the function returns 3, a valid cross-hand index, instead of an error. The record is then stored in the wrong polarisation slot instead of being rejected by the polId range check.

**When it goes wrong:** --antpol with a polPair containing a character other than R/L/X/Y/H/V.

**Suggested fix:** Use a separate loop variable, and keep `p = -2` until one of the four valid combinations is matched.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-11: writeDifxHistory indexes fileStart[] with the file index instead of the job index
<!-- review:issue DIFX2FITS-11 key=922874b8ee09 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/difx2fits/src/fitsHeader.c:117`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsHeader.c#L111-L120) in `writeDifxHistory` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		for(f = 0; f < globs[j].gl_pathc; ++f)
		{
			int p;

			for(p = 0; p < j; ++p)
			{
				if(isFileInGlob(globs[j].gl_pathv[f] + fileStart[f], fileStart[p], globs+p))
				{
					break;
				}
```

The inner loop variable `f` is the index of a .history file within job j's glob. It is used as `fileStart[f]`, but `fileStart` has one entry per job (`D->nJob`). The offset should be `fileStart[j]`. If a job has more history files than there are jobs, this reads past the end of the heap array. Otherwise the wrong job's prefix length is used, so the duplicate-name detection compares wrong strings. Duplicate history files are then written, or distinct ones are dropped.

**When it goes wrong:** Several jobs (e.g. 2) where one .difx directory contains more *.history files than nJob, or output directory names of different lengths.

**Suggested fix:** Use `globs[j].gl_pathv[f] + fileStart[j]`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-12: AN table writes an uninitialised ARRAY id when --antpol is used
<!-- review:issue DIFX2FITS-12 key=37e601bd4cd1 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/difx2fits/src/fitsAN.c:107`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsAN.c#L105-L123) in `DifxInput2FitsAN` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
        if(opts->antpol == 0)
	{
		arrayId1 = 1;
		switch(D->polPair[0])
		{
		case 'R':
		case 'L':
			polTypeA = 'R';
			polTypeB = 'L';
			break;
		case 'X':
		case 'Y':
			polTypeA = 'X';
			polTypeB = 'Y';
			break;
		default:
			printf("Warning: fitsAN: Cannot process polarization '%c'. Please use optiom --antpol.\n", D->polPair[0]);
		}
        }
```

`arrayId1` is only assigned inside `if(opts->antpol == 0)`. When antpol is set, the variable is never initialised, yet it is written into every ANTENNA row at line 203. The ARRAY column therefore holds stack garbage, and AIPS/CASA may not match the rows to the other tables.

**When it goes wrong:** Running difx2fits with the antpol option enabled.

**Suggested fix:** Set `arrayId1 = 1;` unconditionally before the `if(opts->antpol == 0)` block.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-13: feedJobMatrix bounds check lets antenna index == nAntenna through (heap overflow)
<!-- review:issue DIFX2FITS-13 key=a8f8bdb02bf7 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`applications/difx2fits/src/jobmatrix.c:237`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/jobmatrix.c#L236-L247) in `feedJobMatrix` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	a = data->baseline/256 - 1;
	if(a < 0 || a > jm->nAntenna)
	{
		return -1;
	}
	mjd = (int)(data->jd - 2400000.0) + data->utc;
	t = (mjd - jm->mjdStart)*86400.0/jm->deltaT;
	if(t < 0 || t >= jm->nTime)
	{
		return -1;
	}
	jm->matrix[t][a] = jobId;
```

The check is `a > jm->nAntenna`, but each matrix row has exactly `nAntenna` entries, so the valid range is 0..nAntenna-1. A baseline with antenna number nAntenna+1 gives `a == nAntenna` and `jm->matrix[t][a] = jobId` writes one int past the row. The same check also lets the second antenna of a baseline through unchecked.

**When it goes wrong:** A UV record whose baseline high byte exceeds D->nAntenna by exactly one (e.g. a mismatched .input/.difx or a corrupted record).

**Suggested fix:** Use `a >= jm->nAntenna`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-14: Sniffer reads D->config[-1] on the first config change
<!-- review:issue DIFX2FITS-14 key=e851fd0f61d3 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`applications/difx2fits/src/sniffer.c:1577`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/sniffer.c#L1571-L1584) in `feedSnifferFITS` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	if(configId != S->configId)
	{
		int i;
		int bbc;
		int writeNewConfig;

		if(S->configId == 0 || S->D->config[configId].freqSetId != S->D->config[S->configId].freqSetId)
		{
			writeNewConfig = 1;
		}
		else
		{
			writeNewConfig = 0;
		}
```

`S->configId` is initialised to -1 in `newSniffer`. On the first record, `S->configId == 0` is false, so the code evaluates `S->D->config[S->configId].freqSetId` with index -1. That reads before the start of the config array. The result is undefined, and `writeNewConfig` (which controls the first channel-list entry written to the .channels file) is decided by garbage. The test should be `< 0`. As written, a first config with id 0 is also treated as a changed setup whenever it is re-entered.

**When it goes wrong:** Any run with the sniffer enabled; it happens on the first sniffed record.

**Suggested fix:** `if(S->configId < 0 || D->config[configId].freqSetId != D->config[S->configId].freqSetId)`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-15: applyDelayCal mixes phase into delay and uses the wrong antenna index
<!-- review:issue DIFX2FITS-15 key=d2f1ebae3998 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/difx2fits/src/delaycal.c:272`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/delaycal.c#L272-L273) in `applyDelayCal` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	d1 = dc->data[dcc->index0].delay[antId1][bbc1]*dcc->weight0 + dc->data[dcc->index1].phase[antId1][bbc1]*dcc->weight1;
	d2 = dc->data[dcc->index0].delay[antId2][bbc2]*dcc->weight0 + dc->data[dcc->index1].phase[antId1][bbc2]*dcc->weight1;
```

The interpolated delay for slot index1 is taken from `.phase[...]` (radians) instead of `.delay[...]`. The phase is added to the delay weighted by `weight1`, which gives a wrong result. In d2 the index1 term also uses `antId1` instead of `antId2`. The fringe-rotation phasor applied to the spectrum is therefore wrong, and silently so.

**When it goes wrong:** Any use of the delay-cal option with a delay-cal file that has a non-zero phase or more than one slot.

**Suggested fix:** d1 = delay[idx0][antId1][bbc1]*w0 + delay[idx1][antId1][bbc1]*w1; d2 = same using antId2 and bbc2.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-16: GATEMODL writer indexes D->config[-1] for scans without a config
<!-- review:issue DIFX2FITS-16 key=5e9ccae8e7a6 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/fitsGM.c:207`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsGM.c#L205-L213) in `DifxInput2FitsGM` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		for(scanId = 0; scanId < D->nScan; ++scanId)
		{
			configId = D->scan[scanId].configId;
			config = D->config + configId;
			if(config->pulsarId == psr)
			{
				break;
			}
		}
```

In the loop that looks for a scan belonging to pulsar `psr`, `configId = D->scan[scanId].configId` is used as an index without checking for the -1 value that marks unused scans. `fitsMC.c:146` and `fitsML.c:168` both skip such scans. `D->config + (-1)` is read for `config->pulsarId`, giving garbage that can falsely match `psr`. After the loop, `config->freqSetId` may then come from a bogus structure.

**When it goes wrong:** A pulsar-containing job that has a scan with configId < 0 (e.g. a scan with no antennas or an excluded scan) before the pulsar scan.

**Suggested fix:** `if(configId < 0) continue;` before computing `config`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-17: loadDelayCal: second pass starts with stale lastMJD, so a single-slot file writes data[-1]
<!-- review:issue DIFX2FITS-17 key=a97f7f0d4045 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/delaycal.c:114`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/delaycal.c#L93-L119) in `loadDelayCal` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	rewind(in);
	slot = -1;
	while(1)
	{
		char *rv;
		int p, b;
		char *l;

		rv = fgets(line, 1023, in);
		if(!rv)
		{
			break;
		}
		if(line[0] == '#')
		{
			continue;
		}
		n = sscanf(line, "%d%lf%d%s%d%s%d%n", &day, &hour, &srcId, src, &antId, ant, &nbbc, &p);
		if(n == 7)
		{
			mjd = day + hour/24.0;
			if(mjd != lastMJD)
			{
				lastMJD = mjd;
				++slot;
				dc->data[slot].mjd = mjd;
			}
```

`lastMJD` is not reset after the first counting pass. It holds the last slot's MJD when the second pass starts. If the file contains only one time slot, the first row has `mjd == lastMJD`, so `slot` stays -1. `dc->data[slot].delay[...]` is then written at `data[-1]`. The file is also not checked for a row appearing before any slot is opened. Separately, `nBBC` taken from the max over rows must be >= the `b` loop bound, which holds only because `b < nbbc` for the same row.

**When it goes wrong:** A delay-cal file with a single epoch.

**Suggested fix:** Set `lastMJD = 0;` after `rewind(in)` (and guard `slot >= 0`).

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-18: copyQuotedString leaves reason unterminated, so the 'observing system idle' test can never match
<!-- review:issue DIFX2FITS-18 key=efc10e4bfa29 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/difx2fits/src/textutils.c:41`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/textutils.c#L25-L47) in `copyQuotedString` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	while(*src != '\'')
	{
		*dest = *src;
		dest++;
		i++;
		if(i > n)
		{
			return;
		}
		if(*src == 0)
		{
			*dest = 0;
			return;
		}
		src++;
	}
	*dest = 0;
	for(; i < n; ++i)
	{
		*dest = ' ';
		dest++;
	}
}
```

After copying the text, the function writes the NUL at `*dest` and then overwrites it with spaces while padding to n characters, so the result has no terminator and is space-padded to 40 characters. For text longer than n, it returns after writing n+1 characters with no NUL. `fitsFL.c:232` then does `strcmp(FL->reason, "observing system idle")`. That comparison reads the unterminated, space-padded buffer, so it never matches. The 'flag the remainder of the observation' behaviour is dead, and the strcmp can read stale bytes beyond the 40 characters.

**When it goes wrong:** A flag file line with reason 'observing system idle' (the quoted reason is shorter than 40 characters).

**Suggested fix:** NUL-terminate after padding, and make `strcmp` in fitsFL.c use `strncmp(FL->reason, "observing system idle", 21)`.

**Same pattern at:** [`applications/difx2fits/src/fitsFL.c:232`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/fitsFL.c#L232)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-19: Sniffer crashes if the log file cannot be created
<!-- review:issue DIFX2FITS-19 key=0556ee5e4560 unit=difx2fits-tables -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`applications/difx2fits/src/sniffer.c:278`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/sniffer.c#L277-L279) in `newSniffer` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	log = fopen(filename, "w");
	fprintDifxInputSummary(log, D);
	fclose(log);
```

The result of `fopen(filename, "w")` is passed unchecked to `fprintDifxInputSummary` and `fclose`. If the output directory is not writable, this dereferences a NULL FILE pointer. Every other `fopen` in the function is checked. The same applies to the optional `/tmp/firstDelay.txt` diagnostic at line 1055.

**When it goes wrong:** Output directory not writable or log file name invalid.

**Suggested fix:** `if(!log) { fprintf(stderr, ...); return 0; }`

**Same pattern at:** [`applications/difx2fits/src/sniffer.c:1055`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/sniffer.c#L1055)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFX2FITS-20: loadBandpass writes through data[-1] and past gain[] on malformed files
<!-- review:issue DIFX2FITS-20 key=75407fe247fa unit=difx2fits-tables -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/difx2fits/src/bandpass.c:105`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/bandpass.c#L99-L107) in `loadBandpass` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		else if(sscanf(str, "%s%s", type, obsCode) == 2 && strcmp(type, "obscode:") == 0)
		{
			snprintf_warn(B->obsCode, DIFXIO_OBSCODE_LENGTH, "%s", obsCode);
		}
		else if(sscanf(str, "%lf%lf%lf", &f, &x, &y) == 3)
		{
			B->data[index].gain[c] = 1.0 / (x + 1.0I*y);
			++c;
		}
```

A data row (three numbers) before the first 'Bandpass' header gives `index == -1`, so `B->data[-1].gain[c]` is dereferenced. A header with more data rows than its `nChan` makes `c` run past the `gain` array. Neither case is checked. In addition, `fopen` and `calloc` results are used without checks, and `sscanf("%s")` into 128-byte buffers has no width limit. The reader's header format (`Bandpass antNum ant IF nChan freq bw pol`, 8 tokens) also differs from what `sniffer.c:585` writes (`Bandpass a1 a2 name1 name2 bbc nChan freq bw pol`), so files produced by the sniffer may not parse at all.

**When it goes wrong:** A bandpass file with stray numeric lines, extra rows, or the sniffer-produced header format.

**Suggested fix:** Guard with `index >= 0 && c < B->data[index].nChan`; reconcile the header format between writer and reader.

**Same pattern at:** [`applications/difx2fits/src/sniffer.c:585`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/difx2fits/src/sniffer.c#L585)

**Notes:** _(anyone: add what you find, with your name)_

---
