This wiki compiles information for users and developers of the DiFX software correlator. It can be used to keep up with changes in the software that might affect your instruments, find detailed information about how to achieve niche applications, instructions on how to contribute back to the software development, and more.

If anything is weird about this wiki, [email Mars](mailto:m.buttfield-addison@utas.edu.au) and let her know.

## Important Links

* [[News]] - The latest releases of DiFX, important notes, etc.
* [[Meetings|meetings-index]] - Attendance lists, action items, minutes, and more
* [[FAQs]] - Answers to your DiFX questions
* [[Change Log]] - A history of the changes made with each DiFX release (maintained since DiFX2.0)

### External Resources

* [Reference Manual](https://github.com/difx/difx/wiki/media/difxuserguide.pdf)
* [(Archived) Google Groups Page](https://groups.google.com/forum/#!forum/difx-users)
* [Users' Mailing List Sign-Up](https://listmgr.nrao.edu/mailman/listinfo/difx-users)
* [Developers' Mailing List Sign-Up](https://listmgr.nrao.edu/mailman/listinfo/difx-developers)
* [Generated Docs (Haystack)](http://www.haystack.mit.edu/tech/vlbi/difx/index.html)
* [Initial Code from 10th September 2008 (tarball.tgz))](https://github.com/difx/difx/wiki/media/difx_lofar.20080910.tgz)

### Core Programs in DiFX

| Program Name | Purpose |
|:--|:--|
| [`mpifxcorr`](mpifxcorr) | The software correlator itself |
| [`vex2difx`](vex2difx) | Makes `.input` and other files used by `mpifxcorr` from supplied `.vex` file |
| [`difx2fits`](difx2fits) | Takes the output of `mpifxcorr` and generate `.FITS` files |
| [`difx2mark4`](difx2mark4) | Takes the output of `mpifxcorr` and generates Mark4 format files |
| [`difx2profile`](difx2profile) | Takes the output of `mpifxcorr` and averages data of all antennas over the entire time, in preparation of `profile2binconfig.py`. Related to pulsar processing |
| [`difxcalc`](difxcalc) | Takes `.calc` file made by `vex2difx` and calculates delay model (`.im`) file using built-in CALC 11 model |
| [`calcif2`](calcif2) | Wrapper for `difxcalc` or `CalcServer`. Being phased out along with `CalcServer` in favor of `difxcalc` |
| [`CalcServer`](calcserver) | A service that makes calls to the CALC program (Calc9) upon request by an RPC call, easiest started with `startCalcServer` |

For a full list of sub-programs and utilities, see [/difx-programs](difx-programs).

## Specialised Usage

* [[Amplitude Scaling|amplitude-scaling]]
* [[Complex Sampling in Vex|complex-sampling-in-vex]]
* [[Geodesy|geodesy]]
* [[High Spectral Resolution|high-spectral-resolution]]
* [[Logging|logging]]
* [[Mark5 Modules|mark5-modules]]
* [[Mark6 Support|mark6-support]]
* [[PhaseCal Extraction|phase-cal-extraction]]
* [[Pulsar Binning|pulsar-binning]]
* [[Near-Field/Spacecraft Observing|spacecraft-observing]]
* [[Using PLPlot|using-plplot]]

## Development

* [[Contribution|contribution]] - How to contribute using git-flow
* [[Testing Datasets|test-datasets]] - Example datasets and scripts to test and benchmark your installation of DiFX
* [[Results|benchmark-results]] - Posted benchmarking and verification results for comparison purposes

### Code Quality

* [[static-analysis]] - Static-analysis results (compiler warnings, clang-tidy, cppcheck, ruff, shellcheck, typos) for the dev branch
* [[code-review]] - Claude Review for the dev branch