<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: dirlist

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| dirlist | 22 | 2,782 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 9 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**dirlist**: Library that reads and writes the .dirlist baseband-directory format, with importers for legacy Mark5 .dir files, vsum file lists and Mark6 slist files. It is small and mostly straightforward. The real risk is in the hand-written parsers (tokenize, the Mark6 state machines, parseTime) and in error handling: wrong units in setTimerange, an error return that looks like success, leaks on exceptions, and fixed-size sscanf buffers.

Not reviewed: dirlist_exception.h, old_dirlist.h, old_filelist.h, parse.h, utils.h: trivial headers, only skimmed through their users.; libraries/dirlist/tests/: not part of the unit.

Files: `libraries/dirlist/src/dirlist.cpp`, `libraries/dirlist/src/dirlist.h`, `libraries/dirlist/src/dirlist_datum.cpp`, `libraries/dirlist/src/dirlist_datum.h`, `libraries/dirlist/src/dirlist_datum_mark5.cpp`, `libraries/dirlist/src/dirlist_datum_mark5.h`, `libraries/dirlist/src/dirlist_datum_mark6.cpp`, `libraries/dirlist/src/dirlist_datum_mark6.h`, `libraries/dirlist/src/dirlist_exception.h`, `libraries/dirlist/src/dirlist_parameter.cpp`, `libraries/dirlist/src/dirlist_parameter.h`, `libraries/dirlist/src/old_dirlist.cpp`, `libraries/dirlist/src/old_dirlist.h`, `libraries/dirlist/src/old_filelist.cpp`, `libraries/dirlist/src/old_filelist.h`, `libraries/dirlist/src/parse.cpp`, `libraries/dirlist/src/parse.h`, `libraries/dirlist/src/utils.cpp`, `libraries/dirlist/src/utils.h`, `libraries/dirlist/utils/2dirlist.cpp`, `libraries/dirlist/utils/calcsig.c`, `libraries/dirlist/utils/printdirlist.cpp`

</details>
<!-- review:units:end -->

## Issues

### DIRLIST-1: Mark6 slist parser reports failure for a valid record, then loadMark6SList returns 0 on error
<!-- review:issue DIRLIST-1 key=32515fcb4437 unit=dirlist -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/dirlist/src/dirlist_datum_mark6.cpp:227`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum_mark6.cpp#L221-L227) in `DirListDatumMark6::setFromSListString / loadMark6SList` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```cpp
		if(state == Done)
		{
			break;
		}
	}

	return (state != Done);
```

setFromSListString returns `state != Done`. A well-formed record ends at '}' with state == Done, so it returns false for every valid input. loadMark6SList then treats every scan as corrupt: it sets an error, skips setScanId, and never calls D.organize(). It also overwrites `state = Done` with `state = LookingForComma` (line 393 versus 400), so parsing continues after an error. Every error path in loadMark6SList does `return false` (lines 414 and 433), which is 0, the same value as success. The caller therefore sees a 'successful' load, with an unsorted DirList whose data hold unparsed, zero-length scans.

**When it goes wrong:** Loading any Mark6 slist file, e.g. {0:{'sn':'x','dur':..}}.

**Suggested fix:** Return `state == Done` from setFromSListString; return -1 instead of false in loadMark6SList; do not overwrite `state = Done` on parse failure, and delete DM6 if parsing fails.

**Same pattern at:** [`libraries/dirlist/src/dirlist_datum_mark6.cpp:414`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum_mark6.cpp#L414)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-2: parseTime uses mktime (local time) instead of UTC
<!-- review:issue DIRLIST-2 key=e5145e1c816c unit=dirlist -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** units
- **Where:** [`libraries/dirlist/src/parse.cpp:243`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/parse.cpp#L241-L244) in `parseTime` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```cpp
	if(p)
	{
		return mktime(&tm)/86400.0 + MJD_UNIX0;
	}
