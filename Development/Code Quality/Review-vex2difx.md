<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: vex2difx

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| vex2difx-params | 10 | 6,799 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 8 |
| vex2difx-main | 25 | 7,488 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |
| vex2difx-vexload | 2 | 2,911 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 7 |
| vex2difx-datamodel | 45 | 7,113 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 8 |
| vex-parser | 9 | 22,212 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 5 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**vex2difx-params**: These files parse the .v2d file into CorrParams, apply it to VexData, and build automatic output bands (AutoBands). Most of the code is plain key/value parsing. The riskiest parts are the spectral-resolution logic in `checkSetupValidity`, the outputband code that assumes every antenna has an ANTENNA setup, and the hand-rolled .v2d tokenizer. I found two clear copy-paste or wrong-variable bugs, one wrong-condition bug, and several robustness problems with realistic triggers. The leads were mostly noise. The rounding casts are safe because the operands are non-negative, and the uninitialised-member warnings are covered because `clear()` is called.

Not reviewed: applications/vex2difx/src/applycorrparams.h and zoomfreq.h: tiny headers, only skimmed; operator<< printers in corrparams.cpp: skimmed only; freq.h/zoomfreq.cpp rounding leads: checked, not a bug because the operand is non-negative

Files: `applications/vex2difx/src/applycorrparams.cpp`, `applications/vex2difx/src/applycorrparams.h`, `applications/vex2difx/src/autobands.cpp`, `applications/vex2difx/src/autobands.h`, `applications/vex2difx/src/corrparams.cpp`, `applications/vex2difx/src/corrparams.h`, `applications/vex2difx/src/freq.cpp`, `applications/vex2difx/src/freq.h`, `applications/vex2difx/src/zoomfreq.cpp`, `applications/vex2difx/src/zoomfreq.h`

**vex2difx-main**: This unit holds the vex2difx driver (`vex2difx.cpp`: DifxInput table construction and `.input`/`.calc`/`.flag` output), the job and job-group splitting code, the parsing helpers, and the small `vex2v2d`, `vexpeek`, `testvex` and `testmerge` utilities. I read all 25 files. Most of the risk is in `vex2difx.cpp`, where large hand-built table-population functions use many index relationships. I found one null dereference in the common path, several copy-paste index errors, and a multi-config problem in `writeJob`. I did not run anything, so every finding comes from reading the code.

Not reviewed: Headers (*.h) in the unit were only skimmed through their use in the .cpp files; Library and other-unit code (corrparams.cpp, vexdatamodel, difxio) was read only where needed for context (CorrParams::getAntennaSetup); evladefaults.h not read (constants only)

Files: `applications/vex2difx/src/evladefaults.h`, `applications/vex2difx/src/job.cpp`, `applications/vex2difx/src/job.h`, `applications/vex2difx/src/jobflag.cpp`, `applications/vex2difx/src/jobflag.h`, `applications/vex2difx/src/jobgroup.cpp`, `applications/vex2difx/src/jobgroup.h`, `applications/vex2difx/src/makejobs.cpp`, `applications/vex2difx/src/makejobs.h`, `applications/vex2difx/src/mediachange.cpp`, `applications/vex2difx/src/mediachange.h`, `applications/vex2difx/src/parserhelp.cpp`, `applications/vex2difx/src/parserhelp.h`, `applications/vex2difx/src/sanitycheck.cpp`, `applications/vex2difx/src/sanitycheck.h`, `applications/vex2difx/src/shelves.cpp`, `applications/vex2difx/src/shelves.h`, `applications/vex2difx/src/testmerge.cpp`, `applications/vex2difx/src/testvex.cpp`, `applications/vex2difx/src/testvex.h`, `applications/vex2difx/src/timeutils.cpp`, `applications/vex2difx/src/timeutils.h`, `applications/vex2difx/src/vex2difx.cpp`, `applications/vex2difx/src/vex2v2d.cpp`, `applications/vex2difx/src/vexpeek.cpp`

**vex2difx-vexload**: vexload.cpp turns a parsed VEX file into the VexData model: antennas, sources, scans, IF/BBC/FREQ setups, the track, bitstream, datastream and S2 setups, VSNs, EOPs and the experiment record. It trusts the VEX parser heavily and has few NULL or bounds checks. The main risks are the fixed-size IF scratch array, an index into a vector that may be too short, a wrong statement-type accessor for switched_power, and unchecked track vectors. The list below follows the review of the whole file; the six static-analysis leads were mostly noise.

Not reviewed: applications/vex2difx/vexdatamodel/vexload.h (30 lines): only the declarations, not read in detail; The VexData/VexStream/VexSetup class implementations: used for context only

Files: `applications/vex2difx/vexdatamodel/vexload.cpp`, `applications/vex2difx/vexdatamodel/vexload.h`

**vex2difx-datamodel**: This is the in-memory VEX data model for vex2difx: scans, antennas, modes, setups, streams, channels and the format-string parser. Most of it is simple container code. The risk is in `VexStream` (format parsing and frame size), the phase-cal tone code, and unchecked indices into vectors. I found a units error that stops tone weeding, an uninitialised `regmatch_t` read, a 32-bit overflow, and some unchecked indices. I did not read the smaller files (`vex_clock`, `vex_eop`, `vex_equipment`, `vex_exper`, `vex_extension`, `vex_intent`, `vex_networkdata`, `vex_subband`, `vex_thread`) or the headers in detail.

Not reviewed: Small files only skimmed or not read: vex_clock, vex_eop, vex_equipment, vex_exper, vex_extension, vex_intent, vex_networkdata, vex_subband, vex_thread; Header files (*.h) read only where needed for context (vex_channel.h; vex_stream.h via grep); vex_data.cpp lines 1-60

Files: `applications/vex2difx/vexdatamodel/event.cpp`, `applications/vex2difx/vexdatamodel/event.h`, `applications/vex2difx/vexdatamodel/interval.cpp`, `applications/vex2difx/vexdatamodel/interval.h`, `applications/vex2difx/vexdatamodel/vex_antenna.cpp`, `applications/vex2difx/vexdatamodel/vex_antenna.h`, `applications/vex2difx/vexdatamodel/vex_basebanddata.cpp`, `applications/vex2difx/vexdatamodel/vex_basebanddata.h`, `applications/vex2difx/vexdatamodel/vex_channel.cpp`, `applications/vex2difx/vexdatamodel/vex_channel.h`, `applications/vex2difx/vexdatamodel/vex_clock.cpp`, `applications/vex2difx/vexdatamodel/vex_clock.h`, `applications/vex2difx/vexdatamodel/vex_data.cpp`, `applications/vex2difx/vexdatamodel/vex_data.h`, `applications/vex2difx/vexdatamodel/vex_eop.cpp`, `applications/vex2difx/vexdatamodel/vex_eop.h`, `applications/vex2difx/vexdatamodel/vex_equipment.cpp`, `applications/vex2difx/vexdatamodel/vex_equipment.h`, `applications/vex2difx/vexdatamodel/vex_exper.cpp`, `applications/vex2difx/vexdatamodel/vex_exper.h`, `applications/vex2difx/vexdatamodel/vex_extension.cpp`, `applications/vex2difx/vexdatamodel/vex_extension.h`, `applications/vex2difx/vexdatamodel/vex_if.cpp`, `applications/vex2difx/vexdatamodel/vex_if.h`, `applications/vex2difx/vexdatamodel/vex_intent.cpp`, `applications/vex2difx/vexdatamodel/vex_intent.h`, `applications/vex2difx/vexdatamodel/vex_mode.cpp`, `applications/vex2difx/vexdatamodel/vex_mode.h`, `applications/vex2difx/vexdatamodel/vex_networkdata.cpp`, `applications/vex2difx/vexdatamodel/vex_networkdata.h`, `applications/vex2difx/vexdatamodel/vex_scan.cpp`, `applications/vex2difx/vexdatamodel/vex_scan.h`, `applications/vex2difx/vexdatamodel/vex_setup.cpp`, `applications/vex2difx/vexdatamodel/vex_setup.h`, `applications/vex2difx/vexdatamodel/vex_source.cpp`, `applications/vex2difx/vexdatamodel/vex_source.h`, `applications/vex2difx/vexdatamodel/vex_stream.cpp`, `applications/vex2difx/vexdatamodel/vex_stream.h`, `applications/vex2difx/vexdatamodel/vex_subband.cpp`, `applications/vex2difx/vexdatamodel/vex_subband.h`, `applications/vex2difx/vexdatamodel/vex_thread.cpp`, `applications/vex2difx/vexdatamodel/vex_thread.h`, `applications/vex2difx/vexdatamodel/vex_utility.cpp`, `applications/vex2difx/vexdatamodel/vex_utility.h`, `applications/vex2difx/vexdatamodel/vexdatamodel.h`

**vex-parser**: This is the VEX lexer, grammar and accessor library, derived from the NVI Field System code, plus the Fortran-style wrappers and a VEX writer. vex2difx only really uses the read side (vex_open, the get_* iterators, vex_field and the fvex_* converters). I found no memory-corruption bug on the read path that realistic input would trigger. The defects are a hard exit on over-long comment lines, an unbounded and sometimes unterminated copy in fget_literal, and NULL or encoding problems in the writer. Risk is mostly in the writer and the Fortran wrappers, which DiFX hardly uses. I read the lexer, vex_get.c, vexf.c fvex_* and the parts of vex_util.c, print_vex.c and vex_put.c that I cite. The remaining sections of those large files are unread.

