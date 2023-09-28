

# Installation
This installation has you copying from git. Make sure you are have `kinit`. Also may need to log in with `ssh -KY` to get `git clone` to work.
<pre>
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
cd your_working_dir, want a subdirectory of /dune/app/users/${USER}/some_project_name
git clone git@github.com:DUNE/dune-tms.git
cd dune-tms
. setup.sh 
</pre>

To make the dune-tms code for running ConvertToTMSTree.exe
ConvertToTMSTree.exe runs the detector simulation and event reconstruction
This step is not needed for plotting.
<pre>
cd build 
make
make install
</pre>
More info see: 
https://github.com/DUNE/dune-tms


# Setup
This needs to be done every time you start a new terminal.
<pre>
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
cd your_working_directory
. setup.sh
</pre>

# Plotting
Scripts are in
`dune-tms/scripts`
The .cpp scripts are out of date, but being updated by Sushil and Xiaoyan:
Assuming you have a target root file, running on the cpp files works like this:

`root -l -b -q -x 'muonke.cpp("/dune/data/users/kleykamp/2023-09-15_fix_muon_ke.tmsreco.root")'`

If your file is in `/pnfs`, then you need to find the path using `pnfs2xrootd`. See xrootd section below. If you have many individual files, see "Combining root files" section below.

## Plotting in python (Not in git yet)
Also working on python scripts:
<pre>
python make_hists.py --help
optional arguments:
  -h, --help            show this help message and exit
  --outdir OUTDIR       The output dir. Will be made if it doesn't exist.
  --name NAME           The name of the output files.
  --indir INDIR         The location of the input tmsreco files
  --inlist INLIST       The input filelist
  --allow_overwrite, --no-allow_overwrite
                        Allow the output file to overwrite
</pre>
And
python make_plots.py --help

Example,
`python make_hists.py --indir /pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-09-15_fix_muon_ke/tmsreco/FHC/00m/00/ --allow_overwrite`

# Combining root files
We can combine root files to use more than one input file in muonke.cpp. Here's an example assuming `2023-09-15_fix_muon_ke.tmsreco.root` is your output file and you're merging all files in `/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-09-15_fix_muon_ke/tmsreco/FHC/00m/00/`. The code is using the `hadd` utility to add the TTrees inside each root file. Hadding ttree files can speed things up because there's less overhead. The `setup` command sets up `pnfs2xrootd` which isn't setup by default in the regular setup script. That's needed because you don't want to read root files directly. 
<pre>
setup -j duneutil v09_78_03d01 -q e20:prof
hadd -f /dune/data/users/kleykamp/2023-09-15_fix_muon_ke.tmsreco.root $(find /pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-09-15_fix_muon_ke/tmsreco/FHC/00m/00/ -name "*root" -exec pnfs2xrootd {} \;)
</pre>

# xrootd 
Using xrootd is super important. It prevents overloading of the servers. You can use `pnfs2xrootd  <filename>`. First set up `pnfs2xrootd` by loading `duneutil`, which isn't set up by default.
<pre>
setup -j duneutil v09_78_03d01 -q e20:prof 
pnfs2xrootd /pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-09-15_
fix_muon_ke/tmsreco/FHC/00m/00/neutrino.0_1671124115.tmsreco.root 
# output
root://fndca1.fnal.gov:1094//pnfs/fnal.gov/usr/dune/persistent/users/kleykamp/nd_production_output/2023-09-15_fix_muon_ke/tmsreco/FHC/00m/
00/neutrino.0_1671124115.tmsreco.root
</pre>
There's also `samweb2xrootd` if you have a file in sam. See [this issue for more information.](https://github.com/DUNE/FAQ/issues/14)

# Example edep files to run with ConvertToTMSTree
Simple example files edep files which are inputs to ConvertToTMSTree (these cannot be used for the plotting scripts above, which expect tmsreco.root files). The first has 1 event per spill. The second has an overlay simulation without rock samples.

`/pnfs/dune/persistent/users/kleykamp/example_edep_file_with_single_event_per_spill.root`

`/pnfs/dune/persistent/users/kleykamp/example_edep_file_with_overlay.root`

To run more, you probably should ask production. There is [this script](https://github.com/DUNE/ND_Production/blob/main/scripts/ProcessND.py) to do it manually if it's a medium amount. Here are some files to to run over.

`/pnfs/dune/persistent/users/kleykamp/nd_production_output`

This one has decent statistics with 1 event per spill. 

`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2022-12-15_simple_spill/edep`

Also, 

`/pnfs/dune/persistent/users/marshalc/LArTMSProductionJun23withLArCV/edep/FHC/00m/00`
