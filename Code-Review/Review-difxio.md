<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: difxio

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| difxio-input | 6 | 8,008 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-opus-5-5 | 10 |
| difxio-objects | 38 | 11,623 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-opus-5-5 | 10 |
| difxio-utils | 8 | 3,643 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**difxio-input**: This unit parses .input, .calc, .im, .flag and the pulsar and phased-array config files into DifxInput, derives frequency sets, merges DifxInputs and writes the config table back out. The table-driven parsing is mostly sound, but optional or missing keys are often dereferenced through DifxParametersvalue() without a check. Several values are converted with the wrong type or index. The writer and the defaults for phased-array configs are wrong, so phased-array .input files do not round-trip. Most of the risk is in metadata correctness (proper motion, shelf, phased array) and in NULL/out-of-bounds access when inputs are older or unusual.

Not reviewed: difx_input.h was only grepped for the struct fields and sizes needed (clockcoeff, pm*, EOP types, MAX_MODEL_ORDER); it was not read line by line; The DifxInputSimFXCORR (deprecated) and print/summary helpers in difx_input.c were skimmed only

Files: `libraries/difxio/difxio/difx_config.c`, `libraries/difxio/difxio/difx_input.c`, `libraries/difxio/difxio/difx_input.h`, `libraries/difxio/difxio/difx_input_merge.c`, `libraries/difxio/difxio/parsedifx.c`, `libraries/difxio/difxio/parsedifx.h`

**difxio-objects**: This unit holds the difxio object code: allocate, copy, merge, simplify and write for antennas, baselines, datastreams, freqs, scans, sources, spacecraft, pulsars and EOPs, plus the Tcal, polyco and TLE loaders, the antenna DB and the .difx visibility record parser. The simple object code is mostly sound. The risk is in two places. First, the hand-written move/copy/simplify routines, used by vex2difx and job merging, skip struct fields (baseline nFreq, the datastream pcal divisor and base) or compute remaps from the wrong index. Second, the text-file loaders (Tcal, polyco, TLE) use unbounded %s reads and fixed-size arrays. There are also two unit mix-ups (MHz vs GHz, km vs m) that silently give wrong metadata.

Not reviewed: antenna_db.c lines 100-280 (the static antenna coordinate table and lat2str): skimmed only; difx_spacecraft.c lines 170-370 (SPICE/BSP ephemeris evaluation): skimmed only; Headers difx_radioastron.h, difxio_macros.h, difx_options.h, difx_calculator.h, difx_tcal.h: skimmed for definitions only

Files: `libraries/difxio/difxio/antenna_db.c`, `libraries/difxio/difxio/antenna_db.h`, `libraries/difxio/difxio/difx_antenna.c`, `libraries/difxio/difxio/difx_baseline.c`, `libraries/difxio/difxio/difx_calculator.c`, `libraries/difxio/difxio/difx_calculator.h`, `libraries/difxio/difxio/difx_datastream.c`, `libraries/difxio/difxio/difx_eop.c`, `libraries/difxio/difxio/difx_flag.c`, `libraries/difxio/difxio/difx_freq.c`, `libraries/difxio/difxio/difx_freqset.c`, `libraries/difxio/difxio/difx_if.c`, `libraries/difxio/difxio/difx_job.c`, `libraries/difxio/difxio/difx_options.c`, `libraries/difxio/difxio/difx_options.h`, `libraries/difxio/difxio/difx_outputbands.c`, `libraries/difxio/difxio/difx_phasedarray.c`, `libraries/difxio/difxio/difx_poly_model.c`, `libraries/difxio/difxio/difx_polyco.c`, `libraries/difxio/difxio/difx_pulsar.c`, `libraries/difxio/difxio/difx_radioastron.h`, `libraries/difxio/difxio/difx_rule.c`, `libraries/difxio/difxio/difx_scan.c`, `libraries/difxio/difxio/difx_source.c`, `libraries/difxio/difxio/difx_spacecraft.c`, `libraries/difxio/difxio/difx_tcal.c`, `libraries/difxio/difxio/difx_tcal.h`, `libraries/difxio/difxio/difx_threads.c`, `libraries/difxio/difxio/difx_write.c`, `libraries/difxio/difxio/difx_write.h`, `libraries/difxio/difxio/difx_write_calc.c`, `libraries/difxio/difxio/difx_write_im.c`, `libraries/difxio/difxio/difx_write_input.c`, `libraries/difxio/difxio/difx_write_pulsar.c`, `libraries/difxio/difxio/difxio_macros.h`, `libraries/difxio/difxio/parsevis.c`, `libraries/difxio/difxio/parsevis.h`, `libraries/difxio/difxio/remap.c`

**difxio-utils**: Command-line utilities built on difxio: visibility averaging (avgDiFX), delay tabulation, pulsar flagging, polynomial reduction, derivative generation via calc, and small list/total tools. Most are one-off tools, but several have real defects. avgDiFX never compares the two headers, tabulatedelays picks the wrong polynomial and prints wrong column headers, and psrflag overruns its FFT array and likely overflows the stack. computetotals has an overflowable sscanf buffer.

Not reviewed: Library functions called from these tools (difxio, difx_calculator) were not reviewed; only their use here.

Files: `libraries/difxio/utils/avgDiFX.c`, `libraries/difxio/utils/calcderiv.c`, `libraries/difxio/utils/computetotals.c`, `libraries/difxio/utils/difxcalculator.c`, `libraries/difxio/utils/difxfilelist.c`, `libraries/difxio/utils/psrflag.c`, `libraries/difxio/utils/reducepoly.c`, `libraries/difxio/utils/tabulatedelays.c`

</details>
<!-- review:units:end -->

## Issues

