### Message Passing Interface (MPI) Issues

The DiFX software correlator uses MPI for organizing the spawning of
processes on different computers and for transmitting data from one
process to another. MPI is used only for communication between mpifxcorr
processes. Messaging to other software is primarily done using multicast
XML documents; eVLBI uses direct TCP or UDP connections to datastream
nodes, and real-time fringe searching again uses a socket-based
approach; none of these comminication paths use MPI.

For the most part, the user of DiFX should not need to worry about the
version of DiFX installed. The user can, however, change the way MPI
runs DiFX through various command line parameters to the MPI launcher
program, mpirun. These options are in general MPI vendor and version
dependent. Some hints are in vendor specific sections below. Within the
DiFX software tree there is only one place where mpirun is embedded in a
script. That is within startdifx, a python script included in the
calcif2 source tree. Recent versions factor mpirun options to the top of
this file for ease of tuning. Long term a more appropriate configuration
location should be established. By default startdifx assumes OpenMPI and
also assumes that Infiniband is not being used -- an assumption with bad
performance impacts if you are indeed hoping to make use of Infiniband!

#### MPI rank

MPI assigns each process that it starts an integer identifier (called
rank) that is used to refer back to that process. The first process has
rank 0, the next rank 1, and so on. mpifxcorr makes use of the "rank" to
assign to each process its purpose. Rank 0 is always the manager node.
In a correlation with N datastreams, ranks 1 through N are datastream
nodes, ordered by their occurrence in the .input file. The remainder
(rank \> N) are processing nodes.

#### Setting MPI options

The environment variable DIFX_MPIRUNOPTIONS is supported by startdifx (a utility living in the mpifxcorr source directory) and mk5daemon (a separate utility that can be used to start DiFX based on a difx message).  To the extent possible, so as to keep the source code flexible, these options should not be hard coded into applications.

#### Supported MPI implementations

DiFX uses a relatively small subset of the MPI specification. (FIXME --
I think MPI specification version 1 is all that is actually needed).
MPICH and OpenMPI have been shown to work.

##### OpenMPI

A vast majority of known DiFX installations use OpenMPI (available at
[www.openmpi.org](configcode)). OpenMPI is in active development by many
major corporations, research institutes, and universities. It rather
simply compiles and installs, making use of the GNU configuration tools.
OpenMPI makes use of a "modular component architecture" where various
subsystems (schedulers, transport layer, ...) can each be tuned at
run-time for a particular application. 

Some mpirun options that have been employed by users of DiFX include:

- `--mca btl ^udapl,openib` This option turns off support for Infiniband
  and hence prevents a warning message from appearing in cases where
  infiniband is not available. This should be excluded from systems that
  actually want to use Infiniband.
- `--mca mpi_yield_when_idle 1` This option turns off overly greedy
  polling of a network socket to reduce CPU usage. For DiFX, latency is
  not a problem due to the generous buffering at every stage so this
  should only improve performance.
- `--mca rmaps seq` This option tells mpirun to assign monotonicly
  increasing MPI rank strictly according to the ordering of entries in
  the machines file. Without this, OpenMPI takes liberties and will
  change the ordering if the same machine is listed more than once. This
  option can be useful if it is necessary to run more than one mpifxcorr
  process (which itself can have multiple threads) on one machine.

Note that with different releases of openmpi different command line options are available.  Some as of July 13, 2026, using openmpi version 4.1.8, NRAO finds the following options produce good results: `--mca rmaps seq --bind-to none --mca pml ucx --mca btl ^uct,ofi --mca mtl ^ofi --mca mpi_yield_when_idle 1`

#### Some MPI pitfalls

* Mixing widely disparate Infiniband hardware (e.g., ConnectX-2 with ConnectX-5) can result in warnings or errors that make little sense and impact ability to start MPI processes.
* It can be easy to unintentionally mix openmpi versions if your cluster has multiple versions installed.  To prevent this:
  * Make sure all servers have the same versions installed
  * Make sure the user running DiFX has the same environment on all of the servers
  * When executing `mpirun`, do so using the full path, e.g., `/opt/openmpi-4.1.8/bin/mpirun`
* Some versions of openmpi, or its new dependency called ucx, are flawed for use on some hardware!  The stock version that comes with RHEL 9.6 falls in this category.

#### Some suggestions for diagnosing MPI issues

* Compile your own MPI infrastructure using versions you trust.  If the system version is still installed, make sure that only the desired version is used (both in execution and during compilation time)
* Run something simple like `mpirun -host server1,server2 --mpioptions hostname`  (change `server1,server2` and `--mpioptions` as appropriate) to make sure the connectivity of the servers can be established and no major warnings arise.
* Make use the mpispeed communication benchmarking program to make sure you are getting expected performance.  This utility comes with mpifxcorr.