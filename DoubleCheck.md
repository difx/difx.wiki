As Adam mentioned in the email.

We should double check the commits when we were doing the migration to make sure all the source code are correct and synchronize with our trunk in SVN.

All the files that had been updated after v2.8.1 in trunk/dev can be easily access here 🔗  
 https://github.com/difx/difx/commit/5db38bf2f413cf54aa5ee81a31af378b8393e000 

In this page , you can scroll down hear, then you can check all the changes that had been made.

<img width="1920" alt="dev-diffs" src="https://github.com/difx/difx/assets/1579662/011bfa74-13e6-4f7a-ad86-c14c2c873067">

You can also check some files using the Filter function as following:

<img width="1936" alt="dev-diffs-filter" src="https://github.com/difx/difx/assets/1579662/e7f5decc-92df-4a7c-bab5-f2f2b98e1a09">



All of these can also be done using the following command after you clone the difx repo , details in [[Contribution|contribution]] :

```bash
$ git show 5db38bf2f
```


Currently, the main changes are in the following directory or files in brief:

```
    #       applications/calcif2/src/difxvmf.c
    #       applications/calcif2/src/vmf.c

    #       applications/difx2fits/ChangeLog
    #       applications/difx2fits/src/difx2fits.c
    #       applications/difx2fits/src/sniffer.c
    #       applications/difx2fits/utils/apd2antenna
    #       applications/difx2fits/utils/bp2antenna

    #       applications/difxcalc11/Makefile.am
    #       applications/difxcalc11/src/d_out.f

    #       applications/espresso/lbafilecheck.py
    #       applications/polconvert/ChangeLog

    #       applications/vex2difx/ChangeLog
    

    #       applications/vex2difx/trunk/src/zoomfreq.h
    #       install-difx
    #       libraries/difxio/ChangeLog

    #       libraries/python/difxfile/difxmachines.py
    #       libraries/python/difxplot/auto.py

    #       libraries/vdifio/ChangeLog
    #       mpifxcorr/ChangeLog
    #       mpifxcorr/src/configuration.cpp
    #       mpifxcorr/utils/genmachines.py
    #       setup.bash
    #       setup.csh
    #       sites/MPIfR/GMVA/evnGPS.py
    
    #       sites/NRAO/SniffPlots/utilities/difxsniff
    #       utilities/vdifsim/README
```




Details are:

