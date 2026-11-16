<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: difxmessage

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| difxmessage | 24 | 6,458 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-04 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**difxmessage**: libdifxmessage builds and sends XML status/control messages over UDP multicast, parses received messages with expat into a DifxMessageGeneric union, and wraps a SysV semaphore lock for Mark5 units. The main risk is the parser, which takes unauthenticated network input and uses fixed-size internal arrays without bounds checks. There are also several sender/parser mismatches: wrong message type, a malformed tag, and an index off-by-one. The Mark5 lock and send formatting code are mostly sound.

Not reviewed: libraries/difxmessage/utils/probemachine.c, testdifxmessagedrivestats.c, testdifxmessagesend.c, testm5lock.c, testmachine.h: tiny test utilities, not read; mark5ipc.h, difxmessageinternal.h: only declarations, not read in detail

Files: `libraries/difxmessage/difxmessage.h`, `libraries/difxmessage/difxmessage/difxmessage.c`, `libraries/difxmessage/difxmessage/difxmessageinit.c`, `libraries/difxmessage/difxmessage/difxmessageinternal.h`, `libraries/difxmessage/difxmessage/difxparse.c`, `libraries/difxmessage/difxmessage/difxreceive.c`, `libraries/difxmessage/difxmessage/difxsend.c`, `libraries/difxmessage/difxmessage/difxsta.c`, `libraries/difxmessage/difxmessage/multicast.c`, `libraries/difxmessage/mark5ipc.h`, `libraries/difxmessage/mark5ipc/mark5lock.c`, `libraries/difxmessage/utils/difxlog.c`, `libraries/difxmessage/utils/probemachine.c`, `libraries/difxmessage/utils/sendsmart.c`, `libraries/difxmessage/utils/sendtransient.c`, `libraries/difxmessage/utils/testdifxmessagedrivestats.c`, `libraries/difxmessage/utils/testdifxmessagereceive.c`, `libraries/difxmessage/utils/testdifxmessagereceivecond.c`, `libraries/difxmessage/utils/testdifxmessagesend.c`, `libraries/difxmessage/utils/testm5lock.c`, `libraries/difxmessage/utils/testmachine.c`, `libraries/difxmessage/utils/testmachine.h`, `libraries/difxmessage/utils/testseqnumbers.c`, `libraries/difxmessage/utils/updatedifxclock.c`

</details>
<!-- review:units:end -->

## Issues

### DIFXMESSAGE-1: XML parser overflows fixed internal arrays (_xml_element depth/name length, to[] count) on network input
<!-- review:issue DIFXMESSAGE-1 key=34ec49033784 unit=difxmessage -->

- **Status:** open
- **Severity:** critical · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/difxmessage/difxmessage/difxparse.c:253`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxparse.c#L252-L253) in `startElement` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	G->_xml_level++;
	strcpy(G->_xml_element[G->_xml_level], name);
```

startElement does G->_xml_level++ and then strcpy(G->_xml_element[level], name). _xml_element is declared char[5][32] (difxmessage.h:622), so an element name of 32 or more characters overflows the row. Nesting deeper than 5 levels indexes past the array into _xml_error_count and _xml_string. Neither the depth nor the name length is checked. endElement also does strcpy-free but unchecked G->to[G->nTo++] (difxparse.c:283-284) with to[] sized DIFX_MESSAGE_MAX_TARGETS=128, so more than 128 <to> elements overflow into the next members. The messages come from multicast UDP and any host on the network can send them. mk5daemon, difxlog and similar tools parse them in long-running processes.

**When it goes wrong:** A UDP datagram containing an element with a name over 31 characters, nesting deeper than 5 levels, or more than 128 <to> entries.

**Suggested fix:** In startElement, return if _xml_level+1 >= 5 (and bump _xml_error_count). Replace strcpy with snprintf(..., sizeof(G->_xml_element[0]), "%s", name). In endElement, check nTo < DIFX_MESSAGE_MAX_TARGETS before writing.

