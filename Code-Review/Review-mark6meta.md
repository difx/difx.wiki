<!-- Created by `sa.py review` (difx/static-analysis).  Edit freely: change an issue's Status, add notes, or add issues of your own in the same layout with the next free number.  The tool only rewrites the block between the review:units markers and appends new issues at the end. -->
# Code review: mark6meta

> AI-generated review (Claude) of DiFX code for serious bugs, not style.  Every issue is **unverified** until its Status says *confirmed*.  Code snippets are quoted from the reviewed commit and the links point at that commit, so they stay valid as the code changes.
>
> **Status:** open (not checked yet) · confirmed · not a bug · fixed · won't fix.  If you look at an issue, please update its Status and add to its Notes.

<!-- review:units:begin -->
## Reviewed

| Unit | Files | Lines | Commit | Reviewed | Model | Issues found |
|---|---:|---:|---|---|---|---:|
| mark6meta | 12 | 3,059 | [`7c326575d`](https://github.com/difx/difx/tree/7c326575d05c56853730b8add30a5a8a00e92e24) | 2026-11-12 | claude-sonnet-5-5 | 10 |

<details><summary>What each unit covers, and Claude's overall impression</summary>

**mark6meta**: This is the udev/mount/metadata layer for Mark6 disk modules. It enumerates SAS controllers and disks, mounts the data and meta partitions, parses eMSN, disk_sn and group files, and sends status messages. The biggest risks are logic errors in metadata handling, namely serials that are silently dropped and an eMSN that is never populated. There is also an out-of-bounds access to modules_m when fewer than two controllers are installed, and error handling that aborts device enumeration and leaves partitions half-mounted.

Not reviewed: Header files Mark6Controller.h, Mark6DiskDevice.h, Mark6Module.h and Mark6Util.h were only skimmed, via greps and cross-references.; Mark6::parseDiskId is deprecated and unused, so it was not analysed in depth.

Files: `libraries/mark6meta/src/Mark6.cpp`, `libraries/mark6meta/src/Mark6.h`, `libraries/mark6meta/src/Mark6Controller.cpp`, `libraries/mark6meta/src/Mark6Controller.h`, `libraries/mark6meta/src/Mark6DiskDevice.cpp`, `libraries/mark6meta/src/Mark6DiskDevice.h`, `libraries/mark6meta/src/Mark6Meta.cpp`, `libraries/mark6meta/src/Mark6Meta.h`, `libraries/mark6meta/src/Mark6Module.cpp`, `libraries/mark6meta/src/Mark6Module.h`, `libraries/mark6meta/src/Mark6Util.cpp`, `libraries/mark6meta/src/Mark6Util.h`

</details>
<!-- review:units:end -->

## Issues

### MARK6META-1: Meta::parse never stores disk serials because insert() cannot overwrite the pre-filled map
<!-- review:issue MARK6META-1 key=215a578317a6 unit=mark6meta -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** logic
- **Where:** [`libraries/mark6meta/src/Mark6Meta.cpp:139`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6Meta.cpp#L128-L140) in `Mark6Meta::parse` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
    while (getline(infile, line))
    {
        string pos = line.substr(0, line.find(":"));
        string serial = line.substr(line.find(":")+1, string::npos);
        
        int index = -1;
        stringstream(pos) >> index;
        
        //serials_m[index] = serial;
        
       // cout << "Meta add serial " << index << " " << serial << endl;
        serials_m.insert (std::pair<int, string>(index , serial));                  
    }
```

reset() (called from the constructor) fills serials_m with keys 0..MAXDISKS-1 mapped to empty strings. parse() then uses serials_m.insert(pair(index, serial)). insert() does not replace existing keys, so every serial read from disk_sn (indices 0..7) is discarded and the map keeps its 8 empty strings. As a result Mark6Module::getNumTargetDisks() (Mark6Module.cpp:249) always returns 8, and sendStatusMessage/sendSlotStatusMessage report numMissingDisks = 8 - numDisks. Mark6Module::isComplete() compares against empty serials.

**When it goes wrong:** Any normally formatted module with a disk_sn file, for example '0:SERIAL' lines. The status message reports 8 minus the number of installed disks as missing disks, even for a complete module.

**Suggested fix:** Call serials_m.clear() at the start of the disk_sn parsing, or use serials_m[index] = serial.

**Same pattern at:** [`libraries/mark6meta/src/Mark6Meta.cpp:42`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6Meta.cpp#L42), [`libraries/mark6meta/src/Mark6Module.cpp:249`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6Module.cpp#L249)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-2: Module eMSN is never set by updateMetaFromEMSN, so getEMSN() stays empty
<!-- review:issue MARK6META-2 key=9dc9d47ccb90 unit=mark6meta -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark6meta/src/Mark6Module.cpp:333`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6Module.cpp#L319-L335) in `Mark6Module::updateMetaFromEMSN` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
void Mark6Module::updateMetaFromEMSN(string eMSN) {

    std::vector<std::string> field;
    std::string item;
    std::stringstream ss (eMSN);

    // split eMSN
    while (getline (ss, item, '/')) {
        field.push_back (item);
    }
    
    if (field.size() != 4)
        return;

    vsn_m = field[0];
    istringstream (field[1]) >> capacityMB_m;
    istringstream (field[2]) >> datarate_m;
```

updateMetaFromEMSN sets vsn_m, capacityMB_m and datarate_m but never eMSN_m. Only resetEMSN() assigns eMSN_m, and it is only reached through setVSN/setCapacity/setDatarate, which nothing calls. Consequently Mark6Module::getEMSN() is always '' after disks are added. Mark6::getSlot(eMSN) can never match, and sendStatusMessage sends empty msn1..4 fields (it takes the MSN from getEMSN() at Mark6.cpp:379-389). The 'if getEMSN()==""' test at Mark6.cpp:520 is true for every disk, so the module group is reset by each disk added.

**When it goes wrong:** Mount any module and call sendStatusMessage() or getSlot(emsn).

**Suggested fix:** Assign eMSN_m = eMSN in updateMetaFromEMSN after the 4-field check, or use getVSN() in the callers.

**Same pattern at:** [`libraries/mark6meta/src/Mark6.cpp:186`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L186), [`libraries/mark6meta/src/Mark6.cpp:379`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L379), [`libraries/mark6meta/src/Mark6.cpp:389`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L389), [`libraries/mark6meta/src/Mark6.cpp:520`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L520)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-3: sendStatusMessage indexes modules_m[0..3] regardless of the number of slots
<!-- review:issue MARK6META-3 key=3f2dff0cf7a9 unit=mark6meta -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark6meta/src/Mark6.cpp:381`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L378-L382) in `Mark6::sendStatusMessage` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
    // set bank MSNs  
    strncpy(dm.msn1, modules_m[0].getEMSN().c_str(), DIFX_MESSAGE_MARK6_MSN_LENGTH);
    strncpy(dm.msn2, modules_m[1].getEMSN().c_str(), DIFX_MESSAGE_MARK6_MSN_LENGTH);
    strncpy(dm.msn3, modules_m[2].getEMSN().c_str(), DIFX_MESSAGE_MARK6_MSN_LENGTH);
    strncpy(dm.msn4, modules_m[3].getEMSN().c_str(), DIFX_MESSAGE_MARK6_MSN_LENGTH);
```

modules_m is created with numSlots_m = controllers*2 entries (Mark6.cpp:96, 114-117). The function unconditionally reads modules_m[2] and modules_m[3] (and [1]). With a single SAS controller the vector holds only 2 modules, so this is an out-of-bounds read of non-trivial std::string objects, which is undefined behaviour and likely a crash.

**When it goes wrong:** A Mark6 (or test machine) with one detected SAS controller that sends status messages.

**Suggested fix:** Remove these four strncpy lines, since the per-slot loop below already fills them, or guard each one with `slot < numSlots_m`.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-4: modInit accepts slot == numSlots_m and indexes modules_m out of range
<!-- review:issue MARK6META-4 key=61b0982cdeb2 unit=mark6meta -->

- **Status:** open
- **Severity:** major · **Confidence:** high · **Category:** memory
- **Where:** [`libraries/mark6meta/src/Mark6.cpp:206`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L206-L215) in `Mark6::modInit` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
    if ((slot < 0) || (slot > numSlots_m))
        throw  Mark6Exception("Invalid slot number");

    initRawDevice_m = true;
    manageDeviceChange();

    //cout << "Number of disks in slot " << slot << ": " << modules_m[slot].getNumDiskDevices() << endl;

    if  (modules_m[slot].getNumDiskDevices() < 1)
        return;
```

The range check uses `slot > numSlots_m`, so slot == numSlots_m passes and modules_m[slot] is then accessed out of bounds at lines 214, 221, 281 and 282. The disk loops at 228 and 245 iterate diskIdx 0..getNumDiskDevices(). If the installed disks are not at positions 0..N-1, a disk at a higher position is never initialised or given a serial. This happens when a disk is missing from the module.

**When it goes wrong:** modInit(numSlots, vsn), or modInit on a module whose disks are at non-contiguous positions such as {0,2,7}.

**Suggested fix:** Use `slot >= numSlots_m`. Iterate diskIdx over 0..Mark6Module::MAXDISKS-1 and skip NULL devices.

**Same pattern at:** [`libraries/mark6meta/src/Mark6.cpp:228`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L228), [`libraries/mark6meta/src/Mark6.cpp:245`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L245)

**Notes:** _(anyone: add what you find, with your name)_
Helge: Fixed in commit d345301ee
---

### MARK6META-5: Device enumeration aborts on the first non-Mark6 disk (break instead of continue)
<!-- review:issue MARK6META-5 key=74d4e9cb5f09 unit=mark6meta -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** error-handling
- **Where:** [`libraries/mark6meta/src/Mark6.cpp:1309`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L1302-L1323) in `Mark6::enumerateDevices` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
                  try {
                      Mark6DiskDevice disk = newDeviceFromUdev(dev);
                      newDevices_m.push_back(disk);                   
                      devCount++;
                  } catch (exception& e) {
                      clog << e.what() << endl;
                      //clog << "Error" << endl;
                      break;
                  }
	    }
	    else if (devtype == "partition")
	    {   
		if (udev_device_get_sysname(dev) != NULL)
		{
			string partitionName = string(udev_device_get_sysname(dev));
			// add partition to disk device object
			if (addPartitionDevice(partitionName) != 0)
			{
			    throw Mark6Exception (string("Partition found (" + partitionName + ") without corresponding disk device") );              
			}
		}
	    }
```

newDeviceFromUdev throws Mark6Exception for any block device whose controller cannot be resolved (parseControllerId returns -1). This includes system SATA/NVMe disks and loop or ram devices of type 'disk'. The catch then does `break`, which ends the whole enumeration, so Mark6 disks sorted later are never found. If it were changed to `continue`, the later 'partition without corresponding disk device' throw (line 1320) would fire for the partitions of the skipped disk. In pollDevices the catch(...) also does `break` at line 828, which leaves `dev` un-unref'd (a udev_device leak) and abandons the remaining queued events. The enumerate loop also never calls udev_device_unref(dev).

**When it goes wrong:** A host with a non-SAS disk, such as the OS disk, enumerated before the Mark6 SAS disks, or a hotplug event for a non-SAS disk.

**Suggested fix:** Use `continue` in the catch blocks, unref dev, and ignore partitions whose parent disk was skipped instead of throwing.

**Same pattern at:** [`libraries/mark6meta/src/Mark6.cpp:827`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L827), [`libraries/mark6meta/src/Mark6.cpp:1320`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L1320)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-6: Partial mount failure leaves the first partition mounted and untracked
<!-- review:issue MARK6META-6 key=8945de7e2de1 unit=mark6meta -->

- **Status:** open
- **Severity:** major · **Confidence:** medium · **Category:** resource
- **Where:** [`libraries/mark6meta/src/Mark6DiskDevice.cpp:312`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6DiskDevice.cpp#L287-L316) in `Mark6DiskDevice::mountDisk` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
    for (int i=0; i<2; i++)
    {
        source = "/dev/" + partitions_m[i].deviceName;
        
        stringstream  dest;
        if (i == 0)
            dest << dataPath << getSlot()+1 << "/" << getPosition();
        else if (i==1)
            dest << metaPath << getSlot()+1 << "/" <<  getPosition();
        
        // cout << "mounting: " << source << " on "  << dest.str() << " controller: " << controllerId_m << " sasadress: " << sasAddress_m << endl;
        
        if (stat(dest.str().c_str(), &file) != 0)
        {
            throw Mark6MountException (string("Mount point " + dest.str() + " does not exist." ));
        }
        
        int ret = mount(source.c_str(), dest.str().c_str(), fsType_m.c_str(), mountOpts, "");
    
        if (ret == -1)
        {
            char buffer[ 256 ];
            char *errorMsg = strerror_r( errno, buffer, 256 );

            isMounted_m = false;
            throw Mark6MountException (string("Cannot mount  device " + source + " at " + dest.str() + ".  Reason: " + errorMsg));
        }
        
        partitions_m[i].mountPath = dest.str();
    }
```

The loop mounts the data partition and then the meta partition. If the second stat() or mount() fails, an exception is thrown with isMounted_m=false, but partition 0 stays mounted. manageDeviceChange (Mark6.cpp:477-488) catches the exception and requeues the device. Later removal only unmounts devices in mountedDevices_m, so the stale mount persists until cleanUp() at the next start. Each retry also re-mounts partition 0 on top of the existing mount.

**When it goes wrong:** The meta partition's mount point is missing, or mounting the meta partition fails, for example because of a damaged filesystem on a module being read.

**Suggested fix:** On failure, umount2 any partition already mounted in this call before throwing.

**Same pattern at:** [`libraries/mark6meta/src/Mark6.cpp:477`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L477)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-7: Mark6Meta copy constructor is empty and does not copy any members
<!-- review:issue MARK6META-7 key=6288f84843b6 unit=mark6meta -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** logic
- **Where:** [`libraries/mark6meta/src/Mark6Meta.cpp:33`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6Meta.cpp#L33-L35) in `Mark6Meta::Mark6Meta(const Mark6Meta&)` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
Mark6Meta::Mark6Meta(const Mark6Meta& orig) {
}

```

The user-defined copy constructor has an empty body. The copy gets an empty eMSN_m (not even the reset() value 'empty'), no serials and no group. Current copies (DiskDevice copy via assignment) happen to work, but `Mark6Meta meta = Mark6Meta();` at Mark6.cpp:220 or any pass-by-value silently loses data on pre-C++17 compilers and would in future code.

**When it goes wrong:** Any copy-construction of a Mark6Meta, for example when compiling with -std=c++11/14 without copy elision.

**Suggested fix:** Remove the user-defined copy constructor, or default it with `= default`.

**Same pattern at:** [`libraries/mark6meta/src/Mark6.cpp:220`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L220)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-8: parseMeta and unmountDisk index partitions_m[1] without checking for two partitions
<!-- review:issue MARK6META-8 key=9d8593175fe4 unit=mark6meta -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/mark6meta/src/Mark6DiskDevice.cpp:379`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6DiskDevice.cpp#L372-L380) in `Mark6DiskDevice::parseMeta` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
void Mark6DiskDevice::parseMeta()
{
    //cout << "Entering Mark6DiskDevice::parseMeta" << endl;
    if (partitions_m.size() == 0)
    {    
        return;
    }
    meta_m.parse(partitions_m[1].mountPath);
}
```

parseMeta only returns early when partitions_m is empty, then reads partitions_m[1]. With exactly one partition (allowed when initRawDevice_m is set, Mark6.cpp:469) this is out of bounds. mountPartition (line 219) uses `>` instead of `>=` against size(). unmountDisk uses partitions_m[0..1] unconditionally.

**When it goes wrong:** modInit path with a disk that has only one partition detected: mountDisk returns 0 and parseMeta is then called.

**Suggested fix:** Use `if (partitions_m.size() < 2) return;` in parseMeta, and `>=` in mountPartition.

**Same pattern at:** [`libraries/mark6meta/src/Mark6DiskDevice.cpp:219`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6DiskDevice.cpp#L219), [`libraries/mark6meta/src/Mark6DiskDevice.cpp:384`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6DiskDevice.cpp#L384)

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-9: sendActivityMessage sends an uninitialised struct with a possibly unterminated activeVsn
<!-- review:issue MARK6META-9 key=0b2c34dc5bb1 unit=mark6meta -->

- **Status:** open
- **Severity:** minor · **Confidence:** medium · **Category:** memory
- **Where:** [`libraries/mark6meta/src/Mark6.cpp:308`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L293-L317) in `Mark6::sendActivityMessage` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
    DifxMessageMark6Activity dm;

/*    typedef struct
{
        enum Mark6State state;
        char activeVsn[DIFX_MESSAGE_MARK6_MSN_LENGTH+2];
        unsigned int status;
        int scanNumber;
        char scanName[DIFX_MESSAGE_MAX_SCANNAME_LEN];
        long long position;     
        float rate;             
        double dataMJD;
} DifxMessageMark6Activity;
*/
    dm.state = MARK6_STATE_INITIALIZING;
    strncpy(dm.activeVsn, vsn.c_str() , DIFX_MESSAGE_MARK6_MSN_LENGTH);
    strncpy(dm.scanName, message.c_str() , DIFX_MESSAGE_MAX_SCANNAME_LEN-1);

    dm.scanNumber = 0;
    dm.position = slot;
    dm.rate = 0.0;
    dm.dataMJD = 0.0;

    //cout << "activity: " << vsn << " " << dm.activeVsn << " " << vsn.c_str() <<  " " << strlen(dm.activeVsn) << endl;
    difxMessageSendMark6Activity(&dm);
```

dm is a stack struct that is never zeroed. strncpy(activeVsn, vsn, DIFX_MESSAGE_MARK6_MSN_LENGTH) does not terminate the string when vsn has MSN_LENGTH or more characters, and the buffer is MSN_LENGTH+2 bytes. The remaining bytes and the `status` field are uninitialised stack data. These are serialised into the multicast message, so the receiver may read garbage or run past the string.

**When it goes wrong:** modInit with a vsn of 8 or more characters, for example a full 'VSN%1234' name or an eMSN.

**Suggested fix:** memset(&dm, 0, sizeof dm) before filling it in.

**Notes:** _(anyone: add what you find, with your name)_

---

### MARK6META-10: createMountPoint compares mkdir()'s return value to EACCES
<!-- review:issue MARK6META-10 key=87f4e361aed0 unit=mark6meta -->

- **Status:** open
- **Severity:** minor · **Confidence:** high · **Category:** error-handling
- **Where:** [`libraries/mark6meta/src/Mark6.cpp:163`](https://github.com/difx/difx/blob/7c326575d05c56853730b8add30a5a8a00e92e24/libraries/mark6meta/src/Mark6.cpp#L155-L170) in `Mark6::createMountPoint` (commit `7c326575d`)
- **Found:** 2026-11-12 by Claude (claude-sonnet-5-5)

```cpp
        if (stat(path.c_str(), &sb))
	{
        	ret = mkdir(path.c_str(), S_IRWXU | S_IRWXG | S_IROTH | S_IXOTH);
		if (ret == 0)
		{
			//cout << "created mount point: " << path << endl;
			return;
		}
		else if (ret == EACCES)
		{
			throw Mark6Exception (string("no permission to create mount point : " + path) );
		} 
		else
		{
			throw Mark6Exception (string("error creating mount point: " + path ) );
		}			
```

mkdir returns -1 on failure and sets errno, so `ret == EACCES` is never true and the permission-specific message is dead code. Every failure reports the generic 'error creating mount point', and the real cause is lost.

**When it goes wrong:** Running without permission to create /mnt/disks/N/M.

**Suggested fix:** Test `errno == EACCES` after `ret != 0`.

**Notes:** _(anyone: add what you find, with your name)_

---
