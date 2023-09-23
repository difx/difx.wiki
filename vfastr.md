##  Steps to take when a DiFX version bump occurs at NRAO, to keep V-FASTR running ## 

  - Create a new environment setup script /home/boom/difx/DiFX-trunk/setup_difx.$NEWDIFXVERSION (copy/paste the previous one and update the version of the VLBA DiFX setup script being called)
  - Create a new script /home/boom/difx/DiFX-trunk/bin/transient_dispatcher.$NEWDIFXVERSION (copy/paste the previous one and update the DiFX version of the setup file being sourced.)
  - Source the DiFX setup file that was just created (/home/boom/difx/DiFX-trunk/setup_difx.$NEWDIFXVERSION)
  - Go to /home/boom/difx/DiFX-trunk/svnarea/applications/difxfilterbank and make, make install
  - Go to the JPL svn area and recompile/reinstall
  - Kill the transient_daemon and restart (just to be safe)

###  Old notes on the V-FASTR system operations ### 


[vfastr_wiki_export_full.pdf](https://www.atnf.csiro.au/vlbi/dokuwiki/lib/exe/fetch.php/difx/vfastr_wiki_export_full.pdf)