```

The broken-down time parsed from ISO, VLBA or VEX strings is UTC, but mktime interprets it in the local timezone. tm_isdst is left at 0 from the memset. If TZ is not UTC, the MJD is offset by the zone offset (and by an hour if DST applies). The same is true if TZ changes between runs, so scan start times in imported filelists are wrong.

**When it goes wrong:** Importing a filelist with ISO/VEX times on a machine whose TZ is not UTC.

**Suggested fix:** Use timegm(&tm) instead of mktime(&tm).

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-3: Unbounded sscanf %s into small buffers when parsing old filelist lines
<!-- review:issue DIRLIST-3 key=0e6283424475 unit=dirlist -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/dirlist/src/dirlist_datum.cpp:39`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum.cpp#L32-L39) in `DirListDatum::setFromOldFileListString` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```cpp
	const int MaxFileNameLength = 256;
	char scanName[MaxFileNameLength];
	char mjd1str[60], mjd2str[60];
	double mjd1, mjd2;
	int n, p;
	std::stringstream error;

	n = sscanf(str, "%s%s%s%n", scanName, mjd1str, mjd2str, &p);
```

The call is `sscanf(str, "%s%s%s%n", scanName, mjd1str, mjd2str, &p)` with scanName[256] and mjd1str/mjd2str[60]. The caller (old_filelist.cpp:68) accepts lines up to 255 characters, so a 60-or-more-character second or third token overflows the stack buffers. The caller's `%256s` dummy buffers are only 257 bytes, which is fine.

**When it goes wrong:** A filelist line whose second or third field is 60 or more characters.

**Suggested fix:** Use `%255s%59s%59s%n`.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-4: tokenize: double-quoted strings use stale 'stop', and quote state is ignored for '=' and ','
<!-- review:issue DIRLIST-4 key=e08156a29b97 unit=dirlist -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/dirlist/src/parse.cpp:156`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/parse.cpp#L116-L165) in `tokenize` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```cpp
		if(inputString[i] == '\'')
		{
			if(state == 0)
			{
				state = 1;
				start = i+1;
				stop = i;
			}
			else if(state == 1)
			{
				state = 0;
				tokens.push_back(inputString.substr(start, stop-start+1));
				start = -1;
			}
		}
		else if(inputString[i] == '\"')
		{
			if(state == 0)
			{
				state = 1;
				start = i+1;
				state = 2;
			}
			else if(state == 2)
			{
				state = 0;
				tokens.push_back(inputString.substr(start, stop-start+1));
				start = -1;
			}
		}
```

On an opening double quote, `start = i+1` is set but `stop` is not (the single-quote branch sets `stop = i`). A stale `stop` from an earlier token gives a wrong substr for empty or short strings. The `=`/`,` branch is not conditioned on state == 0, so commas or equals signs inside a quoted string split the token. A quoted value containing a comma, for example a comment or file name, is broken into several tokens. A line like `key = "a,b"` therefore parses wrongly.

**When it goes wrong:** A .dirlist parameter or datum with a double-quoted value that is empty or contains ',' or '='.

**Suggested fix:** Set `stop = i` after `start = i+1` in the double-quote branch, and add `state == 0 &&` to the '=' / ',' condition.

**Same pattern at:** [`libraries/dirlist/src/parse.cpp:135`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/parse.cpp#L135)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-5: File descriptor leak and leaked datum when DirList::load throws
<!-- review:issue DIRLIST-5 key=08065ba725bb unit=dirlist -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** resource
- **Where:** [`libraries/dirlist/src/dirlist.cpp:150`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist.cpp#L144-L170) in `DirList::load` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```cpp
			if(!hasData)
			{
				hasData = true;
				classParameter = getParameter("class");
				if(!classParameter)
				{
					throw DirListException("DirList::load(): class parameter was not set.", DirListException::TypeParseError);
				}
			}

			if(classParameter->getValue() == "mark5")
			{
				DD = new DirListDatumMark5;
			}
			else if(classParameter->getValue() == "file")
			{
				DD = new DirListDatum;
			}
			else
			{
				throw DirListException("DirList::load(): unsupported class parameter.");
			}

			DD->setFromTokens(tokens);
			DD->setComment(comment);

			addDatum(DD);