### DIFXIO-1: writeDifxConfigArray writes misspelled key 'PHASED ARRAY CONNFIG FILE'
<!-- review:issue DIFXIO-1 key=2ca21335dfa8 unit=difxio-input -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** format
- **Where:** [`libraries/difxio/difxio/difx_config.c:611`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_config.c#L608-L612) in `writeDifxConfigArray` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		if(config->phasedArrayId >= 0 && phasedarray)
		{
			writeDifxLine(out, "PHASED ARRAY", "TRUE");
			writeDifxLine(out, "PHASED ARRAY CONNFIG FILE", phasedarray[config->phasedArrayId].fileName);
		}
```

The writer emits 'PHASED ARRAY CONNFIG FILE'. Both readers expect 'PHASED ARRAY CONFIG FILE': difxio at libraries/difxio/difxio/difx_input.c:1205 and mpifxcorr at mpifxcorr/src/configuration.cpp:1379, where getinputline does an exact prefix compare. Any .input written through difxio with phased array enabled is therefore unreadable. difxio fails with 'PHASED ARRAY CONFIG FILE expected', and mpifxcorr logs an error and gets an empty phased-array config filename. static-analysis/typos.toml:18 whitelists the misspelling as a keyword, but no reader uses that spelling.

**When it goes wrong:** vex2difx or any difxio writer producing a .input for a correlator setup with phasedArrayConfigFile set.

**Suggested fix:** writeDifxLine(out, "PHASED ARRAY CONFIG FILE", phasedarray[config->phasedArrayId].fileName); and remove the typos.toml exception.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-2: DifxConfig.phasedArrayId defaults to 0 instead of -1, so every config is written as a phased-array config
<!-- review:issue DIFXIO-2 key=cc29df85949c unit=difxio-input -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/difxio/difx_config.c:34`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_config.c#L31-L40) in `newDifxConfigArray` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	dc = (DifxConfig *)calloc(nConfig, sizeof(DifxConfig));
	for(configId = 0; configId < nConfig; ++configId)
	{
		dc[configId].doPolar = -1;
		dc[configId].pulsarId = -1;
		dc[configId].strideLength = 16;
		dc[configId].xmacLength = 32;
		dc[configId].numBufferedFFTs = 1;
		dc[configId].fringeRotOrder = 1;
	}
```

The header documents phasedArrayId as '-1 if not phased array mode' (difx_input.h:392). newDifxConfigArray uses calloc and sets pulsarId=-1 but never sets phasedArrayId, so it stays 0. vex2difx (vex2difx.cpp:2368) and the .input parser (difx_input.c:1212) only assign it when phased array is enabled. When D->phasedarray is non-NULL, writeDifxConfigArray (difx_config.c:608) therefore writes 'PHASED ARRAY TRUE' with phased array 0's file for every config. copyDifxConfig also never copies phasedArrayId, so merged configs lose the value.

**When it goes wrong:** A job with two or more configurations where only one setup uses a phased-array config file: the other configs are also written as phased-array.

**Suggested fix:** Add dc[configId].phasedArrayId = -1; in newDifxConfigArray and copy phasedArrayId (with remap) in copyDifxConfig.

**Same pattern at:** [`libraries/difxio/difxio/difx_config.c:359`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_config.c#L359)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-3: populateIM crashes on strcmp(NULL) when ABERRATION CORR is absent
<!-- review:issue DIFXIO-3 key=ae7dee19d187 unit=difxio-input -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/difxio/difxio/difx_input.c:2961`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L2954-L2965) in `populateIM` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	r = DifxParametersfind(mp, 0, "ABERRATION CORR");
	if(r < 0)
	{
		fprintf(stderr, "Warning: populateIM: Assuming aberration not corrected\n");
	}
	for(ac = 0; ac < NumAberCorrOptions; ++ac)
	{
		if(strcmp(aberCorrStrings[ac], DifxParametersvalue(mp, r)) == 0)
		{
			D->job->aberCorr = ac;
		}
	}
```

When the key is missing, the code prints 'Assuming aberration not corrected' but carries on. It then calls strcmp(aberCorrStrings[ac], DifxParametersvalue(mp, -1)). DifxParametersvalue returns NULL for row -1, so strcmp dereferences NULL and the program segfaults instead of using the documented default.

**When it goes wrong:** Loading a job whose .im file lacks the 'ABERRATION CORR' line, for example from an older or third-party calc generator.

**Suggested fix:** Wrap the loop in if(r >= 0) { ... } so the default aberCorr is kept when the key is missing.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-4: Proper motion, parallax and PM epoch parsed with atoi, so they are truncated to integers
<!-- review:issue DIFXIO-4 key=8db1b8f994dc unit=difxio-input -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** units
- **Where:** [`libraries/difxio/difxio/difx_input.c:2419`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L2416-L2426) in `populateCalc` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		row = DifxParametersfind1(cp, 0, "SOURCE %d PM RA (ARCSEC/YR)", i);
		if(row > 0)
		{
			D->source[i].pmRA = atoi(DifxParametersvalue(cp, row));
			row = DifxParametersfind1(cp, row, "SOURCE %d PM DEC (ARCSEC/YR)", i);
			D->source[i].pmDec = atoi(DifxParametersvalue(cp, row));
			row = DifxParametersfind1(cp, row, "SOURCE %d PARALLAX (ARCSEC)", i);
			D->source[i].parallax = atoi(DifxParametersvalue(cp, row));
			row = DifxParametersfind1(cp, row, "SOURCE %d PM EPOCH (MJD)", i);
			D->source[i].pmEpoch = atoi(DifxParametersvalue(cp, row));
		}
```

pmRA and pmDec (arcsec/yr), parallax (arcsec) and pmEpoch (MJD) are doubles (difx_input.h:514-517) but are read with atoi. Real proper motions and parallaxes are well under 1 arcsec, so they become 0, and fractional epochs are truncated. calcif2 passes source->pmRA into the delay model (utilities/calcif2/src/difxcalc.c:456), so the proper-motion correction is silently lost. The follow-up DifxParametersfind1 results are also not checked, so a missing PM DEC, PARALLAX or EPOCH line dereferences NULL.

**When it goes wrong:** .calc file containing 'SOURCE n PM RA (ARCSEC/YR): 0.0123' and the related lines.

**Suggested fix:** Use atof() for all four fields, and check row >= 0 before each DifxParametersvalue().

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-5: Data table is read for nAntenna entries instead of nDatastream
<!-- review:issue DIFXIO-5 key=023a0c7ca5f5 unit=difxio-input -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/difxio/difx_input.c:1927`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L1926-L1938) in `parseDifxInputDataTable` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	r = 1;
	for(j = 0; j < D->nAntenna; ++j)
	{
		DifxDatastream *ds;
		int N;
		
		ds = D->datastream + j;
		r = DifxParametersfind1(ip, r, "D/STREAM %d FILES", j);
		if(r < 0)
		{
			fprintf(stderr, "D/STREAM %d FILES not found\n", j);

			return 0;
```

The .input DATA TABLE has one 'D/STREAM %d FILES' entry per datastream, and the loop indexes D->datastream + j, but it is bounded by D->nAntenna. With more datastreams than antennas (several datastreams per antenna, which DiFX supports), file lists for the last datastreams are never loaded and ds->file stays empty. If nAntenna exceeded nDatastream, the loop would index past D->datastream.

**When it goes wrong:** A job where at least one antenna has two datastreams (for example two VDIF/Mark5B streams), so nDatastream > nAntenna.

**Suggested fix:** for(j = 0; j < D->nDatastream; ++j)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-6: REC BAND POL value dereferenced before the not-found check
<!-- review:issue DIFXIO-6 key=d7a4d71be432 unit=difxio-input -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/difxio/difxio/difx_input.c:1714`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L1713-L1734) in `parseDifxInputDatastreamTable` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
			r = DifxParametersfind1(ip, r+1, "REC BAND %d POL", i);
			pol = DifxParametersvalue(ip, r)[0];

			if(D->datastream[e].pol[0] == ' ')
			{
				D->datastream[e].pol[0] = pol; 
			} 
			else if(D->datastream[e].pol[0] != pol)
			{
				if(D->datastream[e].pol[1] == ' ')
				{
					D->datastream[e].pol[1] = pol;
				}
			}
			D->antenna[D->datastream[e].antennaId].pol[0] = D->datastream[e].pol[0];
			D->antenna[D->datastream[e].antennaId].pol[1] = D->datastream[e].pol[1];
			if(r < 0)
			{
				fprintf(stderr, "Warning: parseDifxInputDatastreamTable: REC BAND %d POL not found\n", i);

				continue;
			}
```