**Same pattern at:** [`libraries/difxmessage/difxmessage/difxparse.c:283`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxparse.c#L283)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-2: Parameter index1 is dropped by the parser (p > 1) and index8 is dropped by the bound
<!-- review:issue DIFXMESSAGE-2 key=4d4485bfd22b unit=difxmessage -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxmessage/difxmessage/difxparse.c:616`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxparse.c#L611-L627) in `endElement` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
					else if(strncmp(elem, "index", 5) == 0)
					{
						int p;

						p = atoi(elem+5);
						if(p > 1 && p < DIFX_MESSAGE_MAX_INDEX)
						{
							int i;
							
							i = atoi(s);
							if(p > G->body.param.nIndex)
							{
								G->body.param.nIndex = p;
							}
							G->body.param.paramIndex[p-1] = i;
						}
					}
```

The senders emit <index1>, <index2>, and so on (difxsend.c:1340, 1427). The parser stores paramIndex[p-1] but only when p > 1 && p < DIFX_MESSAGE_MAX_INDEX. So index1 is never stored and nIndex never counts it. paramIndex[0] stays 0, and a one-index parameter message arrives with nIndex=0. The valid range should be 1 <= p <= DIFX_MESSAGE_MAX_INDEX, because the array holds 8 entries and p-1 is the index, so index8 is also dropped. Receivers of indexed parameters (e.g. per-antenna or per-band parameters) get the wrong index.

**When it goes wrong:** difxMessageSendDifxParameter1(name, 3, value, dest): the receiver sees nIndex=0 and paramIndex[0]=0.

**Suggested fix:** if(p >= 1 && p <= DIFX_MESSAGE_MAX_INDEX)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-3: difxMessageSendDifxParameter2 emits mismatched closing tag </index1> for <index2>
<!-- review:issue DIFXMESSAGE-3 key=e5aa8ec83738 unit=difxmessage -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** format
- **Where:** [`libraries/difxmessage/difxmessage/difxsend.c:1383`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxsend.c#L1379-L1385) in `difxMessageSendDifxParameter2` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		"<difxParameter>"
		  "<targetMpiId>%d</targetMpiId>"
		  "<name>%s</name>"
		  "<index1>%d</index1>"
		  "<index2>%d</index1>"
		  "<value>%s</value>"
		"</difxParameter>",
```

The body contains "<index2>%d</index1>". This is not well-formed XML, so expat reports a mismatched-tag error and stops. The <value> element and everything after it never reach the handlers, and the receiver sees a parameter message without its value. Any two-index parameter sent with this function is silently lost or garbled.

**When it goes wrong:** Any call to difxMessageSendDifxParameter2.

**Suggested fix:** Change to "<index2>%d</index2>".

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-4: Mark5 version message is sent with type Mark5StatusMessage
<!-- review:issue DIFXMESSAGE-4 key=d54065d0c14b unit=difxmessage -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxmessage/difxmessage/difxsend.c:927`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxsend.c#L925-L928) in `difxMessageSendMk5Version` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	size = snprintf(message, DIFX_MESSAGE_LENGTH,
		difxMessageXMLFormat,
		DifxMessageTypeStrings[DIFX_MESSAGE_MARK5STATUS],
		difxMessageSequenceNumber++, body);
```

The header type used is DifxMessageTypeStrings[DIFX_MESSAGE_MARK5STATUS] instead of DIFX_MESSAGE_MARK5VERSION. The receiver's parser dispatches on type, so the ApiVer/FirmVer/DaughterBoard elements are parsed as a mark5status and ignored. The _inDB handling for MARK5VERSION is never reached, and consumers expecting version messages never get them. Worse, consumers of Mark5 status see bogus status messages with a zeroed body.

**When it goes wrong:** Any call to difxMessageSendMk5Version.

**Suggested fix:** Use DifxMessageTypeStrings[DIFX_MESSAGE_MARK5VERSION].

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-5: difxlog indexes difxMessageAlertString with unchecked network-supplied severity
<!-- review:issue DIFXMESSAGE-5 key=ca00b97f9a2c unit=difxmessage -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/difxmessage/utils/difxlog.c:188`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/utils/difxlog.c#L185-L190) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
				A = &G.body.alert;
				if(A->severity <= logLevel)
				{
					fprintf(out, "%s %s  %s\n", tag, difxMessageAlertString[A->severity], A->message);
					fflush(out);
				}
```

A->severity is atoi() of the received <severity> text. It is used directly to index difxMessageAlertString[], which has only 7 entries of 16 bytes each. Negative values or values above 6 read out of bounds, which can crash the logger or log garbage. DIFX_ALERT_LEVEL_DO_NOT_SEND=7 is also outside the table. difxMessageSendDifxAlert has the same unchecked index at difxsend.c:208-212 and 262. The same code does not check the result of popen() in checkPid (lead at line 71). difxlog is a long-running per-job daemon.

**When it goes wrong:** An alert message with <severity>99</severity> or -1.

**Suggested fix:** Clamp or validate severity to 0..DIFX_ALERT_LEVEL_DEBUG before indexing, and check p != NULL after popen.

**Same pattern at:** [`libraries/difxmessage/difxmessage/difxsend.c:208`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxsend.c#L208), [`libraries/difxmessage/difxmessage/difxsend.c:262`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxsend.c#L262)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-6: difxMessageSendDifxStatus silently truncates the weight list to 20 datastreams
<!-- review:issue DIFXMESSAGE-6 key=dcdb8529979f unit=difxmessage -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxmessage/difxmessage/difxsend.c:961`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxsend.c#L961) in `difxMessageSendDifxStatus` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	if (numdatastreams>20) numdatastreams = 20;
```

numdatastreams is clamped to 20, but the parser and DifxMessageStatus support DIFX_MESSAGE_MAX_DATASTREAMS=50, and difxMessageSendDifxStatus3 has no such clamp. For jobs with more than 20 datastreams, weights for the rest are dropped without warning. Monitoring then shows no weights for those antennas.

**When it goes wrong:** A correlation with more than 20 datastreams.

**Suggested fix:** Clamp to DIFX_MESSAGE_MAX_DATASTREAMS, not 20.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-7: sendtransient uses argv[5] when argc == 5 (NULL) because of the wrong comparison
<!-- review:issue DIFXMESSAGE-7 key=0d58b5d1c5b5 unit=difxmessage -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/difxmessage/utils/sendtransient.c:43`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/utils/sendtransient.c#L43-L50) in `main` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	if(argc > 4)
	{
		snprintf(transient.destDir, DIFX_MESSAGE_FILENAME_LENGTH, "%s", argv[5]);
	}
	else
	{
		snprintf(transient.destDir, DIFX_MESSAGE_FILENAME_LENGTH, "%s", "/tmp/");
	}
```

The optional outputDir is argv[5], but the check is argc > 4. With the four required arguments, argc is 5 and argv[5] is NULL, so snprintf("%s", NULL) is undefined behaviour and may crash. The "/tmp/" default branch can never run. The transient struct is also not zero-initialised.

**When it goes wrong:** sendtransient start stop prio id, with no outputDir.

**Suggested fix:** if(argc > 5)

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-8: expandEntityReferences mangles bytes >= 0x80 and can write one byte past the buffer
<!-- review:issue DIFXMESSAGE-8 key=d9462511af4c unit=difxmessage -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** format
- **Where:** [`libraries/difxmessage/difxmessage/difxsend.c:71`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxsend.c#L71-L75) in `expandEntityReferences` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
		else if(src[i] < 32)	/* ascii chars < 32 are not allowed */
		{
			sprintf(dest+j, "[[%3d]]", src[i]);
			j += 7;
		}
```

src[i] is a plain (signed) char, so any byte >= 0x80, such as UTF-8 in a filename or message, compares as < 32 and is replaced by sprintf("[[%3d]]") with a negative number. That corrupts the text. For 0x80 the output "[[-128]]" is 8 characters plus NUL, but j is advanced by 7. When j == maxLength-8 the NUL lands at dest[maxLength], one byte out of bounds.

**When it goes wrong:** An alert or status message containing a non-ASCII byte, in particular 0x80, near the 8000-byte limit.

**Suggested fix:** Cast to unsigned char and test c < 32; pass non-ASCII bytes through or encode them as numeric character references; ensure the sprintf output length matches the j advance.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-9: openMultiCastSocket leaks the socket on every error return
<!-- review:issue DIFXMESSAGE-9 key=534230d08987 unit=difxmessage -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** resource
- **Where:** [`libraries/difxmessage/difxmessage/multicast.c:80`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/multicast.c#L77-L117) in `openMultiCastSocket` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	v = setsockopt(sock, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes));
	if(v < 0) 
	{
		return -2;
	}
	
	/* set up destination address */
	memset(&addr, 0, sizeof(struct sockaddr_in));
	addr.sin_family = AF_INET;
	addr.sin_addr.s_addr = htonl(INADDR_ANY);
	addr.sin_port = htons(port);

	/* bind to receive address */
	v = bind(sock, (struct sockaddr *)&addr, sizeof(struct sockaddr_in));
	if(v < 0) 
	{
		return -3;
	}
	
	v = inet_aton(group, &mreq.imr_multiaddr);
	if(!v) 
	{
		return -4;
	}

	if(!isDifxMessageUnicast())
	{ 
		mreq.imr_interface.s_addr = htonl(INADDR_ANY);
		v = setsockopt(sock, IPPROTO_IP, IP_ADD_MEMBERSHIP, &mreq, sizeof(struct ip_mreq));
		if(v < 0) 
```

After socket() succeeds, the failure paths for setsockopt SO_REUSEADDR, bind, inet_aton and IP_ADD_MEMBERSHIP return -2..-5 without close(sock). Callers that retry in a loop, for example when the multicast route is missing, leak a file descriptor per attempt. A long-running monitor can eventually exhaust its descriptors.

**When it goes wrong:** A bind failure, or a missing multicast route, with the caller retrying.

**Suggested fix:** close(sock) before each early return.

**Notes:** _(anyone: add what you find, with your name)_

---

### DIFXMESSAGE-10: difxMessageGenericPrint stop case prints the start union member, and endElement switch falls through between cases
<!-- review:issue DIFXMESSAGE-10 key=924e0a117648 unit=difxmessage -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/difxmessage/difxmessage/difxparse.c:1247`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxparse.c#L1243-L1248) in `difxMessageGenericPrint / endElement` (commit `7c326575d`)
- **Found:** 2026-11-04 by Claude (claude-sonnet-5-5)

```c
	case DIFX_MESSAGE_STOP:
		printf("    MPI wrapper = %s\n", G->body.stop.mpiWrapper);
		printf("    program = %s\n", G->body.stop.difxProgram);
		printf("    difxVersion = %s\n", G->body.stop.difxVersion);
		printf("    input file = %s\n", G->body.start.inputFilename);
		break;
```

For DIFX_MESSAGE_STOP the code prints G->body.start.inputFilename, which is a different union member at a different offset (stop.inputFilename is the 4th field). It prints wrong data, since body.start.inputFilename aliases stop.mpiWrapper. Separately, in endElement the MK5CONTROL, TRANSIENT and SMART cases have no break (difxparse.c:981-1024), so they fall through into each other's element handlers. A mk5Control message with an element named e.g. mjd/vsn/slot/vsis writes into overlapping union storage.

**When it goes wrong:** Printing a stop message; or a Mk5Control/Transient message containing elements handled by the following case.

**Suggested fix:** Print G->body.stop.inputFilename; add break statements after the MK5CONTROL, TRANSIENT and SMART cases.

**Same pattern at:** [`libraries/difxmessage/difxmessage/difxparse.c:981`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxparse.c#L981), [`libraries/difxmessage/difxmessage/difxparse.c:1010`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/difxmessage/difxmessage/difxparse.c#L1010)

**Notes:** _(anyone: add what you find, with your name)_

---