```

Throws for a missing `class` parameter (line 150) and for an unsupported class (line 164) do not fclose(in). DD->setFromTokens can also throw on too few tokens, which leaks both the file and DD. mark5LegacyLoad catches the exception and falls back, so the leak repeats per VSN in a long-running process.

**When it goes wrong:** A .dirlist file with no class line, an unknown class, or a Mark5 data line with fewer than 13 tokens.

**Suggested fix:** fclose(in) before each throw, and delete DD if setFromTokens throws (or use try/catch around the loop).

**Same pattern at:** [`libraries/dirlist/src/dirlist.cpp:164`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist.cpp#L164)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-6: getMark5Scan dereferences possibly-NULL 'class' parameter
<!-- review:issue DIRLIST-6 key=c1dda72b4c06 unit=dirlist -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** error-handling
- **Where:** [`libraries/dirlist/src/dirlist.cpp:188`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist.cpp#L182-L193) in `DirList::getMark5Scan` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```cpp
const DirListDatumMark5 *DirList::getMark5Scan(unsigned int index) const
{
	if(index >= data.size())
	{
		return 0;
	}
	if(getConstParameter("class")->getValue() != "mark5")
	{
		return 0;
	}

	return dynamic_cast<const DirListDatumMark5 *>(data[index]);
```

getConstParameter("class") returns 0 if the parameter is absent, for example on a DirList that was never loaded or populated, and its result is dereferenced immediately.

**When it goes wrong:** getMark5Scan called on an empty DirList, or one without a class parameter, with index below data.size().

**Suggested fix:** Check the pointer for NULL before calling getValue().

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-7: calcsig: no NULL check on fopen/malloc and unsigned underflow of size-128
<!-- review:issue DIRLIST-7 key=b5b1f0012b50 unit=dirlist -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/dirlist/utils/calcsig.c:70`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/utils/calcsig.c#L62-L73) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-haiku-5-5,claude-sonnet-5-5)

```c
	in = fopen(argv[1], "r");
	if(!in)
	{
		fprintf(stderr, "File not found\n");
	}

	data = (unsigned char *)malloc(MaxSize);

	size = fread(data, 1, MaxSize, in);
	
	printf("Dir size = %u\n", size);
	printf("Sig = %u\n", calculateMark5DirSignature(data+128, size-128));
```

If fopen fails the code prints a message but continues, and fread(…, NULL) crashes. malloc is not checked. `size` is unsigned, so for a file shorter than 128 bytes `size-128` wraps to a huge value and is converted to a large or negative int. The signature routine then reads far out of bounds from data+128.

**When it goes wrong:** A missing file, or a file of fewer than 128 bytes.

**Suggested fix:** Return EXIT_FAILURE after the failed fopen; check malloc; require size > 128.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-8: setTimerange adds duration in seconds to an MJD in days
<!-- review:issue DIRLIST-8 key=c58992c67fb1 unit=dirlist -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** units
- **Where:** [`libraries/dirlist/src/dirlist.cpp:370`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist.cpp#L367-L385) in `DirList::setTimerange` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
	for(std::vector<DirListDatum *>::const_iterator it = data.begin(); it != data.end(); ++it)
	{
		s = (*it)->getFullMjdStart();
		e = s + (*it)->getDuration();
		if(s < mjdStart)
		{
			mjdStart = s;
		}
		if(e > mjdStop)
		{
			mjdStop = e;
		}
	}

	if(mjdStart < mjdStop)
	{
		setParameter("startMJD", mjdStart);
		setParameter("stopMJD", mjdStop);
	}
```

s is getFullMjdStart() in days, but getDuration() is in seconds (dirlist_datum.h:67). `e = s + duration` therefore moves the end by duration whole days instead of duration/86400 days. The stopMJD parameter written by organize() is wrong for every list, for example a 60 s scan gives stop = start + 60 days. DirListDatum::getFullMjdEnd() already does the conversion correctly.

**When it goes wrong:** Any call to organize(), e.g. converting a Mark5 .dir, a file list or a Mark6 slist with 2dirlist or vex2difx. The saved startMJD/stopMJD then describe the wrong time range, and anything that uses them to decide whether the data covers a scan is affected.

**Suggested fix:** e = (*it)->getFullMjdEnd();

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-9: loadMark6SList returns 0 (success) on parse errors, and does not reset the DirList
<!-- review:issue DIRLIST-9 key=9dadcef56c6b unit=dirlist -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/dirlist/src/dirlist_datum_mark6.cpp:433`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum_mark6.cpp#L380-L436) in `loadMark6SList` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
				DirListDatumMark6 *DM6;

				DM6 = new DirListDatumMark6;
				D.addDatum(DM6);
				bool ok = DM6->setFromSListString(scanData.str().c_str());
				if(ok)
				{
					++nScan;
					DM6->setScanId(atoi(scanId.str().c_str()));
				}
				else
				{
					error << "Mark6 SList file: " << fileName << " is corrupt: cannot parse data structure for scan Id " << scanId.str();
					state = Done;
				}

				scanId.clear();
				scanData.clear();
				scanId.str("");
				scanData.str("");
				state = LookingForComma;
			}
			break;
		case LookingForComma:
			if(str[i] == ',')
			{
				state = LookingForId;
			}
			else if(str[i] == '}')
			{
```

The error paths `return false;` (lines 414 and 433) evaluate to 0, which is the success value of this int function. The caller 2dirlist.cpp:78 tests `v != 0`, so a corrupt slist is reported as 'Success!' and a half-filled list is written out. In GettingData, `state = Done` on a parse failure (line 393) is immediately overwritten by `state = LookingForComma` (line 400), so parsing continues after an error. The datum is also added to D before it is parsed (line 383), so a failed one stays in the list. The function never calls D.clear() or setDefaultIdentifier(), unlike the other loaders. When 2dirlist falls through from loadOldFileList, D still holds that loader's partial data and its class=file parameter. No class=mark6 parameter is ever set.

**When it goes wrong:** Run 2dirlist on a Mark6 slist with a malformed entry, or on any file that the earlier loaders partly consumed before failing.

**Suggested fix:** Return -1 on error; call D.clear(); D.setDefaultIdentifier() at the start; only addDatum after setFromSListString succeeds; do not overwrite state after setting Done.

**Same pattern at:** [`libraries/dirlist/src/dirlist_datum_mark6.cpp:414`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum_mark6.cpp#L414), [`libraries/dirlist/utils/2dirlist.cpp:78`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/utils/2dirlist.cpp#L78)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIRLIST-10: DirListDatumMark6 never sets start time; scanId is uninitialised; setKeyValue chain is broken
<!-- review:issue DIRLIST-10 key=c18e94f7c92e unit=dirlist -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/dirlist/src/dirlist_datum_mark6.cpp:45`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum_mark6.cpp#L29-L55) in `DirListDatumMark6::setKeyValue` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```cpp
bool DirListDatumMark6::setKeyValue(std::string key, std::string value)
{
	bool ok = true;

	if(key == "num_str")
	{
		nStream = atoi(value.c_str());
	}
	if(key == "dur")
	{
		duration = atoi(value.c_str());
	}
	if(key == "size")
	{
		length = static_cast<long long>(1000000.0*atof(value.c_str()) + 0.5);
	}
	if(key == "sn")
	{
		setName(value);
	}
	else
	{
		ok = false;
	}

	return ok;
}
```

start_tm and create_time are ignored, so mjdStart/secStart stay 0 for every Mark6 scan. organize() then sorts nothing meaningfully, and setTimerange gives startMJD=0. The `if(key == "sn") ... else ok = false` structure means ok is false for num_str/dur/size. scanId is not initialised in the constructor (dirlist_datum_mark6.h:29).

**When it goes wrong:** Convert a Mark6 slist with 2dirlist.

**Suggested fix:** Parse start_tm (UNIX time) into mjdStart/secStart. Use `else if` chaining. Initialise scanId(0).

**Same pattern at:** [`libraries/dirlist/src/dirlist_datum_mark6.h:29`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/dirlist/src/dirlist_datum_mark6.h#L29)

**Notes:** _(anyone: add what you find, with your name)_

---
