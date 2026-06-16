# Software Installation and Dependencies

Last revised: 2026-06-15

This page explains how to build and run `dune-tms`. The recommended path is to build on the DUNE GPVMs, where the needed software environment is provided by the setup scripts.

For questions, ask in the DUNE Slack channel `#nd_muon_spectrometer`.

## Recommended path: DUNE GPVMs

This is the standard way most users should build and run `dune-tms`.

### 1. Log in to a DUNE GPVM

Use your Fermilab account and Kerberos credentials. For example:

```bash
kinit yourusername@FNAL.GOV
ssh dunegpvmXX.fnal.gov
```

Replace `XX` with the GPVM number you want to use.

### 2. Clone `dune-tms`

Use your DUNE app area:

```bash
cd /exp/dune/app/users/${USER}
git clone git@github.com:DUNE/dune-tms.git
cd dune-tms
```

If SSH cloning is not set up, HTTPS should also work:

```bash
git clone https://github.com/DUNE/dune-tms.git
cd dune-tms
```

If `git clone git@github.com:...` fails because SSH authentication is not set up, follow GitHub's official SSH-key instructions: [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

### 3. Set up the environment and build

On the normal GPVM environment:

```bash
source setup_FNAL.sh
make
```

This should build the main executables, including `ConvertToTMSTree.exe`.

### 4. Run on an edep-sim file

A typical command is:

```bash
ConvertToTMSTree.exe input_edep_file.root output_tmsreco_file.root
```

For useful production input files, especially spill-like edep-sim files for local testing, see [Datasets](Datasets).

## SL7 container option on the GPVMs

Some workflows may need the older SL7 environment. On the GPVMs, enter the SL7 container with:

```bash
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell \
  --shell=/bin/bash \
  -B /cvmfs,/exp,/nashome,/pnfs/dune,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf \
  --ipc --pid \
  /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```

Then set up and build inside the container with:

```bash
cd /exp/dune/app/users/${USER}/dune-tms
. setup.sh
make
```

If you previously built in a different environment, run `make clean` before rebuilding in SL7.

## Local/developer installs

Local installs are possible, but they are more advanced and less standardized than the GPVM setup. Use this path if you are developing outside the FNAL environment or need a local build for debugging.

The notes below were written for Ubuntu 22.04 and may need adjustment on other distributions.

### System packages

Install common build dependencies:

```bash
sudo apt-get install \
  libgl2ps-dev \
  gfortran \
  libpcre3-dev \
  xlibmesa-glu-dev \
  libglew-dev \
  libftgl-dev \
  libmysqlclient-dev \
  libfftw3-dev \
  libcfitsio-dev \
  graphviz-dev \
  libavahi-compat-libdnssd-dev \
  libldap2-dev \
  python3-dev \
  python3-numpy \
  libxml2-dev \
  libkrb5-dev \
  libgsl0-dev \
  qtwebengine5-dev \
  nlohmann-json3-dev
```

### ROOT

One option is to use a precompiled ROOT release:

```bash
cd /path/where/you/want/root
wget -q https://root.cern/download/root_v6.30.02.Linux-ubuntu22.04-x86_64-gcc11.4.tar.gz
tar xzf root_v6.30.02.Linux-ubuntu22.04-x86_64-gcc11.4.tar.gz
source $PWD/root/bin/thisroot.sh
export ROOT_DIR=$PWD/root
```

### Geant4

One option is to use a precompiled Geant4 release:

```bash
cd /path/where/you/want/geant4
wget -q https://cern.ch/geant4-data/releases/lib4.10.7.p04/Linux-g++8.3.0-CC7.tar.gz
tar xzf Linux-g++8.3.0-CC7.tar.gz
export GEANT_DIR=$PWD/Geant4-10.7.4-Linux
export PATH=$PATH:$GEANT_DIR/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$GEANT_DIR/lib64
```

### edep-sim

Build edep-sim from source:

```bash
cd /path/where/you/want/edep-sim
git clone git@github.com:ClarkMcGrew/edep-sim.git
cd edep-sim
export EDEPSIM_DIR=$PWD
mkdir -p Linux build
cd build
cmake ../ \
  -DVDT_LIBRARY=$ROOT_DIR/lib/libvdt.so \
  -DVDT_INCLUDE_DIR=$ROOT_DIR/include/ \
  -DCMAKE_MODULE_PATH=$ROOT_DIR/cmake:$GEANT_DIR \
  -DROOT_DIR=$ROOT_DIR \
  -DGeant4_DIR=$GEANT4_DIR \
  -DEDEPSIM_READONLY=FALSE \
  -DCMAKE_INSTALL_PREFIX=$EDEPSIM_DIR/Linux
make
make install
```

If SSH cloning is not set up, use HTTPS instead:

```bash
git clone https://github.com/ClarkMcGrew/edep-sim.git
```

## Building `dune-tms` locally

Clone the repository:

```bash
cd /path/where/you/want/dune-tms
git clone git@github.com:DUNE/dune-tms.git
cd dune-tms
```

### CMake build

If ROOT, Geant4, and edep-sim are already set up in your environment, a CMake build should look like:

```bash
mkdir build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=../Linux
make
make install
```

### Classic Make build

The classic Make build can be used by pointing to edep-sim and Geant4 include/library paths:

```bash
EDEPSIM_LIB=$EDEPSIM_DIR/Linux/lib \
EDEPSIM_INC=$EDEPSIM_DIR/Linux/include \
CLHEP_INC=$GEANT4_DIR/include/Geant4 \
make
```

## Related pages

- [Datasets](Datasets): where to find useful input/output files
- [Tutorial](Tutorial): first-run walkthrough
- [dune-tms Primer](dune-tms-Primer): code organization and processing flow
- [TMS Simulation](TMS-Simulation): detector-simulation model
- [Output File Contents](Output-File-Contents): output ROOT trees