Not reviewed: vex_parse.y: grammar rules from about line 420 to the end were only grepped for make_* calls, not read; vex_put.c: only the first ~600 lines and a few spot checks were read; the other create_* builders were skimmed via grep; vexf_put.c: only the first ~250 lines of thin wrappers were read; the rest is table-like repetition; vexf.c: lines 140-940 and 1070-1340 (fget_*/fvex_* wrappers) were not read line by line; vex_util.c: most make_* constructors and get_*_field accessors from line 1990 to 4160 were skipped as repetitive; only a few were checked; vex.h: not read; used only for context

Files: `applications/vex2difx/vex/print_vex.c`, `applications/vex2difx/vex/vex.h`, `applications/vex2difx/vex/vex.yy.l`, `applications/vex2difx/vex/vex_get.c`, `applications/vex2difx/vex/vex_parse.y`, `applications/vex2difx/vex/vex_put.c`, `applications/vex2difx/vex/vex_util.c`, `applications/vex2difx/vex/vexf.c`, `applications/vex2difx/vex/vexf_put.c`

</details>
<!-- review:units:end -->

## Issues

### VEX2DIFX-1: nFFTChan-only setup sets outputSpecRes to a channel count (units mix-up)
<!-- review:issue VEX2DIFX-1 key=7201a8a4a054 unit=vex2difx-params -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** units
- **Where:** [`applications/vex2difx/src/corrparams.cpp:2818`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L2803-L2820) in `CorrParams::checkSetupValidity` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
				if(c->nFFTChan)
				{
					c->FFTSpecRes = minBW/c->nFFTChan;
					if(c->nOutputChan)
					{
						if(c->nFFTChan % c->nOutputChan != 0)
						{
							std::cerr << "Error: supplied number of FFT channels " << c->nFFTChan << " is not a multiple of number of supplied output channels " << c->nOutputChan << std::endl;

							exit(EXIT_FAILURE);
						}
						c->outputSpecRes = minBW/c->nOutputChan;
					}
					else
					{
						c->outputSpecRes = c->nFFTChan;
					}
				}
```

When only `nFFTChan` is given (no `nChan`), `c->outputSpecRes = c->nFFTChan;` assigns a dimensionless channel count to a value in Hz. It should be `c->FFTSpecRes` (no averaging) or `minBW/nFFTChan`. The later loop at line 2840 then sees `FFTSpecRes > outputSpecRes` and clamps `FFTSpecRes` to e.g. 128 Hz. That gives a wrong channelisation or a failure in `checkValidity`.

**When it goes wrong:** A .v2d SETUP with `nFFTChan = 128` and no `nChan`, `specRes` or `specAvg`.

**Suggested fix:** `c->outputSpecRes = c->FFTSpecRes;`

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-2: phasedArray setting overwrites binConfigFile instead of phasedArrayConfigFile
<!-- review:issue VEX2DIFX-2 key=18fb8191df72 unit=vex2difx-params -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/vex2difx/src/corrparams.cpp:390`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L372-L393) in `CorrSetup::setkv` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	else if(key == "phasedArray")
	{
		ss >> phasedArrayConfigFile;

		if(phasedArrayConfigFile[0] != '/')
		{
			char cwd[DIFXIO_FILENAME_LENGTH];
			std::string inFile;

			ptr = getcwd(cwd, DIFXIO_FILENAME_LENGTH-1);
			if(ptr == 0)
			{
				std::cerr << "Cannot getcwd()" << std::endl;

				exit(EXIT_FAILURE);
			}
			inFile = std::string(cwd);
			inFile += std::string("/");
			inFile += binConfigFile;
			binConfigFile = inFile;
		}
	}
```

For a relative path, the phasedArray branch builds the absolute path from `binConfigFile` and stores it back into `binConfigFile`. It should use `phasedArrayConfigFile`. The phased-array config path therefore stays relative, and `binConfigFile` is replaced by cwd + "/" + the old `binConfigFile`, which is empty or wrong. The copy-paste came from the binConfig branch above.

**When it goes wrong:** A SETUP block with `phasedArray = pa.conf` (relative path). The phased-array file stays relative and `binConfigFile` is corrupted. A SETUP that also has `binConfig` gets its bin config path mangled.

**Suggested fix:** Use `inFile += phasedArrayConfigFile; phasedArrayConfigFile = inFile;`

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-3: NULL AntennaSetup dereferenced in outputband zoom generation
<!-- review:issue VEX2DIFX-3 key=7c4f7c9461c9 unit=vex2difx-params -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/src/corrparams.cpp:3309`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L3306-L3342) in `CorrParams::updateZoomBandsForOutputBands` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	for(antmodemap_t::const_iterator ai = enabledAntennaModes.begin(); ai != enabledAntennaModes.end(); ++ai)
	{
		const AntennaSetup *as = this->getAntennaSetup(ai->first);
		if(as->v2dZoomFreqs.size() > 0)
		{
			if(verbose > 2)
	        {
				std::cout << "Antenna " << ai->first << " has " << as->v2dZoomFreqs.size() << " zoom freqs in v2d, keeping these as outputbands." << std::endl;
			}
			ob->autobands.addUserOutputbands(as->v2dZoomFreqs);
		}
	}

	// make a final list of zooms needed
	GlobalZoom autozooms("autozooms");
	for(std::vector<AutoBands::Outputband>::const_iterator oband=ob->autobands.outputbands.begin(); oband != ob->autobands.outputbands.end(); ++oband)
	{
		if (!oband->isComplete())
		{
			std::cerr << "Developer error: encountered internal incomplete Outputband " << *oband << " during GlobalZoom construction!" << std::endl;
			continue;
		}
		// grow the list of all-band constituent zooms
		for(std::vector<AutoBands::Band>::const_iterator zm = oband->constituents.begin(); zm != oband->constituents.end(); ++zm)
		{
			ZoomFreq zoom;
			zoom.initialise(zm->flow, zm->bandwidth(), false, 0); // specAvg:0 means default to parent
			autozooms.zoomFreqs.push_back(zoom);
		}
	}
```

`getAntennaSetup()` and `getNonConstAntennaSetup()` return NULL when the antenna has no ANTENNA block and there is no DEFAULT block. The code dereferences the result without a check (`as->v2dZoomFreqs` at 3309, `as->copyGlobalZoom` at 3376). Every antenna active in a job is looped over here, not only those with ANTENNA blocks. When a DEFAULT block exists, all such antennas share it, so the auto-zooms are appended repeatedly to the same object. Those zooms then leak into every antenna's setup.

**When it goes wrong:** An OUTPUTBAND section is used and a scan antenna (e.g. one not mentioned in the v2d) has no ANTENNA block and there is no ANTENNA DEFAULT block.

**Suggested fix:** Create an AntennaSetup for the antenna when missing, or skip when NULL. Avoid mutating the shared DEFAULT.

**Same pattern at:** [`applications/vex2difx/src/corrparams.cpp:3341`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L3341)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-4: Datastream data-source check tests antenna name instead of file name
<!-- review:issue VEX2DIFX-4 key=95e50eac8f3b unit=vex2difx-params -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/vex2difx/src/applycorrparams.cpp:554`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/applycorrparams.cpp#L552-L563) in `applyCorrParams_Data` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
				else
				{
					if(A->name[0] == '/')
					{
						V->setDataSource(a, vit->streamId, DataSourceFile);
					}
					else
					{
						std::cerr << "Error: TAPELOG_OBS entry " << vit->filename << " for antenna " << A->name << " is of unrecognized form.  If it is actually a file, it must have a full path, starting with / ." << std::endl;
						++nError;
					}
				}
```

For a TAPELOG_OBS entry that is neither Mark5 nor Mark6, the code checks `A->name[0] == '/'` to decide whether it is a full-path file. The error message and the intent refer to `vit->filename`. An antenna name never starts with '/', so file entries always hit the error branch and `nError` is incremented. As a result, absolute-path file entries in the vex are rejected.

**When it goes wrong:** A vex TAPELOG_OBS / datastream entry that is an absolute file path, for an antenna with a vsns list.

**Suggested fix:** `if(vit->filename[0] == '/')`

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-5: basebandFiles[0] dereferenced on an empty vector in the 'multiple vsns' warning
<!-- review:issue VEX2DIFX-5 key=ab3f60cdec77 unit=vex2difx-params -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/src/corrparams.cpp:931`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L927-L940) in `DatastreamSetup::setkv / AntennaSetup::setkv` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	else if(key == "module" || key == "vsn")
	{
		if(dataSource == DataSourceModule)
		{
			std::cerr << "Warning: datastream " << difxName << " has multiple vsns assigned to it.  Only using the last one = " << value << " and discarding " << basebandFiles[0].filename << std::endl;
		}
		else if(dataSource != DataSourceUnspecified)
		{
			std::cerr << "Warning: datastream " << difxName << " had at least two kinds of data sources!: " << dataSourceNames[dataSource] << " and " << dataSourceNames[DataSourceFile] << std::endl;
			++nWarn;
		}
		dataSource = DataSourceModule;
		vsn = value;
	}