nRecBand is the larger of the sum of NUM REC POLS and the counted REC BAND rows. When fewer REC BAND n POL rows exist than the NUM REC POLS sum, DifxParametersfind1 returns -1. Line 1714 then does DifxParametersvalue(ip, -1)[0], a NULL dereference, before the r < 0 check at line 1729 that was meant to make this a warning. The zoom-band loop checks first (line 1790).

**When it goes wrong:** A hand-edited or truncated .input where NUM REC POLS totals more than the number of REC BAND entries.

**Suggested fix:** Move the if(r < 0) { warn; continue; } check right after the DifxParametersfind1 call at line 1713.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-7: No bound check on clock polynomial order or .im POLYNOMIAL ORDER before filling fixed arrays of MAX_MODEL_ORDER+1
<!-- review:issue DIFXIO-7 key=4addc71e3ff0 unit=difxio-input -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_input.c:1494`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L1488-L1495) in `parseDifxInputTelescopeTable` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		D->antenna[a].clockrefmjd = atof(DifxParametersvalue(ip, rows[1]));
		D->antenna[a].clockorder  = atoi(DifxParametersvalue(ip, rows[2]));
		r = rows[2];
		for(i = 0; i < D->antenna[a].clockorder+1; ++i)
		{
			r = DifxParametersfind2(ip, r, "CLOCK COEFF %d/%d", a, i);
			D->antenna[a].clockcoeff[i] = atof(DifxParametersvalue(ip, r));
		}
```

clockorder comes straight from the file, and the loop writes clockcoeff[0..clockorder] into a double[MAX_MODEL_ORDER+1] (6 elements, difx_input.h:493). populateIM does the same with the .im POLYNOMIAL ORDER: parsePoly1 writes order+1 doubles into delay[], u[], v[] and the other fixed arrays (line 3087 onwards). An order above 5 corrupts the neighbouring struct fields or heap. At line 1493 the result r is also not checked, so a missing CLOCK COEFF line is a NULL dereference.

**When it goes wrong:** CLOCK POLY ORDER > 5 in the .input, or POLYNOMIAL ORDER > 5 in the .im (for example from a different model generator).

**Suggested fix:** Reject or clamp: if(order < 0 || order > MAX_MODEL_ORDER) { error; return 0; } in both places, and check r >= 0 at line 1493.

**Same pattern at:** [`libraries/difxio/difxio/difx_input.c:2940`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L2940), [`libraries/difxio/difxio/difx_input.c:3087`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L3087)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-8: DifxInputSortAntennas indexes old2new past its end when scan->nAntenna > D->nAntenna
<!-- review:issue DIFXIO-8 key=b8f105bddcc6 unit=difxio-input -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_input.c:4432`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L4425-L4445) in `DifxInputSortAntennas` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
			p2 = (DifxPolyModel ***)calloc(D->nAntenna*(D->scan[scanId].nPhaseCentres+1), sizeof(DifxPolyModel *));
			for(antennaId = 0; antennaId < D->scan[scanId].nAntenna; ++antennaId)
			{
				if(D->scan[scanId].im[antennaId])
				{
					int antennaId2;

					antennaId2 = old2new[antennaId];
					if(antennaId2 < 0 || antennaId2 >= D->nAntenna)
					{
						fprintf(stderr, "Developer error: DifxInputSortAntennas: old2new[%d] = %d; nAnt = %d\n", antennaId, antennaId2, D->scan[scanId].nAntenna);

						continue;
					}

					p2[antennaId2] = D->scan[scanId].im[antennaId];
				}
			}

			free(D->scan[scanId].im);
			D->scan[scanId].im = p2;
```

scan->nAntenna is set to nTel from the .calc (line 2485), and populateCalc allows nTel >= D->nAntenna. newDifxPolyModelArray allocates a non-NULL im[a] for every one of the nTel entries. old2new holds only D->nAntenna+1 ints, so old2new[antennaId] for antennaId > D->nAntenna reads out of bounds. If the value read happens to be in range, it overwrites another antenna's model pointer in p2, giving a wrong delay model and a leak. The model arrays that are not carried over are leaked as well.

**When it goes wrong:** A .calc with more TELESCOPE entries than the .input TELESCOPE table, followed by antenna sorting (difx2fits).

**Suggested fix:** Loop antennaId only up to min(scan->nAntenna, D->nAntenna) and free the extra columns, or size scan->im from D->nAntenna in populateIM.

**Same pattern at:** [`libraries/difxio/difxio/difx_input.c:4454`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L4454), [`libraries/difxio/difxio/difx_input.c:4482`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L4482)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-9: Shelf lookup uses antenna index 'a' instead of .calc telescope index 'i'
<!-- review:issue DIFXIO-9 key=b1e7e5bea7fa unit=difxio-input -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxio/difxio/difx_input.c:2368`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L2347-L2371) in `populateCalc` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		a = DifxInputGetAntennaId(D, DifxParametersvalue(cp, rows[0]));
		if(a < 0)
		{
			fprintf(stderr, "populateCalc: skipping telescope table entry %d\n", i);
			continue;
		}
		++nFound;
		D->antenna[a].mount = stringToMountType(DifxParametersvalue(cp, rows[1]));
		if(D->antenna[a].mount >= AntennaMountOther)
		{
			fprintf(stderr, "Warning: populateCalc: unknown antenna mount type encountered for telescope table entry %d: %s.  Changing to AZEL.\n", i, DifxParametersvalue(cp, rows[1]));
		}
		D->antenna[a].offset[0]= atof(DifxParametersvalue(cp, rows[2]));

#warning "FIXME: In the future add other two axes of axis offset"
		D->antenna[a].offset[1]= 0.0;
		D->antenna[a].offset[2]= 0.0;

		D->antenna[a].X        = atof(DifxParametersvalue(cp, rows[3]));
		D->antenna[a].Y        = atof(DifxParametersvalue(cp, rows[4]));
		D->antenna[a].Z        = atof(DifxParametersvalue(cp, rows[5]));
		row = DifxParametersfind1(cp, 0, "TELESCOPE %d SHELF", a);
		if(row > 0)
		{
			v = snprintf(D->antenna[a].shelf, DIFXIO_SHELF_LENGTH, "%s", DifxParametersvalue(cp, row));
```

In the .calc file, 'TELESCOPE %d SHELF' is numbered by the calc telescope index, the same i used for NAME, MOUNT and X/Y/Z (written at difx_antenna.c:474). The code instead searches with 'a', the matching DifxInput antenna index. When the .calc and .input telescope orders differ, or the .calc has extra telescopes, each antenna is given another station's shelf.

**When it goes wrong:** .calc whose telescope ordering differs from the .input TELESCOPE table, or which has extra telescopes.