```
commit 5db38bf2f413cf54aa5ee81a31af378b8393e000
Merge: a7a07f783 980d6c4ae
Author: Shaoguang Guo(Sky & Star) <sgguo@shao.ac.cn>
Date:   Fri Sep 22 23:13:27 2023 +0800

    Merge branch 'dev'
    
    # Conflicts:
    #       applications/calcif2/src/difxvmf.c
    #       applications/calcif2/src/vmf.c
    #       applications/difx2fits/ChangeLog
    #       applications/difx2fits/src/difx2fits.c
    #       applications/difx2fits/src/sniffer.c
    #       applications/difx2fits/utils/apd2antenna
    #       applications/difx2fits/utils/bp2antenna
    #       applications/difxcalc11/Makefile.am
    #       applications/difxcalc11/src/d_out.f
    #       applications/espresso/lbafilecheck.py
    #       applications/polconvert/ChangeLog
    #       applications/polconvert/configure.ac
    #       applications/polconvert/src/Changelog
    #       applications/polconvert/src/Makefile.am
    #       applications/polconvert/src/PP/checkpolconvertfringe.py
    #       applications/polconvert/src/PP/deploy.sh
    #       applications/polconvert/src/PP/difxcmp.sh
    #       applications/polconvert/src/PP/runpolconvert.py
    #       applications/polconvert/src/PP/singlepolsolve.py
    #       applications/polconvert/src/_PolGainSolve.cpp
    #       applications/polconvert/src/polconvert.xml
    #       applications/polconvert/src/task_polconvert.py
    #       applications/vex2difx/ChangeLog
    #       applications/vex2difx/configure.ac
    #       applications/vex2difx/sampledata/Makefile.am
    #       applications/vex2difx/sampledata/applycorrparams.cpp
    #       applications/vex2difx/sampledata/applycorrparams.h
    #       applications/vex2difx/sampledata/autobands.cpp
    #       applications/vex2difx/sampledata/autobands.h
    #       applications/vex2difx/sampledata/corrparams.cpp
    #       applications/vex2difx/sampledata/corrparams.h
    #       applications/vex2difx/sampledata/evladefaults.h
    #       applications/vex2difx/sampledata/freq.cpp
    #       applications/vex2difx/sampledata/freq.h
    #       applications/vex2difx/sampledata/job.cpp
    #       applications/vex2difx/sampledata/job.h
    #       applications/vex2difx/sampledata/jobflag.cpp
    #       applications/vex2difx/sampledata/jobflag.h
    #       applications/vex2difx/sampledata/jobgroup.cpp
    #       applications/vex2difx/sampledata/jobgroup.h
    #       applications/vex2difx/sampledata/makejobs.cpp
    #       applications/vex2difx/sampledata/makejobs.h
    #       applications/vex2difx/sampledata/mediachange.cpp
    #       applications/vex2difx/sampledata/mediachange.h
    #       applications/vex2difx/sampledata/parserhelp.cpp
    #       applications/vex2difx/sampledata/parserhelp.h
    #       applications/vex2difx/sampledata/sanitycheck.cpp
    #       applications/vex2difx/sampledata/sanitycheck.h
    #       applications/vex2difx/sampledata/shelves.cpp
    #       applications/vex2difx/sampledata/shelves.h
    #       applications/vex2difx/sampledata/testmerge.cpp
    #       applications/vex2difx/sampledata/testvex.cpp
    #       applications/vex2difx/sampledata/testvex.h
    #       applications/vex2difx/sampledata/timeutils.cpp
    #       applications/vex2difx/sampledata/timeutils.h
    #       applications/vex2difx/sampledata/vex2difx.cpp
    #       applications/vex2difx/sampledata/vex2v2d.cpp
    #       applications/vex2difx/sampledata/vexpeek.cpp
    #       applications/vex2difx/sampledata/zoomfreq.cpp
    #       applications/vex2difx/sampledata/zoomfreq.h
    #       applications/vex2difx/src/Makefile.am
    #       applications/vex2difx/src/applycorrparams.cpp
    #       applications/vex2difx/src/applycorrparams.h
    #       applications/vex2difx/src/autobands.cpp
    #       applications/vex2difx/src/autobands.h
    #       applications/vex2difx/src/corrparams.cpp
    #       applications/vex2difx/src/corrparams.h
    #       applications/vex2difx/src/evladefaults.h
    #       applications/vex2difx/src/freq.cpp
    #       applications/vex2difx/src/freq.h
    #       applications/vex2difx/src/job.cpp
    #       applications/vex2difx/src/job.h
    #       applications/vex2difx/src/jobflag.cpp
    #       applications/vex2difx/src/jobflag.h
    #       applications/vex2difx/src/jobgroup.cpp
    #       applications/vex2difx/src/jobgroup.h
    #       applications/vex2difx/src/makejobs.cpp
    #       applications/vex2difx/src/makejobs.h
    #       applications/vex2difx/src/mediachange.cpp
    #       applications/vex2difx/src/mediachange.h
    #       applications/vex2difx/src/parserhelp.cpp
    #       applications/vex2difx/src/parserhelp.h
    #       applications/vex2difx/src/sanitycheck.cpp
    #       applications/vex2difx/src/sanitycheck.h
    #       applications/vex2difx/src/shelves.cpp
    #       applications/vex2difx/src/shelves.h
    #       applications/vex2difx/src/testmerge.cpp
    #       applications/vex2difx/src/testvex.cpp
    #       applications/vex2difx/src/testvex.h
    #       applications/vex2difx/src/timeutils.cpp
    #       applications/vex2difx/src/timeutils.h
    #       applications/vex2difx/src/vex2difx.cpp
    #       applications/vex2difx/src/vex2v2d.cpp
    #       applications/vex2difx/src/vexpeek.cpp
    #       applications/vex2difx/src/zoomfreq.cpp
    #       applications/vex2difx/src/zoomfreq.h
    #       applications/vex2difx/trunk/src/Makefile.am
    #       applications/vex2difx/trunk/src/applycorrparams.cpp
    #       applications/vex2difx/trunk/src/applycorrparams.h
    #       applications/vex2difx/trunk/src/autobands.cpp
    #       applications/vex2difx/trunk/src/autobands.h
    #       applications/vex2difx/trunk/src/corrparams.cpp
    #       applications/vex2difx/trunk/src/corrparams.h
    #       applications/vex2difx/trunk/src/evladefaults.h
    #       applications/vex2difx/trunk/src/freq.cpp
    #       applications/vex2difx/trunk/src/freq.h
    #       applications/vex2difx/trunk/src/job.cpp
    #       applications/vex2difx/trunk/src/job.h
    #       applications/vex2difx/trunk/src/jobflag.cpp
    #       applications/vex2difx/trunk/src/jobflag.h
    #       applications/vex2difx/trunk/src/jobgroup.cpp
    #       applications/vex2difx/trunk/src/jobgroup.h
    #       applications/vex2difx/trunk/src/makejobs.cpp
    #       applications/vex2difx/trunk/src/makejobs.h
    #       applications/vex2difx/trunk/src/mediachange.cpp
    #       applications/vex2difx/trunk/src/mediachange.h
    #       applications/vex2difx/trunk/src/parserhelp.cpp
    #       applications/vex2difx/trunk/src/parserhelp.h
    #       applications/vex2difx/trunk/src/sanitycheck.cpp
    #       applications/vex2difx/trunk/src/sanitycheck.h
    #       applications/vex2difx/trunk/src/shelves.cpp
    #       applications/vex2difx/trunk/src/shelves.h
    #       applications/vex2difx/trunk/src/testmerge.cpp
    #       applications/vex2difx/trunk/src/testvex.cpp
    #       applications/vex2difx/trunk/src/testvex.h
    #       applications/vex2difx/trunk/src/timeutils.cpp
    #       applications/vex2difx/trunk/src/timeutils.h
    #       applications/vex2difx/trunk/src/vex2difx.cpp
    #       applications/vex2difx/trunk/src/vex2v2d.cpp
    #       applications/vex2difx/trunk/src/vexpeek.cpp
    #       applications/vex2difx/trunk/src/zoomfreq.cpp
    #       applications/vex2difx/trunk/src/zoomfreq.h
    #       install-difx
    #       libraries/difxio/ChangeLog
    #       libraries/python/difxfile/difxmachines.py
    #       libraries/python/difxplot/auto.py
    #       libraries/vdifio/ChangeLog
    #       mpifxcorr/ChangeLog
    #       mpifxcorr/src/configuration.cpp
    #       mpifxcorr/utils/genmachines.py
    #       setup.bash
    #       setup.csh
    #       sites/MPIfR/GMVA/evnGPS.py
    #       sites/MPIfR/difxdb/difxarchive/difxarchive.py
    #       sites/MPIfR/difxdb/difxexport/difxexport.py
    #       sites/MPIfR/difxdb/prepDifx/prepDifx.py
    #       sites/MPIfR/hops/packHops.py
    #       sites/MPIfR/mark5/m5fixtrack/m5fixtrack.c
    #       sites/MPIfR/misc/difxresource/difxresource.py
    #       sites/MPIfR/misc/difxslurm/difxslurm
    #       sites/NRAO/SniffPlots/utilities/difxsniff
    #       sites/NRAO/bin/StartVLBADRS
    #       sites/NRAO/bin/StartVLBAMIB
    #       sites/NRAO/bin/builddifx
    #       sites/NRAO/bin/builddifx.DIFX-2.0.1
    #       sites/NRAO/bin/builddifx.DIFX-2.1
    #       sites/NRAO/bin/builddifx.DIFX-DEVEL
    #       sites/NRAO/bin/copyOTX
    #       sites/NRAO/bin/copyScripts
    #       sites/NRAO/bin/difxbuild
    #       sites/NRAO/bin/difxbuild2
    #       sites/NRAO/bin/difxspeed
    #       sites/NRAO/bin/plotapd
    #       sites/NRAO/bin/plotbp
    #       sites/NRAO/bin/plotgps
    #       sites/NRAO/bin/plotts
    #       sites/NRAO/bin/plotwt
    #       sites/NRAO/bin/remotem6modsmartdata.py
    #       sites/NRAO/bin/runbuilddifx.DIFX-2.0.1
    #       sites/NRAO/bin/runbuilddifx.DIFX-2.1
    #       sites/NRAO/bin/runbuilddifx.DIFX-DEVEL
    #       sites/NRAO/bin/rundebugmpifxcorr.DIFX-2.0.1
    #       sites/NRAO/bin/rundebugmpifxcorr.DIFX-2.1
    #       sites/NRAO/bin/rundebugmpifxcorr.DIFX-DEVEL
    #       sites/NRAO/bin/rundifx2fits.DIFX-2.0.1
    #       sites/NRAO/bin/rundifx2fits.DIFX-2.1
    #       sites/NRAO/bin/rundifx2fits.DIFX-DEVEL
    #       sites/NRAO/bin/runmpifxcorr
    #       sites/NRAO/bin/runmpifxcorr.DIFX-1.5
    #       sites/NRAO/bin/runmpifxcorr.DIFX-1.5.2
    #       sites/NRAO/bin/runmpifxcorr.DIFX-1.5.3
    #       sites/NRAO/bin/runmpifxcorr.DIFX-1.5.4
    #       sites/NRAO/bin/runmpifxcorr.DIFX-2.0.0
    #       sites/NRAO/bin/runmpifxcorr.DIFX-2.0.1
    #       sites/NRAO/bin/runmpifxcorr.DIFX-2.1
    #       sites/NRAO/bin/runmpifxcorr.DIFX-DEVEL
    #       sites/NRAO/bin/runmpifxcorr.DIFX-PCAL
    #       sites/NRAO/bin/runmpifxcorrfake.DIFX-2.1
    #       sites/NRAO/bin/runmpifxcorrfake.DIFX-DEVEL
    #       sites/NRAO/bin/runmpispeed
    #       sites/NRAO/bin/usnomod.sh
    #       utilities/trunk/xcube/api_docs/html/search/all_61.js
    #       utilities/trunk/xcube/api_docs/html/search/functions_61.js
    #       utilities/vdifsim/README
    #       utilities/xcube/api_docs/html/search/all_61.js
    #       utilities/xcube/api_docs/html/search/all_6d.js
```