```

When a second `vsn` or `module` key is seen, the warning prints `basebandFiles[0].filename`. A module data source stores the VSN in `vsn` and never pushes to `basebandFiles`, so the vector is empty. This is undefined behaviour and usually a crash while printing a warning. The same code is in AntennaSetup. It should print the previous `vsn`.

**When it goes wrong:** A DATASTREAM or ANTENNA block with two `vsn=` or `module=` lines.

**Suggested fix:** Print `vsn` (the old value) instead of `basebandFiles[0].filename`.

**Same pattern at:** [`applications/vex2difx/src/corrparams.cpp:1449`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L1449)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-6: Last line of .v2d and old-style filelist is dropped when it has no trailing newline; overlong line loops forever
<!-- review:issue VEX2DIFX-6 key=7e2a6c05b9c7 unit=vex2difx-params -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/vex2difx/src/corrparams.cpp:2259`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L2256-L2262) in `CorrParams::load / loadBasebandFilelistOld` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	for(;;)
	{
		is.getline(s, MaxLineLength);
		if(is.eof())
		{
			break;
		}
```

`is.getline()` sets eofbit when it hits EOF after extracting characters. The loop then `break`s on `is.eof()` before tokenising that final line. A v2d whose last line (e.g. the closing `}` or a final `key=value`) lacks a newline silently loses it. A line longer than the buffer (4096 here, 1024 in the old filelist reader) sets failbit but not eofbit, so the loop never ends and keeps tokenising a stale buffer.

**When it goes wrong:** Editor-saved .v2d or filelist without a final newline; or a very long line, such as many `files=` entries on a line.

**Suggested fix:** Loop on `while(is.getline(s, N) || is.gcount() > 0)`, or use `std::getline` into a `std::string` and `while(...)` on its result.

**Same pattern at:** [`applications/vex2difx/src/corrparams.cpp:66`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L66)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-7: Token iterator advanced past end on truncated .v2d blocks
<!-- review:issue VEX2DIFX-7 key=58e68e78bd70 unit=vex2difx-params -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/src/corrparams.cpp:2322`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L2314-L2331) in `CorrParams::load` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
		else if(*i == "SETUP")
		{
			if(parseMode != PARSE_MODE_GLOBAL)
			{
				std::cerr << "Error: SETUP out of place." << std::endl;
				
				exit(EXIT_FAILURE);
			}
			++i;
			corrSetups.push_back(CorrSetup(*i));
			corrSetup = &corrSetups.back();
			++i;
			if(*i != "{")
			{
				std::cerr << "Error: SETUP" << corrSetup->corrSetupName << ": '{' expected." << std::endl;
				
				exit(EXIT_FAILURE);
			}
```

The block headers (SETUP, RULE, SOURCE, DATASTREAM, ANTENNA, ZOOM, OUTPUTBAND, EOP, COMMENT) do `++i; ... *i; ++i; *i` on `tokens` without checking for `end()`. A file that ends right after a keyword, or after a name, dereferences the end iterator. That is undefined behaviour and typically a crash instead of a parse error.

**When it goes wrong:** A .v2d that ends with `SETUP name` or just `ANTENNA`.

**Suggested fix:** Add a helper that checks `++i != tokens.end()` and otherwise prints an error and exits.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-8: CorrParams stream output prints nCore as nThread
<!-- review:issue VEX2DIFX-8 key=65a453b06941 unit=vex2difx-params -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`applications/vex2difx/src/corrparams.cpp:3730`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/corrparams.cpp#L3727-L3731) in `operator<<(ostream, CorrParams)` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	if(x.nCore > 0 && x.nThread > 0)
	{
		os << "nCore=" << x.nCore << std::endl;
		os << "nThread=" << x.nCore << std::endl;
	}
```

`os << "nThread=" << x.nCore` prints the wrong member. The echoed or saved parameters therefore show the wrong thread count.

**When it goes wrong:** Dumping CorrParams with nCore and nThread set to different values.

**Suggested fix:** `os << "nThread=" << x.nThread`

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-9: NULL antennaSetup dereferenced before the null check in writeJob
<!-- review:issue VEX2DIFX-9 key=cae7d56de506 unit=vex2difx-main -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** memory
- **Where:** [`applications/vex2difx/src/vex2difx.cpp:2517`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L2501-L2519) in `writeJob` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			antennaSetup = P->getAntennaSetup(antName);

			for(unsigned int ds = 0; ds < setup.nStream(); ++ds)
			{
				const VexStream &stream = setup.streams[ds];
				int v = setFormat(D, currDatastream, freqs, toneSets, mode, antName, startBand, setup, stream, corrSetup, P);
				if(v)
				{
					dd = D->datastream + currDatastream;

					// Get data from VEX/VexData, possibly revised by user v2d settings in applycorrparams.cpp
					dd->phaseCalIntervalMHz = setup.phaseCalIntervalMHz();
					dd->phaseCalBaseMHz = setup.phaseCalBaseMHz();
					dd->tcalFrequency = antenna->tcalFrequency;

					// Get data fields from v2d that are not part of VEX definition
					dd->phaseCalIntervalDivisor = antennaSetup->phaseCalIntervalDivisor;
					// FIXME: eventually zoom bands will migrate to the VexMode/VexSetup infrastructure.  until then, use antennaSetup directly
					if(antennaSetup)
```

`antennaSetup = P->getAntennaSetup(antName)` returns 0 when the .v2d has no ANTENNA block for the antenna and no DEFAULT block (corrparams.cpp:3087-3106). `dd->phaseCalIntervalDivisor = antennaSetup->phaseCalIntervalDivisor` dereferences it unconditionally, and the `if(antennaSetup)` test comes two lines later. `main()` at line 3348 and `writeJob` at line 2834 both treat NULL as a normal result. The cppcheck lead is real.

**When it goes wrong:** A .v2d that does not define an ANTENNA section for every antenna in the vex file, with no `ANTENNA DEFAULT`, and a stream with present channels.

**Suggested fix:** Move the `phaseCalIntervalDivisor` assignment inside `if(antennaSetup)`, and set a default (1) otherwise.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-10: Wrong loop bound when tweaking tInt: max2div computed but max5div used for both loops
<!-- review:issue VEX2DIFX-10 key=ede40cb6d42a unit=vex2difx-main -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/vex2difx/src/vex2difx.cpp:1617`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L1612-L1620) in `getConfigIndex` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			max5div = static_cast<int>(config->tInt/(5*floatSubintDurNS/1.0e9)) + 1;
			max2div = static_cast<int>(config->tInt/(2*floatSubintDurNS/1.0e9)) + 1;
			bestfractionaldiff = fabs(1.0 - (floatSubintDurNS/1.0e9)/config->tInt);
			for(int i = 0; i <= max5div; ++i)
			{
				for(int j = 0; j <= max5div; ++j)
				{
					double test_tint = (floatSubintDurNS/1.0e9)*pow(5.0,i)*pow(2.0,j);
					if(fabs(1.0 - (test_tint)/config->tInt) < bestfractionaldiff)
```

The inner loop over powers of 2 is bounded by `max5div` instead of `max2div`. The static analyser's 'max2div never read' lead confirms this. For small subints relative to tInt, `max5div` is about `tInt/(5*subint)` and `max2div` is about `tInt/(2*subint)`. The 2^j search range is therefore too short, and the tweaked tInt can be a worse approximation than possible. The `pow(5,i)*pow(2,j)` search is also not bounded by the real number of powers needed (log scale).

**When it goes wrong:** tweakIntTime=true with a tInt that is not an integer multiple of the subint (for example a subint of 0.1 s and a tInt of 1.7 s).

**Suggested fix:** Change the inner loop to `for(int j = 0; j <= max2div; ++j)`.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-11: zoomFreqDestId indexed by a zoom band index instead of a zoom frequency index
<!-- review:issue VEX2DIFX-11 key=4cad864276ff unit=vex2difx-main -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/vex2difx/src/vex2difx.cpp:1258`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L1252-L1261) in `populateBaselineTable` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
								if(n2 == 0)
								{
									//still no dice? Try same sideband zoom bands of datastream 2
									n2 = DifxDatastreamGetZoomBands(D->datastream+ds2, freqId, a2p, a2c);
									if(n2 > 0)
									{
										destFreqId2 = D->datastream[ds2].zoomFreqDestId[a2c[0]];
										zoom2 = true;
									}
								}
```

`DifxDatastreamGetZoomBands` returns zoom band indices in `a2c[]`; each zoom freq can have 1-2 bands (`zoomBandFreqId` maps band to freq). They are used here to index `zoomFreqDestId[]`, which is indexed by zoom frequency. Every other zoom lookup uses the freq loop index f2 (lines 1111, 1135, 1282). With dual-pol zooms, a2c[0] exceeds the frequency index. The wrong destFq (or an out-of-range read) is then used for the baseline's destination frequency. `destFreqId2` also feeds the L/U destination swap at line 1307.

**When it goes wrong:** Zoom band on antenna 1 matched to an identical (same freq/bw/sideband) zoom on antenna 2 when antenna 2 has more than one pol per earlier zoom freq, or when destination frequencies differ per zoom.

**Suggested fix:** Loop f2 over `ds2.zoomFreqId` to find the matching zoom frequency, as in the other branches, and use `zoomFreqDestId[f2]`.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-12: Multi-config jobs: assert(D->nDatastream == 0) and datastream search restart per config
<!-- review:issue VEX2DIFX-12 key=8ec86f368de2 unit=vex2difx-main -->

- **Status:** open
- **Severity:** major · **Confidence:** low · **Category:** logic
- **Where:** [`applications/vex2difx/src/vex2difx.cpp:2374`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L2373-L2394) in `writeJob` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
		// iterate over all antennas, making sure all recorded bands are allocated and all utilized datastreams populated
		assert(D->nDatastream == 0);
		for(std::map<std::string,VexSetup>::const_iterator it = mode->setups.begin(); it != mode->setups.end(); ++it)
		{
			const std::string &antName = it->first;
			const VexSetup &setup = it->second;

			// do some prodding, any antenna
			for(unsigned int ds = 0, startBand = 0; ds < setup.nStream(); ++ds)
			{
				const VexStream &stream = setup.streams[ds];
				// the zero below is just to provide a legal slot to do some prodding
				setFormat(D, 0, freqs, toneSets, mode, antName, startBand, setup, stream, corrSetup, P);
				startBand += stream.nRecordChan;
			}

			// for antenna in job go ahead and populate all datastreams
			if(find(J.jobAntennas.begin(), J.jobAntennas.end(), antName) == J.jobAntennas.end())
			{
				continue;
			}

```

`D->nDatastream` is zeroed once (line 2302), but the per-config loop asserts it is 0 on every iteration and then increments it. A job with more than one config (different vex modes in one corrSetup, which `genJobGroups` allows when `singleSetup` is false) trips the assert, or with NDEBUG continues. In that case the datastream search at line 2484 starts again at datastream 0 and uses `D->datastream[currDatastream]` for the second config instead of that config's datastreams. The result would be wrong zoom, clock-offset and loOffset assignments. I did not trace whether other code prevents multiple configs per job.

**When it goes wrong:** A vex with two modes whose scans fall in the same job group (the default singleSetup=false).

**Suggested fix:** Reset or offset the datastream index per config, and search from the config's first datastream in the post-processing loop.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-13: Integer division in minimum read-size check gives wrong subint when dataBufferFactor < nDataSegments
<!-- review:issue VEX2DIFX-13 key=629ce6baa2d1 unit=vex2difx-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** integer
- **Where:** [`applications/vex2difx/src/vex2difx.cpp:1560`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L1558-L1563) in `getConfigIndex` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			if(P->tweakIntTime)
			{
				while(((config->subintNS*1.0e-9)*dataRate/8.0)*(D->dataBufferFactor/D->nDataSegments) < P->minReadSize && config->subintNS <= 510000000)
				{
					config->subintNS *= 2;
				}
```

`(D->dataBufferFactor/D->nDataSegments)` is integer division, unlike `readSize` elsewhere (lines 1501, 1544, 1555), which multiplies in floating point first. If the ratio is not an integer (for example factor 32 and 5 segments), it truncates and the loop doubles subintNS more than needed. If the factor is smaller than the segment count, the product is 0, the condition is always true, and subintNS doubles up to about 1 s.

**When it goes wrong:** tweakIntTime=true, an automatic subint choice, a small read size, and dataBufferFactor/nDataSegments not an integer.

**Suggested fix:** Use `*D->dataBufferFactor/D->nDataSegments` (multiply first, as in readSize at line 1555).

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-14: Unchecked realloc results in fixDatastreamTable; also dataFormat string appended with sprintf without a size check
<!-- review:issue VEX2DIFX-14 key=bf7825d9432f unit=vex2difx-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/src/vex2difx.cpp:1859`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L1856-L1860) in `fixDatastreamTable` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
					char *p;

					p = ds->dataFormat + strlen(ds->dataFormat);
					sprintf(p, ":%d", 999-r);
				}
```

The padding code appends `:%d` (up to 4 chars) per missing channel to `ds->dataFormat` (sized DIFXIO_FORMAT_LENGTH) with `sprintf` and no bounds check. Padding up to 2^n channels can add dozens of entries. A long format string such as VDIF with many threads, plus many padded channels, can overflow the fixed buffer. The nine `realloc` calls also overwrite the original pointer without a NULL check; failure gives a NULL dereference on the next store.

**When it goes wrong:** A non-power-of-2 number of recorded channels with a long dataFormat string, for example VDIF with a thread list and a 6- or 12-channel mode.

**Suggested fix:** Use `snprintf(p, DIFXIO_FORMAT_LENGTH - (p - ds->dataFormat), ...)`, check the remaining space, and check each realloc.

**Same pattern at:** [`applications/vex2difx/src/vex2difx.cpp:1810`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L1810), [`applications/vex2difx/src/vex2difx.cpp:1829`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vex2difx.cpp#L1829)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-15: Flag generation compares JOB_STOP event time with mjdStart instead of mjdStop
<!-- review:issue VEX2DIFX-15 key=bd43de75cbbf unit=vex2difx-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/vex2difx/src/job.cpp:264`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/job.cpp#L252-L271) in `Job::generateFlagFile` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
		else if(e->eventType == Event::JOB_START)
		{
			if(fabs(e->mjd - mjdStart) < 0.5/86400.0)
			{
				for(unsigned int antId = 0; antId < nAnt; ++antId)
				{
					flagMask[antId] &= ~JobFlag::JOB_FLAG_TIME;
				}
			}
		}
		else if(e->eventType == Event::JOB_STOP)
		{
			if(fabs(e->mjd - mjdStart) < 0.5/86400.0)
			{
				for(unsigned int antId = 0; antId < nAnt; ++antId)
				{
					flagMask[antId] |= JobFlag::JOB_FLAG_TIME;
				}
			}
		}
```

The JOB_STOP branch tests `fabs(e->mjd - mjdStart)`, a copy-paste of the JOB_START test, so it should compare against `mjdStop`. JOB_STOP events for this job are never recognised, and a previous job's JOB_STOP that coincides with this job's start can wrongly set JOB_FLAG_TIME on all antennas. Which of the two occurs depends on event order at equal MJD.

**When it goes wrong:** Consecutive jobs sharing a boundary time (the usual case when jobs are split at a scan or media break).

**Suggested fix:** Use `fabs(e->mjd - mjdStop) < 0.5/86400.0` in the JOB_STOP branch.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-16: Fractional seconds silently dropped in ISO/VLBA time strings
<!-- review:issue VEX2DIFX-16 key=4ccb247fd5ff unit=vex2difx-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** units
- **Where:** [`applications/vex2difx/src/parserhelp.cpp:291`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/parserhelp.cpp#L288-L310) in `parseTime` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	snprintf(str, TimeLength, "%s", timeStr.c_str());

	// Test for ISO 8601
	p = strptime(str, "%FT%T", &tm);
	if(!p)
	{
		//Test for VLBA-like
		p = strptime(str, "%Y%b%d-%T", &tm);
	}
	if(!p)
	{
		//Test for Vex
		p = strptime(str, "%Yy%jd%Hh%Mm%Ss", &tm);

#ifdef __NOAPPLE__
		// This no longer seems to be neceesary for OSX
		tm.tm_mday = tm.tm_yday+1; // mktime not guaranteed to pick up dayno
#endif
	}
	if(p)
	{
		return mktime(&tm)/86400.0 + MJD_UNIX0;
	}
```

The documented formats include `2009-03-08T12:34:56.121` and `2009MAR08-12:34:56.121`. `strptime` returns a non-NULL pointer after `%T`, leaving `.121` unconsumed. The code never inspects the remaining text and returns `mktime(&tm)`. Fractional seconds are truncated, so job start or stop times given with sub-second precision are off by up to 1 s. Trailing garbage is also accepted.

**When it goes wrong:** A .v2d `mjdStart=2024-03-08T12:34:56.5`, or any time with a fractional part.

**Suggested fix:** After a successful strptime, parse a following `.digits` into a fraction and add it to the result, and reject other trailing characters.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-17: vexpeek dereferences streams[0] and a possibly NULL mode without checks
<!-- review:issue VEX2DIFX-17 key=d9c279379a4c unit=vex2difx-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** memory
- **Where:** [`applications/vex2difx/src/vexpeek.cpp:133`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vexpeek.cpp#L127-L135) in `antennaSummary` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
				const VexMode *M = V->getModeByDefName(scan->modeDefName);
				if(M)
				{
					const VexSetup *S = M->getSetup(it->first);
					if(S)
					{
						af[it->first] = VexStream::DataFormatNames[S->streams[0].format];
					}
				}
```

`S->streams[0].format` is read without checking `S->streams.empty()`. A setup lacking a format or stream definition gives undefined behaviour. `scanFreqs` (line 265) and `scan2List` (line 327) also dereference `V->getModeByDefName(...)` without checking for NULL, although `antennaSummary` and `totalDiskUsageGB` do check. `main` also uses `V` after `loadVexFile` without a NULL check (line 592).

**When it goes wrong:** A vex file with a scan referencing an undefined mode, or a setup with no stream or format, run with -f, --scanfreqs or --scans2.

**Suggested fix:** Check `!S->streams.empty()` and `if(!mode) continue;`, and check V for NULL.

**Same pattern at:** [`applications/vex2difx/src/vexpeek.cpp:265`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vexpeek.cpp#L265), [`applications/vex2difx/src/vexpeek.cpp:327`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vexpeek.cpp#L327), [`applications/vex2difx/src/vexpeek.cpp:592`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/vexpeek.cpp#L592)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-18: Shelves::load drops last line without trailing newline and loops forever on over-long lines
<!-- review:issue VEX2DIFX-18 key=41870bdb7ebb unit=vex2difx-main -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/vex2difx/src/shelves.cpp:43`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/src/shelves.cpp#L40-L48) in `Shelves::load` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	for(int lineNum = 1; ; ++lineNum)
	{
		is.getline(s, 1024);
		if(is.eof())
		{
			break;
		}
		for(int i = 0; s[i]; ++i)
		{
```

`is.getline(s, 1024)` followed by `if(is.eof()) break;` discards a final line that has no newline (eof is set together with valid data). If a line is 1023 characters or longer, getline sets failbit but not eofbit. Every later getline then fails immediately without eof, so the loop never ends.

**When it goes wrong:** A .shelf file whose last line lacks a newline (that module's shelf is lost), or a very long line or binary file (infinite loop).

**Suggested fix:** Use `while(std::getline(is, line))` with a std::string.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-19: Negative VEX tone indices never converted: unsigned compared with < 0
<!-- review:issue VEX2DIFX-19 key=36d2c91b610a unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** integer
- **Where:** [`applications/vex2difx/vexdatamodel/vex_channel.cpp:59`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_channel.cpp#L54-L64) in `VexChannel::selectTones` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
		std::vector<unsigned int>::iterator it;

		// Here what we do is turn negative tone indices (i.e., counting from end of band) to positive ones
		for(it = tones.begin(); it != tones.end(); ++it)
		{
			if(*it < 0)
			{
				*it = tonesInBand + *it;	// For 8 tones: -1 -> 7, -2 -> 6, ...
			}
		}
		sort(tones.begin(), tones.end());
```

`tones` is a std::vector<unsigned int>, so `*it < 0` is always false (the compiler warns about this). The conversion of negative tone indices (counting from the end of the band) to positive ones is therefore dead code. A negative index stored in the unsigned vector stays as a huge value (e.g. 4294967295 for -1). The sort then places it last, and it is later used as a tone index.

**When it goes wrong:** A VEX PHASE_CAL_DETECT line with negative tone numbers (e.g. -1, -2), used with the ToneSelectionVex option.

**Suggested fix:** Use a signed temporary: `int t = static_cast<int>(*it); if(t < 0) *it = tonesInBand + t;`, or store tone indices as int.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_channel.cpp:43`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_channel.cpp#L43), [`applications/vex2difx/vexdatamodel/vex_channel.cpp:49`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_channel.cpp#L49)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-20: getAntennaStopMJD never updates 'latest', returns about -1e9 for unknown antenna
<!-- review:issue VEX2DIFX-20 key=7204bed98b8a unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/vex2difx/vexdatamodel/event.cpp:118`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/event.cpp#L100-L119) in `getAntennaStopMJD` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
double getAntennaStopMJD(const std::list<Event> &events, const std::string &name)
{
	if(events.empty())
	{
		return 0;
	}

	double latest = -1e9;

	for(std::list<Event>::const_iterator e = events.begin(); e != events.end(); ++e)
	{
		if(e->eventType == Event::ANTENNA_STOP && e->name == name)
		{
			return e->mjd;
		}
	}

	// if antenna is not represented, return something 1 day later than the last event just to be inclusive
	return latest + 1.0;
}
```

The loop only looks for an ANTENNA_STOP event for the named antenna. `latest` is initialised to -1e9 and never updated, so when no event matches, the function returns -1e9+1. The comment promises 'one day later than the last event', and getAntennaStartMJD does the mirror-image job correctly. The antenna would then be treated as having stopped long before the observation.

**When it goes wrong:** Calling getAntennaStopMJD for an antenna that has no ANTENNA_STOP event in the list.

**Suggested fix:** Inside the loop add `if(e->mjd > latest) latest = e->mjd;` before the antenna-specific check.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-21: Unchecked fopen result is passed to fprintf
<!-- review:issue VEX2DIFX-21 key=85fd9cc21a7d unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** error-handling
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:2513`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L2506-L2521) in `loadModes (mode/antenna setup loop)` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
					if(antModeIncompleteFile == 0)
					{
						antModeIncompleteFile = fopen(antModeIncompleteFilename, "w");
						if(antModeIncompleteFile == 0)
						{
							std::cerr << "Error: cannot open " << antModeIncompleteFilename << " for write." << std::endl;
						}
						fprintf(antModeIncompleteFile, 
							"An entry is made below for each combination of antenna and mode in which\n"
							"minimal critical information ($FREQ, $BBC, and $IF) are not linked.  These\n"
							"antenna/mode combinations will not be configured for correlation.  Note that\n"
							"this situation can arise for legitimate reasons, but it might be worth\n"
							"inspecting this list for anything that is not expected.\n\n");
					}
					
					fprintf(antModeIncompleteFile, "%d : Incomplete description for antenna %s in mode %s\n", nIncomplete, antDefName, modeDefName);
```

If fopen fails, an error is printed but execution continues to `fprintf(antModeIncompleteFile, ...)`, which dereferences NULL. The next line, 2521, then writes to the same NULL file again.

**When it goes wrong:** reportIncompleteModes is set and the incomplete-modes file cannot be created (read-only directory, permissions), and an antenna/mode with an incomplete setup exists.

**Suggested fix:** After the failed fopen, either exit or disable reporting, and guard both fprintf calls with `if(antModeIncompleteFile)`.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vexload.cpp:2521`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L2521)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-22: Off-by-one bounds checks in getEOP and getExtension
<!-- review:issue VEX2DIFX-22 key=4f5ee644c2df unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_data.cpp:618`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L616-L650) in `VexData::getEOP` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
const VexEOP *VexData::getEOP(unsigned int num) const
{
	if(num > nEOP())
	{
		return 0;
	}

	return &eops[num];
}

void VexData::addEOP(const VexEOP &e)
{
	VexEOP *E;

	E = newEOP();
	*E = e;
}


VexExtension *VexData::newExtension()
{
	extensions.push_back(VexExtension());

	return &extensions.back();
}

const VexExtension *VexData::getExtension(unsigned int num) const
{
	if(num > nExtension())
	{
```

The guard is `num > nEOP()` instead of `>=`. When num == nEOP(), the function returns a pointer one past the end of the vector instead of NULL. The other getters (getSource, getScan, getAntenna) correctly use `>=`.

**When it goes wrong:** A caller looping or probing with index == nEOP() or nExtension(), then dereferencing the returned pointer.

**Suggested fix:** Change both comparisons to `num >= nEOP()` and `num >= nExtension()`.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_data.cpp:644`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L644)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-23: Format range check allows format == NumDataFormats (out-of-bounds name lookup)
<!-- review:issue VEX2DIFX-23 key=302383440c79 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_stream.cpp:581`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_stream.cpp#L581-L586) in `VexStream::snprintDifxFormatName` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	if(format < 0 || format > NumDataFormats)
	{
		std::cerr << "Developer error: VexStream::snprintDifxFormatName: format has illegal value" << std::endl;
		std::cerr << "VexStream =" << *this << std::endl;

		exit(EXIT_FAILURE);
```

The test is `format > NumDataFormats`. The value NumDataFormats itself is accepted, and it then indexes DataFormatNames[format], one past the end of the table. The sibling check in operator<< at line 704 correctly uses `<`.

**When it goes wrong:** A stream whose format is the NumDataFormats sentinel, for example uninitialised or a failed parse.

**Suggested fix:** Use `format >= NumDataFormats`.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-24: cloneStreams reads streams[0] without checking the stream list is non-empty, and does not guard copies <= 0
<!-- review:issue VEX2DIFX-24 key=4648d8518a9d unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_data.cpp:1108`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1100-L1119) in `VexData::cloneStreams` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			int nrc;

			if(it->second.streams.size() == 1 && it->second.streams[0].nRecordChan % copies == 0)
			{
				nrc = it->second.streams[0].nRecordChan/copies;
			}
			else
			{
				nrc = it->second.streams[0].nRecordChan;
			}
			it->second.streams.resize(copies);
			it->second.streams[0].nRecordChan = nrc;
			if(copies > 1)
			{
				for(int c = 1; c < copies; ++c)
				{
					it->second.streams[c] = it->second.streams[0];
					it->second.streams[c].nRecordChan = nrc;
				}
			}
```

In the else branch, `streams[0].nRecordChan` is read even when streams is empty, which is undefined behaviour. `% copies` divides by zero if copies is 0. After resize(copies), `streams[0]` is invalid if copies <= 0.

**When it goes wrong:** A v2d option requesting 0 copies, or a setup with no streams.

**Suggested fix:** Validate `copies > 0 && !streams.empty()` at the top and exit with an error message otherwise.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-25: VexMode::getBits dereferences setups.begin() on an empty map
<!-- review:issue VEX2DIFX-25 key=86db796bfd29 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_mode.cpp:128`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_mode.cpp#L125-L129) in `VexMode::getBits` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
int VexMode::getBits() const
{
	static int firstTime = 1;
	unsigned int nBit = setups.begin()->second.getBits();
	std::map<std::string,VexSetup>::const_iterator it;
```

`setups.begin()->second` is evaluated before checking whether setups is empty. A mode with no antenna setups gives undefined behaviour. removeAntenna prunes empty modes, but modes with no setups can still exist at load time.

**When it goes wrong:** A VEX mode defined for which no antenna has a complete setup.

**Suggested fix:** Return 0 if setups.empty().

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-26: VexSetup::getMinBits and getLowestSampleRate let a zero value override a valid minimum
<!-- review:issue VEX2DIFX-26 key=e0d39048036e unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/vex2difx/vexdatamodel/vex_setup.cpp:295`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_setup.cpp#L285-L336) in `VexSetup::getMinBits` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
unsigned int VexSetup::getMinBits() const
{
	unsigned int nBit = 0;

	for(std::vector<VexStream>::const_iterator it = streams.begin(); it != streams.end(); ++it)
	{
		if(nBit == 0 && it->nBit > 0)
		{
			nBit = it->nBit;
		}
		else if(it->nBit < nBit)
		{
			nBit = it->nBit;
		}
	}

	return nBit;
}

unsigned int VexSetup::getMaxBits() const
{
	unsigned int nBit = 0;

	for(std::vector<VexStream>::const_iterator it = streams.begin(); it != streams.end(); ++it)
	{
		if(it->nBit > nBit)
		{
			nBit = it->nBit;
		}
	}
```

In the else-if branch, a later stream with nBit == 0 (or sampRate == 0) is smaller than the current minimum, so it replaces the valid value with 0. The result is that the 'min' becomes 0 when any stream is unset. VexMode::getMinBits and the zero-skipping logic elsewhere assume that zero means 'unknown' and should be ignored.

**When it goes wrong:** A setup with one stream with nBit set and another with nBit still 0, or sampRate not yet set.

**Suggested fix:** Add `it->nBit > 0 &&` to the else-if (and `it->sampRate > 0.0 &&` in getLowestSampleRate).

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_setup.cpp:330`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_setup.cpp#L330)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-27: roundSeconds can produce a fractional day of exactly 1.0 (mjd+1) and ignores negative inputs
<!-- review:issue VEX2DIFX-27 key=5391c38df4b5 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** units
- **Where:** [`applications/vex2difx/vexdatamodel/vex_utility.cpp:86`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_utility.cpp#L81-L89) in `roundSeconds` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
double roundSeconds(double mjd)
{
	int intmjd, intsec;

	intmjd = static_cast<int>(mjd);
	intsec = static_cast<int>((mjd - intmjd)*86400.0 + 0.5);

	return intmjd + intsec/86400.0;
}
```

The code rounds with a 32-bit `int` and `+0.5`. When the fractional part is within 0.5 s of the day end, intsec becomes 86400 and the result is intmjd + 1.0. That value is correct, so this is only an inelegant pattern. The same `static_cast<int>(x+0.5)` pattern is used in the event printing and in dataFrameSize (vex_stream.cpp:658), where a very large sampRate could overflow int.

**When it goes wrong:** Large sample rates with many channels in dataFrameSize for LBA formats; otherwise benign.

**Suggested fix:** Use lround() and 64-bit arithmetic for the frame-size computation.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_stream.cpp:658`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_stream.cpp#L658)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-28: Lexer aborts the whole parse on any comment or token longer than 128 characters
<!-- review:issue VEX2DIFX-28 key=815ea51ebfb3 unit=vex-parser -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/vex2difx/vex/vex.yy.l:31`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex.yy.l#L31-L34) in `yylex (NEWSTR macro, <LINE> comment rule)` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```
#define NEWSTR(ptr,from)	{ if(strlen(from) > 128) {\
				    yyerror("string too long"); }\
				  if (NULL == (ptr = strdup(from)) ) { \
 				    yyerror("out of memory");} }
```

NEWSTR calls yyerror() when strlen(from) > 128, and yyerror() calls exit(1) (vex_parse.y:2108-2111). It is applied to every NAME and to whole `*` comment lines (vex.yy.l:88). quote() imposes the same limit on quoted strings (vex.yy.l:569). Any VEX file with a long comment line, long exper_description or long quoted value therefore terminates vex2difx with a fatal error instead of being parsed. Literal blocks are not limited, so the limit is inconsistent. The limit protects no fixed buffer, because the string is strdup'd.

**When it goes wrong:** A VEX file with a `* ...` comment line of more than 128 characters, for example a long scheduler comment or a long exper_description string.

**Suggested fix:** Remove the 128-character limit, or raise it to a large value. Comments in particular should never be fatal.

**Same pattern at:** [`applications/vex2difx/vex/vex.yy.l:88`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex.yy.l#L88), [`applications/vex2difx/vex/vex.yy.l:569`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex.yy.l#L569)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-29: fget_literal copies literal text into a caller buffer with no size and leaves it unterminated for empty lines
<!-- review:issue VEX2DIFX-29 key=b660cfabee04 unit=vex-parser -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vex/vexf.c:988`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vexf.c#L983-L988) in `fget_literal / fget_literal_st` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  save_ptr=get_a_literal(save_ptr,&string2);
  
  /* How many characters do we have. */
  count = strlen(string2);
  if(count!=0)
    field_copy(string,count+1,string2);
```

fget_literal passes count+1 as the destination length to field_copy, so the copy is never truncated and the caller's buffer must hold the whole line. The API gives it no way to say how big the buffer is. When count==0 nothing is written, so the caller's string is not terminated and keeps stale contents. fget_literal also dereferences save_ptr via get_a_literal() (vex_get.c:1259) without checking for NULL, so calling it before a successful fget_*lowl crashes. fget_literal_st has the same missing-terminator and NULL-pointer problems (lines 1032-1036).

**When it goes wrong:** A literal line longer than the caller's buffer, an empty literal line, or a call before any literal has been fetched.

**Suggested fix:** Always write a terminator, `string[0]=0` when count==0. Add a buffer-length argument, or at least check save_ptr!=NULL before get_a_literal.

**Same pattern at:** [`applications/vex2difx/vex/vexf.c:1032`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vexf.c#L1032), [`applications/vex2difx/vex/vexf.c:1035`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vexf.c#L1035)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-30: create_station passes possibly NULL optional fields to strdup
<!-- review:issue VEX2DIFX-30 key=c486e22a248b unit=vex-parser -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vex/vex_put.c:535`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex_put.c#L531-L546) in `create_station` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
create_station(char *str, char *str2, char *str3, char *str4,
	       char *str5, char *str6, char *str7, char *str8,
	       char *str9)
{
  string[0] = (char *)strdup(str);
  string[1] = (char *)strdup(str2);
  string[2] = (char *)strdup(str3);
  string[3] = (char *)strdup(str4);
  string[4] = (char *)strdup(str5);
  string[5] = (char *)strdup(str6);
  string[6] = (char *)strdup(str7);
  string[7] = (char *)strdup(str8);
  string[8] = (char *)strdup(str9);
  q_list=NULL;

}
```

All nine arguments are strdup'd unconditionally. In VEX the station start/stop/start_pos, pass and sector fields are optional: make_station treats pass as NULL for VEX2, and create_station_drive_list accepts empty fields. A caller passing NULL for an unused field crashes in strdup(NULL). create_source2 stores the caller's str2 and str3 pointers via make_dvalue without copying (lines 498 and 502), so the VEX data holds pointers to caller-owned memory.

**When it goes wrong:** Calling create_station with NULL for an optional argument such as pass or sector. A VEX writer would do this for VEX2 stations.

**Suggested fix:** Use a helper like `x && *x ? strdup(x) : NULL`. strdup the values in create_source2.

**Same pattern at:** [`applications/vex2difx/vex/vex_put.c:498`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex_put.c#L498), [`applications/vex2difx/vex/vex_put.c:607`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex_put.c#L607)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-31: print_vex does not check fopen and print_svalue passes signed chars to ctype functions
<!-- review:issue VEX2DIFX-31 key=279952a7d04e unit=vex-parser -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/vex2difx/vex/print_vex.c:33`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/print_vex.c#L31-L37) in `print_vex / print_svalue` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
  if(filename) /* Check to see if create_vex() set this to 1 */
    {               /* Found in vex_put.c source                  */
      fp=fopen(filename,"w");
    }
  else
    fp=stdout;
  print_lowl(vex->version);
```

fp=fopen(filename,"w") is never checked. If the file cannot be created, every fprintf(fp,...) writes through a NULL FILE* and create_vex then calls fclose(fp). The result is a crash instead of an error. In print_svalue (lines 274, 287 and 314), isgraph()/isprint() receive a plain char, which is undefined for negative values, so UTF-8 bytes in names behave inconsistently. `x%02x` of a signed char also prints `ffffffe9` instead of `e9`, which the lexer's \x handling then decodes wrongly.

**When it goes wrong:** Writing a VEX file to an unwritable path, or writing a name containing non-ASCII bytes.

**Suggested fix:** Check fp==NULL and report the error. Cast to unsigned char in ctype calls and the %02x argument.

**Same pattern at:** [`applications/vex2difx/vex/print_vex.c:274`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/print_vex.c#L274), [`applications/vex2difx/vex/print_vex.c:314`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/print_vex.c#L314)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-32: quote() ignores malloc/realloc failure
<!-- review:issue VEX2DIFX-32 key=c897ac3a27f8 unit=vex-parser -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** error-handling
- **Where:** [`applications/vex2difx/vex/vex.yy.l:558`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vex/vex.yy.l#L479-L560) in `quote` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```
  buffer = malloc(ALLOC_SIZE);
  max_size = ALLOC_SIZE;
  inch=input();
  count=0;
  while(inch != EOF && inch != '"' && inch != '\n') {
    if(inch=='\\') {
      inch=input();
      ch=0;
      switch (inch) {
      case '\n':
	lines++;
	inch=input();
	break;
      case 'b':
	inch='\b';
	break;
      case 't':
	inch='\t';
	break;
      case 'n':
	inch='\n';
	break;
      case 'v':
	inch='\v';
	break;
      case 'f':
	inch='\f';
	break;
      case 'r':
	inch='\r';
```

The initial malloc (line 479) and the growth realloc (line 558) are not checked, although lit() checks its equivalents. Unlike lit(), a failed realloc also loses the old buffer. The string is capped at 128 characters by the later check at line 569, but only after the loop has finished. A very long unterminated quoted string on one line therefore grows the buffer first, and the realloc result is written to without a NULL check.

**When it goes wrong:** Out of memory, or a multi-megabyte quoted string on one line.

**Suggested fix:** Check for NULL and call yyerror("out of memory"). Stop the loop as soon as count exceeds the limit.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-33: Phase-cal tone weeding compares MHz with Hz, so tones are never removed
<!-- review:issue VEX2DIFX-33 key=165eadb7f0bc unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** units
- **Where:** [`applications/vex2difx/vexdatamodel/vex_setup.cpp:170`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_setup.cpp#L167-L177) in `VexSetup::setPhaseCalInterval` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			for(std::vector<unsigned int>::iterator tit = it->tones.begin(); tit != it->tones.end(); )
			{
				float toneFreq = (*tit) * phaseCalIntervalMHz + phaseCalBaseMHz();
				if (toneFreq > it->bbcBandwidth)
				{
					tit = it->tones.erase(tit);
				}
				else
				{
					++tit;
				}
```

`toneFreq` is computed in MHz (`tone*phaseCalIntervalMHz + phaseCalBaseMHz()`), but it is compared with `it->bbcBandwidth`, which is in Hz (see vex_channel.h:42, where selectTones uses `bbcBandwidth*1.0e-6`). The test `toneFreq > bbcBandwidth` is therefore essentially never true. Tones that fall outside the band are kept after the user changes the phase-cal interval or base. The same mistake is in setPhaseCalBase.

**When it goes wrong:** A v2d that overrides the phase-cal interval or base for an antenna, so the VEX tone indices no longer fit in the band.

**Suggested fix:** Compare in the same units: `if(toneFreq > it->bbcBandwidth*1.0e-6)`.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_setup.cpp:203`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_setup.cpp#L203)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-34: parseFormatString reads uninitialised regmatch_t in the fall-through branch
<!-- review:issue VEX2DIFX-34 key=f8eab6e895d1 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`applications/vex2difx/vexdatamodel/vex_stream.cpp:482`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_stream.cpp#L474-L486) in `VexStream::parseFormatString` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	else
	{
		// of form <fmt>
		format = stringToDataFormat(formatName);
		if(format == NumDataFormats)
		{
			return false;
		}
		singleThread = isSingleThreadVDIF(formatName.substr(0, match[1].rm_eo));
		setVDIFSubformat(formatName);

		return true;
	}
```

In the final else branch, no regex has matched, so `match[]` holds uninitialised stack data (`regexec` does not fill it on failure). `formatName.substr(0, match[1].rm_eo)` uses that garbage. `singleThread` is then computed from an arbitrary prefix of the string. Bare names such as VDIFC and VDIFD are not in DataFormatNames, so they reach this branch. Their `singleThread` flag, which drives the INTERLACEDVDIF output, is unreliable.

**When it goes wrong:** A format string like "VDIFC" or "VDIFD" (or INTERLACEDVDIFC) with no size or bit suffix.

**Suggested fix:** Use `singleThread = isSingleThreadVDIF(formatName);`.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-35: LBA/S2 dataFrameSize overflows 32-bit int
<!-- review:issue VEX2DIFX-35 key=b1e48f065e7c unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** integer
- **Where:** [`applications/vex2difx/vexdatamodel/vex_stream.cpp:658`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_stream.cpp#L655-L659) in `VexStream::dataFrameSize` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	case FormatS2:
	case FormatLBAVSOP:
	case FormatLBASTD:
		s = 4096 + 10*nBit*nextPowerOf2(nRecordChan)*static_cast<int>(sampRate+0.5)/8;
		break;
```

`10*nBit*nextPowerOf2(nRecordChan)*static_cast<int>(sampRate+0.5)/8` is computed entirely in `int`, and sampRate is in Hz. With 64e6 samples/s, 2 bits and 2 channels, the product is 2.56e9 and overflows. The frame size then comes out wrong or negative, and this value feeds the DiFX frame-size metadata. The multiplication is also done before the division by 8.

**When it goes wrong:** LBA/S2 stream with sampRate*nBit*nChan*10 > 2^31 (e.g. 64 Msps, 2 bit, 2-4 channels).

**Suggested fix:** Use `int64_t`/`long long` for the product, or compute `10LL*nBit*nextPowerOf2(nRecordChan)*llround(sampRate)/8`.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-36: swapPolarization indexes subbands[] with possibly unset subbandId (-1)
<!-- review:issue VEX2DIFX-36 key=732be96272ff unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_mode.cpp:415`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_mode.cpp#L412-L417) in `VexMode::swapPolarization` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			// reassign subband index for each channel
			for(std::vector<VexChannel>::iterator cit = it->second.channels.begin(); cit != it->second.channels.end(); ++cit)
			{
				char origPol = subbands[cit->subbandId].pol;
				cit->subbandId = addSubband(cit->bbcFreq, cit->bbcBandwidth, cit->bbcSideBand, swapPolarizationCode(origPol));
			}
```

`subbandId` defaults to -1 ("unset", vex_channel.h:40), and VexSetup::hasDuplicateSubbands explicitly allows negative ids. Here `subbands[cit->subbandId]` is used without a range check, giving an out-of-bounds read of the vector. The result is then passed to `swapPolarizationCode`, which calls exit() on garbage. Because `addSubband` can also reallocate `subbands`, the lookup must be re-evaluated per channel.

**When it goes wrong:** An antenna with a channel whose subband was never assigned (subbandId < 0) and swappol enabled for that antenna.

**Suggested fix:** Skip channels with `subbandId < 0 || subbandId >= subbands.size()` (or report an error).

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-37: selectTones: tonesInBand computed from a truncated, possibly negative difference
<!-- review:issue VEX2DIFX-37 key=1bf1198c20a1 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** integer
- **Where:** [`applications/vex2difx/vexdatamodel/vex_channel.cpp:43`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_channel.cpp#L39-L50) in `VexChannel::selectTones` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	if(bbcSideBand == 'U')
	{
		unsigned int m = static_cast<int>( (bbcFreq + epsilonHz)*1.0e-6/toneIntervalMHz );
		firstToneMHz = (m+1)*toneIntervalMHz + toneBaseMHz;
		tonesInBand = static_cast<int>((bbcFreq + bbcBandwidth)*1.0e-6 - firstToneMHz)/toneIntervalMHz + 1;
	}
	else
	{
		unsigned int m = static_cast<int>( (bbcFreq - epsilonHz)*1.0e-6/toneIntervalMHz );
		firstToneMHz = m*toneIntervalMHz + toneBaseMHz;
		tonesInBand = static_cast<int>(firstToneMHz - (bbcFreq - bbcBandwidth)*1.0e-6)/toneIntervalMHz + 1;
	}
```

The `static_cast<int>` wraps only the MHz difference, which is then divided by the float interval and assigned to an `unsigned int`. When the first tone lies beyond the band edge the difference is negative. A difference in (-1, 0) MHz truncates to 0, giving `tonesInBand = 1`, so a tone outside the band is claimed. A large negative value gives a negative float converted to unsigned, which is undefined behaviour. The difference is also truncated to integer MHz before division, so counts can be off for fractional intervals.

**When it goes wrong:** A band narrower than the tone spacing, or a first tone just outside the band edge, with a tone selection mode other than VEX.

**Suggested fix:** Compute `double n = floor(diff/toneIntervalMHz) + 1;` and set `tonesInBand = n > 0 ? n : 0`.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_channel.cpp:49`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_channel.cpp#L49)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-38: recordChanAbsent/recordChanIgnore divide by nRecordChan and can index past threads
<!-- review:issue VEX2DIFX-38 key=3a7174f0c523 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_stream.cpp:553`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_stream.cpp#L544-L570) in `VexStream::recordChanAbsent` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
bool VexStream::recordChanAbsent(int recChan) const
{
	int ti;			// index to thread array

	if(threads.empty())	// absent concept does not apply
	{
		return false;
	}

	ti = recChan * threads.size() / nRecordChan;

	return threadsAbsent.count(threads[ti].threadId);
}

bool VexStream::recordChanIgnore(int recChan) const
{
	int ti;			// index to thread array

	if(threads.empty())	// ignore concept is tied to threads at this time
	{
		return false;
	}

	ti = recChan * threads.size() / nRecordChan;

	return threadsIgnore.count(threads[ti].threadId);
}
```

`ti = recChan * threads.size() / nRecordChan` divides by zero (SIGFPE) when nRecordChan is 0 and threads is non-empty. It also produces `ti >= threads.size()`, and so an out-of-bounds `threads[ti]`, if recChan >= nRecordChan. A negative recChan converts to a huge size_t. No check guards any of these cases.

**When it goes wrong:** A stream with a thread list but nRecordChan == 0 (e.g. a format string without a channel count), or recChan beyond nRecordChan.

**Suggested fix:** Return false if `nRecordChan == 0 || recChan < 0 || ti >= threads.size()`.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_stream.cpp:567`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_stream.cpp#L567)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-39: getFormat/setFormat/setStream* index streams[dsId] without bounds check
<!-- review:issue VEX2DIFX-39 key=49ec2b807c90 unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vex_data.cpp:1278`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1272-L1280) in `VexData::getFormat` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	if(modeId >= 0)
	{
		const VexMode &M = modes[modeId];
		std::map<std::string,VexSetup>::const_iterator it = M.setups.find(antName);
		if(it != M.setups.end())
		{
			return it->second.streams[dsId].format;
		}
		else
```

These functions look up the setup but then use `streams[dsId]` with no range check. Elsewhere (setDataSource, setDifxTsys) a check exists and exits with a message. A v2d datastream index beyond the streams defined in the VEX gives an out-of-bounds access instead of an error.

**When it goes wrong:** A v2d datastream id (e.g. `format`, `nBit` or `threadsAbsent` options on datastream 2) for an antenna that has fewer streams in the VEX.

**Suggested fix:** Add `if(dsId < 0 || dsId >= it->second.streams.size())` with an error and exit.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vex_data.cpp:1305`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1305), [`applications/vex2difx/vexdatamodel/vex_data.cpp:1334`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1334), [`applications/vex2difx/vexdatamodel/vex_data.cpp:1365`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1365), [`applications/vex2difx/vexdatamodel/vex_data.cpp:1396`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1396), [`applications/vex2difx/vexdatamodel/vex_data.cpp:1424`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1424), [`applications/vex2difx/vexdatamodel/vex_data.cpp:1451`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vex_data.cpp#L1451)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-40: Event comparator with epsilon is not a strict weak ordering
<!-- review:issue VEX2DIFX-40 key=b998c7c8cd1c unit=vex2difx-datamodel -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** logic
- **Where:** [`applications/vex2difx/vexdatamodel/event.cpp:45`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/event.cpp#L43-L63) in `operator<(Event, Event)` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
bool operator<(const Event &a, const Event &b)
{
	if(a.mjd < b.mjd - 0.000001)
	{
		return true;
	}
	else if(a.mjd > b.mjd + 0.000001)
	{
		return false;
	}
	if(a.eventType < b.eventType)
	{
		return true;
	}
	else if(a.eventType > b.eventType)
	{
		return false;
	}

	return a.name < b.name;
}
```

Events within 1e-6 day are treated as equal on time and then ordered by type and name. That equivalence is not transitive: A~B and B~C do not imply A~C. `std::list::sort` in generateEvents can then order events inconsistently. Events a few tenths of a second apart can come out in the wrong order, e.g. a job stop after the next start.

**When it goes wrong:** Chains of events spaced about 1e-6 day (~0.09 s) apart.

**Suggested fix:** Order by exact mjd (or round times to a grid before sorting).

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-41: Switched-power IF info is read with the sub_lo_sidebands accessor
<!-- review:issue VEX2DIFX-41 key=e10277966f6b unit=vex2difx-vexload -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:1461`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1459-L1477) in `collectIFInfo` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
		else
		{
			vex_field(T_SUB_LO_SIDEBANDS, p, 2, &link, &name, &value, &units);
			if(value && value[0])
			{
				vif->spAmp = stringToSwitchedPowerAmplitude(value);
				if(vif->spAmp == VexIF::SP_error)
				{
					std::cerr << "Warning: IF switched power amplitude setting, '" << value << "', is not one of those supported: 'Off', 'Low' and 'High'.  Ignoring." << std::endl;
					vif->spAmp = VexIF::SP_unset;
					
					++nWarn;
				}
				vex_field(T_SUB_LO_SIDEBANDS, p, 3, &link, &name, &value, &units);
				if(value && value[0])
				{
					fvex_double(&value, &units, &vif->spFreq);
				}
			}
```

The loop iterates over T_SWITCHED_POWER statements, but fields 2 and 3 are fetched with vex_field(T_SUB_LO_SIDEBANDS, ...). vex_field dispatches on the statement type (vex_util.c:1771-1775), so a switched_power struct is decoded as a sub_lo_sidebands struct. The amplitude and frequency are therefore garbage or misread memory, and the wrong layout can make the read invalid. Field 1 is read correctly with T_SWITCHED_POWER.

**When it goes wrong:** Any VEX 2.0 file with a switched_power statement in $IF.

**Suggested fix:** Use T_SWITCHED_POWER in the two vex_field calls at lines 1461 and 1472.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-42: p2array overflow while collecting trailing IF comments
<!-- review:issue VEX2DIFX-42 key=30e3e96fda94 unit=vex2difx-vexload -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:1218`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1214-L1220) in `collectIFInfo` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	void *p;

	for(p = get_all_lowl(antDefName, modeDefName, T_COMMENT_TRAILING, B_IF, v); p; p = get_all_lowl_next())
	{
		p2array[p2count++] = p;
	}

```

The first loop stores each T_COMMENT_TRAILING in p2array[p2count++] with no bound check. The array holds MAX_IF (64) entries. The MAX_IF check at line 1314 only guards the second loop, so more than 64 trailing comments in the $IF block for one antenna/mode writes past the array on the stack. Comments and IF defs are also assumed to pair up one-to-one; if only some IF_def lines carry a trailing comment, each comment is attached to the wrong IF.

**When it goes wrong:** A $IF section with more than 64 trailing comments, for example a big IF_def list with a comment on every line.

**Suggested fix:** Check p2count < MAX_IF in the first loop, or use a std::vector. Better, associate each comment with its IF_def by position.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vexload.cpp:1314`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1314)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-43: upstreamSSLO indexed by sideband count without a size check
<!-- review:issue VEX2DIFX-43 key=047770c7748c unit=vex2difx-vexload -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:1432`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1423-L1433) in `collectIFInfo` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
				sb = value[0];
				if(sb >= 'a')
				{
					sb = sb -'a' + 'A';
				}
				vif->upstreamSideBand.push_back(sb);
				if(sb == 'L')
				{
					int i = vif->upstreamSideBand.size() - 1;
					vif->upstreamSSLO[i] = - vif->upstreamSSLO[i];
				}
```

For each 'L' sideband, upstreamSSLO[i] is negated, where i is the index in upstreamSideBand. upstreamSSLO is filled from a separate sub_lo_frequencies statement (lines 1370-1396). That statement can be missing, can come later in the file, or can list fewer values than sub_lo_sidebands. In those cases operator[] writes out of bounds on the vector.

**When it goes wrong:** sub_lo_sidebands lists more entries than sub_lo_frequencies, or sub_lo_frequencies is absent for that IF.

**Suggested fix:** Check i < vif->upstreamSSLO.size() before negating, and warn or skip otherwise.

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-44: T.sign[0] dereferenced without checking for an empty track list
<!-- review:issue VEX2DIFX-44 key=74be544bf47e unit=vex2difx-vexload -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** memory
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:187`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L183-L236) in `getRecordChannelFromTracks` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	if(stream.formatHasFanout())
	{
		int delta, track;
		delta = 2*(T.sign.size() + T.mag.size());
		track = T.sign[0];

		if(track < 34)
		{
			if(track % 2 == 0) 
			{
				return (track-2)/delta;
			}
			else
			{
				return (track+29)/delta;
			}
		}
		else
		{
			if(track % 2 == 0)
			{
				return (track+30)/delta;
			}
			else
			{
				return (track+61)/delta;
			}
		}
	}
	else if(stream.format == VexStream::FormatMark5B || stream.format == VexStream::FormatKVN5B) 
```

In the fanout and LBA branches, T.sign[0] is read with no check that T.sign is non-empty. Only the Mark5B branch checks. A channel whose fanout_def entries are all magnitude bits, or whose fanout_def has no tracks, has an empty sign vector, so sign[0] is undefined behaviour. delta is also used as a divisor and is zero if both vectors are empty.

**When it goes wrong:** A $TRACKS fanout_def for a channel link that has only 'mag' entries (or an LBA channel with none), with a Mark4/VLBA/LBA frame format.

**Suggested fix:** Check T.sign.empty() and delta == 0 up front, as the Mark5B branch does, and return -1 with a note.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vexload.cpp:224`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L224), [`applications/vex2difx/vexdatamodel/vexload.cpp:233`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L233)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-45: NULL dereference when required EOP/EXPER sub-statements are missing
<!-- review:issue VEX2DIFX-45 key=7ed8bc260f84 unit=vex2difx-vexload -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:2698`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L2697-L2712) in `getEOPs` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			lowls = find_lowl(refs, T_TAI_UTC);
			r = (struct dvalue *)(((Lowl *)lowls->ptr)->item);
			fvex_double(&r->value, &r->units, &tai_utc);

			lowls = find_lowl(refs, T_EOP_REF_EPOCH);
			p = (((Lowl *)lowls->ptr)->item);
			refEpoch = vexDate((char *)p);

			lowls = find_lowl(refs, T_NUM_EOP_POINTS);
			r = (struct dvalue *)(((Lowl *)lowls->ptr)->item);
			nEop = atoi(r->value);
			N += nEop;

			lowls = find_lowl(refs, T_EOP_INTERVAL);
			r = (struct dvalue *)(((Lowl *)lowls->ptr)->item);
			fvex_double(&r->value, &r->units, &interval);
```

find_lowl() results (T_TAI_UTC, T_EOP_REF_EPOCH, T_NUM_EOP_POINTS, T_EOP_INTERVAL, T_UT1_UTC, T_X_WOBBLE, T_Y_WOBBLE) are dereferenced immediately via lowls->ptr, with no NULL check. getExper does the same for T_EXPER_NAME at line 2807-2809. An incomplete $EOP or $EXPER def segfaults instead of giving a message.

**When it goes wrong:** A VEX file whose $EOP def lacks tai-utc, eop_interval or similar, or whose $EXPER def has no exper_name.

**Suggested fix:** Check lowls != NULL after each find_lowl and report a clear error.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vexload.cpp:2807`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L2807)

**Notes:** _(anyone: add what you find, with your name)_

---

### VEX2DIFX-46: Unchecked NULL value fields passed to atoi/std::string/value[0]
<!-- review:issue VEX2DIFX-46 key=b0bc0c8f56c3 unit=vex2difx-vexload -->

- **Status:** open
- **Severity:** minor · **Confidence:** low · **Category:** error-handling
- **Where:** [`applications/vex2difx/vexdatamodel/vexload.cpp:1054`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1053-L1054) in `getScans` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
			vex_field(T_STATION, p, 7, &link, &name, &value, &units);
			recordEnable[stationName] = (atoi(value) > 0);
```

vex_field sets *value to NULL when a field is absent, and several callers use it unchecked. Examples: atoi(value) for the record flag at line 1054; value[0] for the IF pol and sideband at lines 1253 and 1259; value[0] for the chan_def sideband at 1586; bbc2pol[bbcName] with a NULL bbcName, which builds a std::string from NULL at 1598; and atoi(value) for the thread fields at 2272, 2290 and 2343. Shorter statements, such as a station scan entry without the 7th field in older VEX, crash vex2difx instead of giving a diagnostic.

**When it goes wrong:** A VEX file where an optional or trailing field is omitted, for example a scan station entry with fewer than 7 fields.

**Suggested fix:** Test value (and value[0]) before use, and give a descriptive error or a default.

**Same pattern at:** [`applications/vex2difx/vexdatamodel/vexload.cpp:1253`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1253), [`applications/vex2difx/vexdatamodel/vexload.cpp:1586`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1586), [`applications/vex2difx/vexdatamodel/vexload.cpp:1598`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L1598), [`applications/vex2difx/vexdatamodel/vexload.cpp:2290`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/applications/vex2difx/vexdatamodel/vexload.cpp#L2290)

**Notes:** _(anyone: add what you find, with your name)_

---