**Suggested fix:** row = DifxParametersfind1(cp, 0, "TELESCOPE %d SHELF", i);

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-10: generateFreqSets reads IF[0] from a zero-length array when a config has no IFs, and leaks freqIsUsed on error
<!-- review:issue DIFXIO-10 key=04264488adf7 unit=difxio-input -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_input.c:768`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L761-L768) in `generateFreqSets` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		/* Set reference frequency to the bottom edge of the first frequency */
		D->refFreq = dfs->IF[0].freq;
	}

	free(freqIsUsed);

	/* Set reference frequency to the bottom edge of the first frequency */
	D->refFreq = D->freqSet[0].IF[0].freq;
```

dfs->nIF can be 0 when the includeLowEdgeFreqsList filter (difx2fits) drops every frequency of a config. dfs->IF is then calloc(0), and D->refFreq = dfs->IF[0].freq reads past a zero-size allocation, giving a garbage reference frequency in the FITS header. The error return at line 581 also leaks freqIsUsed.

**When it goes wrong:** difx2fits run with a frequency include list that matches no frequency of configuration 0, or of some configuration.

**Suggested fix:** Only set refFreq when nIF > 0 (pick the first freqSet with IFs, otherwise fail cleanly), and free(freqIsUsed) before return -1.

**Same pattern at:** [`libraries/difxio/difxio/difx_input.c:581`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_input.c#L581)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-11: moveDifxBaseline does not move nFreq (or unlink destFq), so simplifyDifxBaselines corrupts the shifted baselines
<!-- review:issue DIFXIO-11 key=e00ee05c3807 unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_baseline.c:331`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_baseline.c#L329-L342) in `moveDifxBaseline` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
void moveDifxBaseline(DifxBaseline *dest, DifxBaseline *src)
{
	dest->dsA = src->dsA;
	dest->dsB = src->dsB;
	dest->destFq = src->destFq;
	dest->nPolProd = src->nPolProd;
	dest->bandA = src->bandA;
	dest->bandB = src->bandB;

	/* "unlink" internal structures */
	src->nPolProd = 0;
	src->bandA = 0;
	src->bandB = 0;
}
```

moveDifxBaseline copies dsA/dsB and the destFq/nPolProd/bandA/bandB pointers but never copies nFreq. Each baseline shifted down by simplifyDifxBaselines (difx_baseline.c:402) therefore keeps the nFreq of the slot it overwrote. writeDifxBaselineArray then writes the wrong NUM FREQS and reads destFq/nPolProd/bandA past their ends when the old nFreq is larger, or drops frequencies when it is smaller. deleteDifxBaselineInternals also loops bandA[f]/bandB[f] up to the wrong nFreq, so it frees out-of-range pointers. src->destFq is also not cleared, so after the move two slots share the same array.

**When it goes wrong:** vex2difx (vex2difx.cpp:2777) with a job where a duplicate baseline is removed and the baselines after it have a different number of frequencies (e.g. multiple configs, or antennas with different band or zoom sets).

**Suggested fix:** In moveDifxBaseline add `dest->nFreq = src->nFreq;` and also clear `src->destFq = 0; src->nFreq = 0;`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-12: Datastream move/copy drop phaseCalIntervalDivisor and phaseCalBaseMHz, giving wrong pcal settings
<!-- review:issue DIFXIO-12 key=9717f0b2f17d unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/difxio/difx_datastream.c:795`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_datastream.c#L791-L800) in `moveDifxDatastream` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	dest->windowSize = src->windowSize;
	dest->quantBits = src->quantBits;
	dest->dataFrameSize = src->dataFrameSize;
	dest->tcalFrequency = src->tcalFrequency;
	dest->phaseCalIntervalMHz = src->phaseCalIntervalMHz;
	dest->nRecTone = src->nRecTone;
	dest->recToneFreq = src->recToneFreq;
	dest->recToneOut = src->recToneOut;
	dest->dataSource = src->dataSource;
	dest->nRecFreq = src->nRecFreq;
```

moveDifxDatastream copies phaseCalIntervalMHz but not phaseCalIntervalDivisor or phaseCalBaseMHz (nor pol[]). When simplifyDifxDatastreams (called by vex2difx) shifts datastreams down, each one keeps the divisor and base of the slot it overwrote. The .input file then gets wrong PHASE CAL DIVISOR / PHASE CAL BASE(MHZ) lines, and mpifxcorr extracts tones at the wrong frequencies. copyDifxDatastream (used by mergeDifxDatastreamArrays for difx2fits job merging) has the same gap, so the divisor falls back to the default of 1 and the base to 0. The pcal tone frequencies written to FITS are then wrong. isSameDifxDatastream also does not compare phaseCalBaseMHz, so datastreams that differ only in pcal base get merged.

**When it goes wrong:** A v2d with phaseCalIntDivisor != 1, or a VEX with a non-zero phase_cal base, in a job where vex2difx removes a duplicate datastream; or merging such jobs in difx2fits.

**Suggested fix:** Copy `phaseCalIntervalDivisor`, `phaseCalBaseMHz` (and `pol`, `dataFrameSize`/`tSys` where missing) in moveDifxDatastream and copyDifxDatastream, and compare phaseCalBaseMHz in isSameDifxDatastream.

**Same pattern at:** [`libraries/difxio/difxio/difx_datastream.c:696`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_datastream.c#L696), [`libraries/difxio/difxio/difx_datastream.c:586`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_datastream.c#L586)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-13: writeDifxSpacecraftArray branch conditions are inverted, so RadioAstron spacecraft always abort the write
<!-- review:issue DIFXIO-13 key=28e94984e9ee unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/difxio/difx_spacecraft.c:923`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_spacecraft.c#L923-L942) in `writeDifxSpacecraftArray` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		if(ds[i].axisVectors == 0 || ds[i].timeFrameOffset == 0)
		{
			for(j = 0; j < ds[i].nPoint; ++j)
			{
				V = ds[i].pos + j;
				snprintIntDouble(mjdString, MaxMJDStringLength, V->mjd, V->fracDay);
				v = snprintf(value, MaxLineLength,
					"%s "
					"%18.14Le %18.14Le %18.14Le "
					"%18.14Le %18.14Le %18.14Le", 
					mjdString, 
					V->X, V->Y, V->Z,
					V->dX, V->dY, V->dZ);
				if(v >= MaxLineLength)
				{
					fprintf(stderr, "Error: Spacecraft %d row %d is too long!\n", i, j);

					return -1;
				}
				writeDifxLine2(out, "SPACECRAFT %d ROW %d", i, j, value);
```

The first branch tests `axisVectors == 0 || timeFrameOffset == 0` and the second tests `axisVectors == 0 && timeFrameOffset == 0` (line 945). The second can never be reached, because the first already covers that case. When both extended arrays are present, as when a .calc with RadioAstron rows is parsed (difx_input.c:2673), control falls to the else at line 977, which prints "both must be null or non-null" and calls exit(). The extended-row writer is dead code. A mixed null/non-null state is written silently as short rows instead of being reported.

**When it goes wrong:** Any writeDifxCalc() of a DifxInput whose spacecraft has timeFrameOffset and axisVectors set (RadioAstron ephemerides loaded from a .calc file).

**Suggested fix:** Make the first test `if(ds[i].axisVectors == 0 && ds[i].timeFrameOffset == 0)` and the second `else if(ds[i].axisVectors != 0 && ds[i].timeFrameOffset != 0)`.

**Same pattern at:** [`libraries/difxio/difxio/difx_spacecraft.c:945`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_spacecraft.c#L945), [`libraries/difxio/difxio/difx_spacecraft.c:979`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_spacecraft.c#L979)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-14: simplifyDifxFreqs builds freqIdRemap from unsimplified indices, so baseline TARGET FREQ can point to the wrong freq
<!-- review:issue DIFXIO-14 key=7988ea28c7bf unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxio/difxio/difx_freq.c:484`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_freq.c#L474-L492) in `simplifyDifxFreqs` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		for(f1 = 0; f1 < f; ++f1)
		{
			if(isSameDifxFreq(D->freq+f, D->freq+f1, D->AllPcalTones))
			{
				break;
			}
		}
		if(f1 != f) /* found match */
		{
			/* repoint the top freq 'f' to the matching earlier freq 'f1' */
			D->freqIdRemap[f] = f1;

			/* simulate deletion of duplicate freq 'f' as under Pass II, by shifting down the block of remaining freqs */
			for(f2 = f + 1; f2 < D->nFreqUnsimplified; f2++)
			{
				--D->freqIdRemap[f2];
			}
		}
	}
```

In Pass I a duplicate freq f is mapped with `freqIdRemap[f] = f1`, where f1 is the original (unsimplified) index of the matching freq. If earlier duplicates were already removed below f1, the simplified index of f1 is freqIdRemap[f1], not f1. Example: freqs A,A,B,B give remap {0,0,1,2}, but the correct remap is {0,0,1,1}. Index 2 is out of range once nFreq is 2. reorderDifxFreqs then reads newOrder[2], which is the calloc'd extra slot (value 0), and line 579 rewrites baseline destFq through this table. A baseline output band can therefore end up pointing at the wrong frequency (A instead of B). Pass II renumbers the datastream tables correctly, so the two disagree.

**When it goes wrong:** A vex2difx freq table with two or more groups of duplicate entries where a later group's first member comes after an earlier duplicate (e.g. entries that differ only in fields not compared by isSameDifxFreq, such as rxName, or with AllPcalTones set).

**Suggested fix:** Use `D->freqIdRemap[f] = D->freqIdRemap[f1];` at line 484.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-15: isDifxFreqSetSX compares IF frequencies in MHz with GHz limits, so S/X is never detected
<!-- review:issue DIFXIO-15 key=715ae98f3f6a unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** units
- **Where:** [`libraries/difxio/difxio/difx_freqset.c:166`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_freqset.c#L161-L177) in `isDifxFreqSetSX` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	for(i = 0; i < dfs->nIF; ++i)
	{
		double freq;

		freq = dfs->IF[i].freq;
		if(freq > 2.0 && freq < 3.8)
		{
			hasS = 1;
		}
		if(freq > 7.5 && freq < 10.5)
		{
			hasX = 1;
		}
	}

	return (hasS & hasX);
}
```

DifxIF.freq is in MHz: fprintDifxIF prints it as MHz, and fitsGN.c:761 comments it as MHz and compares it with 3900/8000. The S/X test uses 2.0-3.8 and 7.5-10.5, which are GHz values, so it always returns 0. difx2fits fitsGN.c:757 passes this flag to getVLBAGainRow to select the dual-band S/X gain curves. Those curves are therefore never used, and simultaneous S/X observations get the single-band gain curves written to the GC table.

**When it goes wrong:** difx2fits on any VLBA experiment recording S and X band together.

**Suggested fix:** Use MHz limits: `if(freq > 2000.0 && freq < 3800.0)` and `if(freq > 7500.0 && freq < 10500.0)`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-16: TLE loader has no bound on nSet, so it overflows fixed-size stack arrays
<!-- review:issue DIFXIO-16 key=a30dfa71899f unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_spacecraft.c:461`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_spacecraft.c#L442-L462) in `computeDifxSpacecraftEphemeris_tle` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		if(inLine[0] == '1')
		{
			strcpy(lines[0], inLine);
		}
		else if(inLine[0] == '2')
		{
			strcpy(lines[1], inLine);

			if(strncmp(lines[0]+2, objectName, l) == 0 && strncmp(lines[1]+2, objectName, l) == 0)
			{
				SpiceDouble elemsTemp[NElement];	/* ensure proper type safety */
				int k;

				getelm_c(firstYear, MaxLineLength, lines, epochs + nSet, elemsTemp);
				for(k = 0; k < NElement; ++k)
				{
					elems[nSet][k] = elemsTemp[k];
				}

				++nSet;
			}
```

elems[MaxEphemElementSets][NElement] and epochs[MaxEphemElementSets] are stack arrays of 30 entries. nSet is incremented for every matching TLE pair in the file with no check against MaxEphemElementSets. getelm_c writes into epochs + nSet, and elems[nSet] is written past the end of the array, corrupting the stack. In addition, lines[0] is uninitialised if a '2' line appears before any '1' line, and is then compared with strncmp.

**When it goes wrong:** A .tle ephemeris file containing more than 30 TLE sets for the requested object (e.g. a historical TLE download covering a long period).

**Suggested fix:** Before adding an element set: `if(nSet >= MaxEphemElementSets) { fprintf(stderr, ...); break; }`. Also initialise `lines[0][0] = 0`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-17: DIFX-format Tcal loader reads antenna and receiver names with unbounded %s into 8-byte buffers
<!-- review:issue DIFXIO-17 key=2037386b1b32 unit=difxio-objects -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_tcal.c:828`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_tcal.c#L826-L836) in `loadDifxTcalDIFX` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		strcpy(pol1, "R");
		strcpy(pol2, "L");
		n = sscanf(line, "%s%s%f%f%f%1s%1s", antenna, receiver, &freq, &tcal1, &tcal2, pol1, pol2);
		if(n == 5 || n == 7)
		{
			int newGroup = 0;
			int v;

			if(strncmp(antenna, lastAntenna, MAX_DIFX_TCAL_ANTENNA_LENGTH) != 0)
			{
				strncpy(lastAntenna, antenna, MAX_DIFX_TCAL_ANTENNA_LENGTH);
```

antenna and receiver are char[8] (MAX_DIFX_TCAL_ANTENNA_LENGTH / MAX_DIFX_TCAL_RECEIVER_LENGTH). sscanf with "%s%s" writes any longer token past their ends on the stack. Even for exactly 8 characters, the following strncpy(..., 8) calls leave lastAntenna and dt->group[].antenna without a terminator, and strcasecmp later reads past them. The VLBA loader has the same pattern with sscanf %s into serialName[10] (line 660) and strcpy of the caller's antenna name into the 8-byte group antenna field (line 679).

**When it goes wrong:** A Tcal file row with an antenna name of 8 or more characters (e.g. "EFLSBERG", "MEDICINA") or a long receiver name; or getDifxTcal called with a long antenna name for a VLBA Tcal lookup.

**Suggested fix:** Use width limits: `sscanf(line, "%7s%7s%f%f%f%1s%1s", ...)` and `%9s` for serialName. Replace strcpy/strncpy with snprintf into the fixed fields.

**Same pattern at:** [`libraries/difxio/difxio/difx_tcal.c:660`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_tcal.c#L660), [`libraries/difxio/difxio/difx_tcal.c:679`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_tcal.c#L679), [`libraries/difxio/difxio/difx_tcal.c:836`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_tcal.c#L836)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-18: antennaDBGetByXYZ compares arrayExtent in km with distances in metres, so array sites are never matched
<!-- review:issue DIFXIO-18 key=bc34346ca74e unit=difxio-objects -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** units
- **Where:** [`libraries/difxio/difxio/antenna_db.c:375`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/antenna_db.c#L362-L379) in `antennaDBGetByXYZ` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	/* Then look for arrays */
	for(i = 0; antennaDBEntries[i].name[0]; ++i)
	{
		double dx, dy, dz, r;
		if(antennaDBEntries[i].arrayExtent <= 0.0)
		{
			continue;
		}

		dx = antennaDBEntries[i].x - x;
		dy = antennaDBEntries[i].y - y;
		dz = antennaDBEntries[i].z - z;
		r = antennaDBEntries[i].arrayExtent;
		if(dx*dx + dy*dy + dz*dz < r*r)
		{
			return antennaDBEntries + i;
		}
	}
```

AntennaDBEntry.arrayExtent is documented as km (antenna_db.h:42; e.g. ATCA 6.0, GMRT 12). fprintAntennaDBEntry also prints it as km. The array search compares dx²+dy²+dz² in m² with arrayExtent², so the match radius is 6 m instead of 6 km. Array elements away from the reference position are not found. Callers such as difx2fits fitsAG.c:163 and calcif2 vmf.c:395 then get no DB entry (and no IVS name or VMF data) for those antennas.

**When it goes wrong:** Looking up any antenna of ATCA, GMRT or another array entry whose coordinates are more than a few metres from the tabulated array centre.

**Suggested fix:** Use `r = antennaDBEntries[i].arrayExtent*1000.0;`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-19: Polyco loader: unbounded fscanf("%s"), missed EOF, and buffer[len-4] underflow
<!-- review:issue DIFXIO-19 key=1f8932314992 unit=difxio-objects -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/difxio/difx_polyco.c:242`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/difx_polyco.c#L240-L257) in `loadPulsarPolycoFile` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
		for(c = 0; c < dp->nCoef; ++c)
		{
			n = fscanf(in, "%s", buffer);
			if(n == 0)
			{
				fprintf(stderr, "Error: loadPulsarPolycoFile: early end of file in %s\n", filename);
				fclose(in);
				
				return -1;
			}
			buffer[BufferSize-1] = 0;	/* just to be sure */
			len = strlen(buffer);
			if(buffer[len-4] == 'D')
			{
				buffer[len-4] = 'e';
			}
			dp->coef[c] = atof(buffer);
		}
```

fscanf(in, "%s", buffer) into a 160-byte stack buffer has no width limit, so a long token in a damaged or wrong polyco file overflows the stack. At end of file fscanf returns EOF (-1), not 0, so the `n == 0` check misses truncation and the stale buffer is parsed again as later coefficients. `buffer[len-4]` is accessed without checking len >= 4, so a short token reads and writes before the buffer. The coef array allocated before the error returns is leaked.

**When it goes wrong:** A polyco file that is truncated in the coefficient block, or contains a token longer than 159 characters or shorter than 4.

**Suggested fix:** Use `n = fscanf(in, "%159s", buffer); if(n != 1) {...}`, guard with `if(len >= 4 && buffer[len-4] == 'D')`, and free dp->coef on error paths.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-20: Old-style (DIFX1 ASCII header) records are never reset, so every record reports the first record's metadata
<!-- review:issue DIFXIO-20 key=9be7f22af188 unit=difxio-objects -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxio/difxio/parsevis.c:111`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/difxio/parsevis.c#L110-L129) in `DifxVisRecordgetnext` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-opus-5-5)

```c
	/* reset the parameter list, if needed */
        if(vis->headerversion < 1)
	{
		resetDifxParameters(vis->params);
	}

	v = fread(&(vis->sync), sizeof(int), 1, vis->infile);

        if(vis->sync == VISRECORD_SYNC_WORD_DIFX1) /* old style ascii header */
	{
		line[0] = 'B';
		line[1] = 'A';
		line[2] = 'S';
		line[3] = 'E';
		ptr = fgets(line+4, MaxLineLength-4, vis->infile);
		if(ptr == 0)
		{
			return -1;
		}
		DifxParametersaddrow(vis->params, line);
```

params is only reset when headerversion < 1. newDifxVisRecord initialises headerversion to 1, and only the DIFX2 path ever assigns it, so for old-style ASCII headers the reset never runs. DifxParametersaddrow keeps appending rows, and baseline, MJD, seconds, freq, pol and uvw are always read from rows[0..12], i.e. from the first record. Every later visibility is labelled with the first record's metadata, and the parameter list grows without bound. The result of the initial fread of the sync word is also ignored, so on EOF the previous sync value is reused.

**When it goes wrong:** Reading a .difx file written with the old ASCII 'BASELINE NUM' headers through DifxVisRecordgetnext / DifxVisRecordfindnext.

**Suggested fix:** In the VISRECORD_SYNC_WORD_DIFX1 branch set `vis->headerversion = 0` and call resetDifxParameters(vis->params) before adding rows. Return -1 when the sync fread returns != 1.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-21: avgDiFX compares A2 header with itself, so every record is averaged
<!-- review:issue DIFXIO-21 key=7b81b6238e44 unit=difxio-utils -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/utils/avgDiFX.c:544`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/avgDiFX.c#L542-L546) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	for(;;)
	{
		c = compareBinaryHeaders(&A2->curHeader, &A2->curHeader);

		if(c == 0)
```

The merge loop calls compareBinaryHeaders(&A2->curHeader, &A2->curHeader). This always returns 0, so the 'average' branch is taken for every record. The 'copy from first' and 'copy from second' branches are dead. Records are paired by file position instead of by time, baseline, frequency or polarisation. Where the two filesets are offset or have different coverage, the output is silently wrong visibilities, and the averaged data is written under A1's header.

**When it goes wrong:** Any run where the two filesets do not have record-for-record identical headers (the documented 'should overlap in time' case).

**Suggested fix:** c = compareBinaryHeaders(&A1->curHeader, &A2->curHeader);

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-22: getPolyIndex returns the first polynomial instead of the one covering the time
<!-- review:issue DIFXIO-22 key=759f3c94b03d unit=difxio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxio/utils/tabulatedelays.c:146`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/tabulatedelays.c#L134-L153) in `getPolyIndex` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
int getPolyIndex(const DifxScan *ds, int antennaId, int mjd, double sec)
{
	int p;

	if(ds->im[antennaId] == 0)
	{
		return -1;
	}

	/* get polynomial */
	for(p = 0; p < ds->nPoly; ++p)
	{
		if(ds->im[antennaId][0][p].mjd == mjd && ds->im[antennaId][0][p].sec <= sec)
		{
			return p;
		}
	}
	
	return -1;
}
```

The loop returns the first p with the same MJD and poly.sec <= sec. Polynomials are in ascending time order, so for any time after the first polynomial's start this returns p = 0. validDuration is never checked. The first polynomial is then extrapolated well beyond its validity, giving wrong delays, rates, uvw and xyz in -m (mjd file) mode and in --perint mode. Polynomials on a different MJD are also not matched across midnight.

**When it goes wrong:** --perint or --mjdfile with a time later than the end of the first polynomial of a scan (typically more than 120 s into the scan).

**Suggested fix:** Choose the last p with im.mjd+im.sec/86400 <= t, or test sec < im[p].sec + im[p].validDuration. Handle a start on the previous MJD.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-23: psrflag indexes Fgate past its fftSize/2+1 elements and the arrays are likely too big for the stack
<!-- review:issue DIFXIO-23 key=20665b61fc9a unit=difxio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/difxio/utils/psrflag.c:320`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/psrflag.c#L313-L324) in `runPulsar` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
						for(l = 0; l < nSpecPts; ++l)
						{
							double fqm;

							fqm = fq + (0.5 + l)*spbw;

							index = (int)(fabs((R1-R2)*fqm)*(f/f0)*tInt*fftSize/dataSize +0.5);
							if(index < fftSize)
							{
								M += Fgate[index];
							}
						}
```

Fgate holds fftSize/2+1 entries (a real-to-complex FFT), but the guard is index < fftSize, so reads up to fftSize-1 run past the array. The index is also computed from R1/R2, and getRate returns -1e9 when no polynomial matches, so the (int) cast of a huge double is undefined and can give any index. Separately, gate[560000] doubles (4.5 MB) and Fgate[280001] complex (4.5 MB) are stack arrays, about 9 MB in total, which exceeds the default 8 MB stack and can crash on entry.

**When it goes wrong:** Large |R1-R2|*fq*(f/f0)*tInt, or any time where getRate returns -1e9. The stack overflow happens on any run with default ulimit.

**Suggested fix:** Guard with index <= fftSize/2 (and check that R1 and R2 are valid). Allocate gate and Fgate with malloc or fftw_malloc.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-24: computetotals sscanf %s into a 20-byte buffer from a 512-byte line
<!-- review:issue DIFXIO-24 key=0653203e0533 unit=difxio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/difxio/utils/computetotals.c:176`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/computetotals.c#L155-L183) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		char mjdResidStr[20];
		long double mjdResid, resid[20];
		char *rv;
		int n, antennaId;
		long double delay;
		int intMjd;
		double sec;
		
		line[MaxLineLen-1] = 0;
		rv = fgets(line, MaxLineLen-1, in);

		if(!rv)
		{
			break;
		}

		if(strlen(line) < 10 || line[0] == '#')
		{
			continue;
		}

		n = sscanf(line, "%s%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf%Lf",
			mjdResidStr,
			resid + 0,  resid + 1,  resid + 2,  resid + 3,  resid + 4,
			resid + 5,  resid + 6,  resid + 7,  resid + 8,  resid + 9,
			resid + 10, resid + 11, resid + 12, resid + 13, resid + 14,
			resid + 15, resid + 16, resid + 17, resid + 18, resid + 19);

		sscanf(mjdResidStr, "%Lf", &mjdResid);
```

The first token of each line is read with an unbounded %s into mjdResidStr[20]. Lines are read with fgets up to 511 characters, so a longer first field overflows the stack buffer. The second sscanf at line 183 ignores its return value, so mjdResid can be used uninitialised. It also runs before the n check.

**When it goes wrong:** A residual delay file whose first field is 20 or more characters, for example a malformed line or a high-precision MJD with extra digits.

**Suggested fix:** Use %19s. Move the mjd parse after the n check and test its return value.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-25: getScanNumber dereferences im[0][0] which can be NULL
<!-- review:issue DIFXIO-25 key=795dde3db944 unit=difxio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/difxio/utils/tabulatedelays.c:177`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/tabulatedelays.c#L172-L192) in `getScanNumber` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
					const DifxPolyModel *m;

					/* first check the previous scan for model coverage */
					if(D->scan[s].nPoly > 0)
					{
						m = D->scan[s].im[0][0] + (D->scan[s].nPoly - 1);
						if(m->mjd + (m->sec + m->validDuration)/86400.0 > mjd)
						{
							return s;
						}
					}

					/* then check the next scan for model coverage */
					if(D->scan[s+1].nPoly > 0)
					{
						m = D->scan[s+1].im[0][0];
						if(m->mjd + m->sec/86400.0 < mjd)
						{
							return s+1;
						}
					}
```

When the time is in a gap between scans of the same source, the code uses D->scan[s].im[0][0] and D->scan[s+1].im[0][0] without checking im or im[0] for NULL. Other code in this file checks ds->im and ds->im[a] for NULL. A scan without a .im table (nPoly is 0 in that case, so partly guarded) or with antenna 0 absent from the scan crashes. This also affects the -m path, where lookups are by arbitrary time. Later code also calls getPolyIndex with a >= ds->nAntenna, which indexes ds->im[a] out of bounds.

**When it goes wrong:** An mjdfile time in a gap between two scans of the same source, where antenna 0 has no model in an adjacent scan.

**Suggested fix:** Find a valid antenna with im[a] != NULL, or check ds->im && ds->im[0] before use. Check a < ds->nAntenna before getPolyIndex.

**Same pattern at:** [`libraries/difxio/utils/tabulatedelays.c:187`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/tabulatedelays.c#L187)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-26: calcderiv reads phase-centre sources from scan 0 instead of the current scan, with an off-by-one range check
<!-- review:issue DIFXIO-26 key=47e582306909 unit=difxio-utils -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/utils/calcderiv.c:394`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/calcderiv.c#L389-L402) in `run` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	for(scanId = 0; scanId < D->nScan; ++scanId)
	{
		scan = D->scan + scanId;
		for(pc = 0; pc < scan->nPhaseCentres; ++pc)
		{
			sourceId = D->scan->phsCentreSrcs[pc];
			if(sourceId < 0 || sourceId > D->nSource)
			{
				fprintf(stderr, "Error: source number %d out of range for scan %d of fileset named %s\n", sourceId, scanId, fileBase);
				deleteDifxInput(D);

				return -3;
			}
			source = D->source + sourceId;
```

The loop uses D->scan->phsCentreSrcs[pc], which is scan 0, instead of scan->phsCentreSrcs[pc]. The source type (LM or XYZ) is therefore decided from scan 0's sources, repeated for every scan. Scans with different sources or phase-centre counts get miscounted, and pc can exceed scan 0's array. The range check also uses sourceId > D->nSource where >= is needed, so sourceId == nSource passes and reads out of bounds. run() also returns 0 even when the derivative computation failed (rv ignored). The compute functions leak or ignore the DD[] already loaded on their early error returns.

**When it goes wrong:** A multi-scan job whose scans differ in phase centres or sources.

**Suggested fix:** sourceId = scan->phsCentreSrcs[pc]; if(sourceId < 0 || sourceId >= D->nSource). Return rv at the end.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-27: tabulatedelays column header switch falls through for --uvw and --xyz
<!-- review:issue DIFXIO-27 key=94893ef13836 unit=difxio-utils -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxio/utils/tabulatedelays.c:429`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/tabulatedelays.c#L425-L437) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		case ItemUVW:
			printf("# %d. Antenna %d (%s) baseline U [m]\n", 2+3*a, a, D->antenna[a].name);
			printf("# %d. Antenna %d (%s) baseline V [m]\n", 3+3*a, a, D->antenna[a].name);
			printf("# %d. Antenna %d (%s) baseline W [m]\n", 4+3*a, a, D->antenna[a].name);
		case ItemXYZ:
			printf("# %d. Antenna %d (%s) J2000 X [m]\n", 2+3*a, a, D->antenna[a].name);
			printf("# %d. Antenna %d (%s) J2000 Y [m]\n", 3+3*a, a, D->antenna[a].name);
			printf("# %d. Antenna %d (%s) J2000 Z [m]\n", 4+3*a, a, D->antenna[a].name);
		case ItemClock:
			printf("# %d. Antenna %d (%s) clock offset [us]\n", 2+2*a, a, D->antenna[a].name);
			printf("# %d. Antenna %d (%s) clock rate [us/s]\n", 3+2*a, a, D->antenna[a].name);
			break;
		}
```

ItemUVW has no break, so it prints its own headers, then the XYZ headers, then the clock headers. ItemXYZ also falls through to the clock headers. The data columns are 3 per antenna for uvw/xyz, so the commented column list is wrong, and the clock lines also reuse column numbers 2+2*a. This is metadata that misleads plotting scripts.

**When it goes wrong:** Running with --uvw or --xyz.

**Suggested fix:** Add break; at the end of the ItemUVW and ItemXYZ cases.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-28: psrflag uses NULL FILE pointers and a fixed 16-entry flagOn array
<!-- review:issue DIFXIO-28 key=2301a75ff4ad unit=difxio-utils -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`libraries/difxio/utils/psrflag.c:279`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/psrflag.c#L230-L282) in `runPulsar` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	snprintf_warn(fileName, DIFXIO_FILENAME_LENGTH, "%s%s.%s.flag", D->job->obsCode, D->job->obsSession, pulsarName);
	flagOut = fopen(fileName, "w");
	if(!flagOut)
	{
		fprintf(stderr, "Error: cannot open %s for write\n", fileName);
	}

	for(i = 1; i < D->nAntenna; ++i)
	{
		for(j = 0; j < i; ++j)
		{
			double flagOn[16];	// mjd onset of fringy flag; 0 for not set
			int k, ii;
			int mjd, sec;
			int maxnIF;

			mjd = sec = 0;
			maxnIF = 0;

			for(k = 0; k < 16; ++k)
			{
				flagOn[k] = 0;
			}

			// printf("%s -- %s\n", D->antenna[i].name, D->antenna[j].name);

			snprintf_warn(fileName, DIFXIO_FILENAME_LENGTH, "%s.%s-%s.rates", pulsarName, D->antenna[i].name, D->antenna[j].name);
			out = fopen(fileName, "w");

			for(scanId = 0; scanId < D->nScan; ++scanId)
```

The fopen results flagOut and the per-baseline 'out' are checked only for the error message (flagOut) or not at all (out), and are then passed to fprintf and fclose. A failed open crashes. flagOn[16] is indexed by the IF index ii up to dfs->nIF, and maxnIF, with no bound, so a freq set with more than 16 IFs overruns it. scan->phsCentreSrcs[scan->nPhaseCentres-1] at line 274 (and line 539 in main) is also read for nPhaseCentres == 0, giving index -1.

**When it goes wrong:** A read-only working directory, or a job with more than 16 IFs or a scan with no phase centres.

**Suggested fix:** Return when fopen fails. Size flagOn by the maximum nIF or clamp ii. Check nPhaseCentres > 0.

**Same pattern at:** [`libraries/difxio/utils/psrflag.c:257`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/psrflag.c#L257), [`libraries/difxio/utils/psrflag.c:539`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/psrflag.c#L539)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-29: calcderiv ignores the selected calc program for XYZ and leaks DD[] on errors
<!-- review:issue DIFXIO-29 key=75217dbc62be unit=difxio-utils -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxio/utils/calcderiv.c:241`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/calcderiv.c#L238-L242) in `computeXYZDerivatives` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		/* run calc11 */
		snprintf_warn(command, CommandLength, "rm %s", D->job->imFile);
		system(command);
		snprintf_warn(command, CommandLength, "calcif2 %s", D->job->calcFile);
		system(command);
```

The LM path runs the program from DIFX_CALC_PROGRAM, but the XYZ path hard-codes 'calcif2' and ignores the calcProgram argument. The two modes silently use different delay generators. Error returns from loading DD[i] also leave the earlier DD[0..i-1] undeleted and the sources or spacecraft left nudged (the failing run is never undone).

**When it goes wrong:** Running on a spacecraft (XYZ) fileset with DIFX_CALC_PROGRAM set to something other than calcif2.

**Suggested fix:** snprintf_warn(command, CommandLength, "%s %s", calcProgram, D->job->calcFile);

**Same pattern at:** [`libraries/difxio/utils/calcderiv.c:93`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/calcderiv.c#L93)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXIO-30: openAverageInput does not check calloc or malloc results and derives nChan from the first freq only
<!-- review:issue DIFXIO-30 key=2966ecf9cd78 unit=difxio-utils -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** memory
- **Where:** [`libraries/difxio/utils/avgDiFX.c:283`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxio/utils/avgDiFX.c#L281-L303) in `openAverageInput` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	A = (AverageInput *)calloc(1, sizeof(AverageInput));

	A->D = loadDifxInput(filename);
	if(!A->D)
	{
		fprintf(stderr, "Cannot open DiFX fileset %s for read\n", filename);

		deleteAverageInput(A);

		return 0;
	}
	A->D = updateDifxInput(A->D, 0, 0);
	if(!A->D)
	{
		fprintf(stderr, "Update failed for DiFX fileset %s.  Quitting\n", filename);

		deleteAverageInput(A);
		
		return 0;
	}

	A->nChan = A->D->freq->nChan;
	A->data = (float *)malloc(A->nChan*2*sizeof(float));
```

A is dereferenced without a NULL check after calloc, and the A->data malloc is also unchecked. nChan is taken from D->freq[0].nChan, but records may come from frequencies with different channel counts (the freqId varies by record). Reads then misalign, or the buffer is too small for a record from a larger-channel frequency. Records of a different size would corrupt the stream parse.

**When it goes wrong:** A fileset with mixed channel counts per frequency, or allocation failure.

**Suggested fix:** Allocate for the maximum nChan over D->freq and read per-record sizes from the freq table. Check allocations.

**Notes:** _(anyone: add what you find, with your name)_

---
