# Tutorial: First `dune-tms` Run

Last revised: 2026-06-15

This tutorial walks through a first successful `dune-tms` run: build the code, choose an input file, run detector simulation + reconstruction, and inspect the output.

For installation details, see [Software Installation and Dependencies](Software-Installation-and-Dependencies). For the detector-simulation model, see [TMS Simulation](TMS-Simulation). For the code architecture, see [dune-tms Primer](dune-tms-Primer).

## Goal

By the end of this tutorial, you should be able to:

1. build `dune-tms` on the DUNE GPVMs
2. run `ConvertToTMSTree.exe` on an edep-sim file
3. confirm that an output ROOT file was produced
4. identify the main output trees
5. know where to go next for validation, plotting, or code changes

## Recommended environment

The recommended environment is a DUNE GPVM.

```bash
kinit yourusername@FNAL.GOV
ssh dunegpvmXX.fnal.gov
```

GPVMs should be used for interactive development, small tests, and debugging. They should not be used for sustained large-scale production. Large production requests should go through the ND production team.

## Get and build the code

Clone and build in your DUNE app area:

```bash
cd /exp/dune/app/users/${USER}
git clone git@github.com:DUNE/dune-tms.git
cd dune-tms
source setup_FNAL.sh
make
```

If SSH cloning is not set up, HTTPS should also work:

```bash
git clone https://github.com/DUNE/dune-tms.git
```

For GitHub SSH setup, use GitHub's official documentation: [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

## Alternative: SL7 container

Some workflows may need the older SL7 environment. Enter the SL7 container with:

```bash
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell \
  --shell=/bin/bash \
  -B /cvmfs,/exp,/nashome,/pnfs/dune,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf \
  --ipc --pid \
  /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```

Then set up and build with:

```bash
cd /exp/dune/app/users/${USER}/dune-tms
. setup.sh
make
```

If you already built in a different environment, run `make clean` before rebuilding inside SL7.

## Choose an input file

`ConvertToTMSTree.exe` runs on edep-sim ROOT files.

For local `dune-tms` development, the most useful inputs are usually **spill-like edep-sim files** from official production. These already group events into spill-like units and are useful for testing detector-simulation, time-slicing, reconstruction, and output changes.

For example, MicroProdN4p1 spill-like files are under:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1/run-spill-build/MicroProdN4p1_NDComplex_FHC.spill.full/
```

See [Datasets](Datasets) for more sample locations and for the distinction between:

- individual edep-sim event files
- spill-like edep-sim files
- existing TMS reconstruction output

For a first test, pick one small edep-sim ROOT file from a spill-like directory.

## Run detector simulation and reconstruction

The executable is:

```bash
ConvertToTMSTree.exe input_edep_file.root output_tmsreco_file.root
```

Example pattern:

```bash
ConvertToTMSTree.exe \
  /path/to/input_edep_file.root \
  /path/to/output_tmsreco_file.root
```

If you omit the output filename, `ConvertToTMSTree.exe` writes an output file next to the input using the input filename with `_output.root` appended before the final extension.

For example:

```bash
ConvertToTMSTree.exe input.root
```

writes:

```text
input_output.root
```

## Limit the number of events for testing

For quick tests, it is often useful to process only a small number of events. The maximum number of events is controlled in:

```text
config/TMS_Default_Config.toml
```

Look for:

```toml
[Applications]
MaximumNEvents = -1
```

Set `MaximumNEvents` to a small positive number for a quick smoke test, for example:

```toml
MaximumNEvents = 10
```

Set it back to `-1` to process all entries.

## Time slicing

The time slicer is controlled in:

```text
config/TMS_Default_Config.toml
```

Look for:

```toml
[Recon.Time]
RunTimeSlicer = true
```

For modern spill-like production inputs, running with the time slicer on is usually the relevant default. Be aware that:

- `Reco_Tree`, `Truth_Info`, and `Line_Candidates` are filled for reconstructed events/time slices
- `Truth_Spill` is spill-level

This distinction matters when computing efficiencies or matching reconstructed tracks back to truth.

## Inspect the output file

After the run finishes, check that the output file exists:

```bash
ls -lh output_tmsreco_file.root
```

Then inspect the ROOT trees. For example:

```bash
root -l output_tmsreco_file.root
```

Inside ROOT:

```cpp
.ls
Reco_Tree->Print()
Truth_Info->Print()
Truth_Spill->Print()
```

The main trees are:

| Tree | Purpose |
| --- | --- |
| `Reco_Tree` | reconstructed 3D TMS tracks |
| `Truth_Spill` | authoritative spill-level particle and vertex truth |
| `Truth_Info` | reco-to-truth matching summaries and slice-level truth information |
| `Line_Candidates` | lower-level Hough lines, clusters, and reco debugging information |
| `Metadata` | version and geometry provenance |

For details, see [Output File Contents](Output-File-Contents).

## Minimal sanity checks

A first successful run should usually have:

- a non-empty output ROOT file
- a `Metadata` tree
- entries in `Truth_Spill`
- entries in `Reco_Tree` / `Truth_Info` / `Line_Candidates`, depending on reconstruction and time slicing

Simple ROOT checks:

```cpp
Reco_Tree->GetEntries()
Truth_Info->GetEntries()
Truth_Spill->GetEntries()
Metadata->Scan()
```

If `Reco_Tree` has no entries, check whether the input file has TMS activity, whether the reconstruction thresholds are appropriate, and whether `MaximumNEvents` was set too low.

## Understanding the output

For reconstructed-track analysis, start with:

- [Reco_Tree](Reco_Tree)

For particle and vertex truth, use:

- [Truth_Spill](Truth_Spill)

For reco-to-truth matching, use:

- [Truth_Info](Truth_Info)

Important matching convention:

- `RecoTrackPrimaryParticle*` describes the true particle contributing the most visible energy to a reconstructed track
- `RecoTrackSecondaryParticle*` describes the true particle contributing the second-highest visible energy
- equivalent summaries are not saved for third-and-later truth contributors
- for the full particle record, use the particle index plus `Truth_Spill`

## Drawing event displays

Event-display scripts live under `scripts/`. The exact script names and options may change, so check the current script help before running:

```bash
python3 scripts/Reco/draw_spill_3D_projections.py --help
```

A typical pattern is:

```bash
python3 scripts/Reco/draw_spill_3D_projections.py \
  --input_filename output_tmsreco_file.root \
  --outdir event_display_output
```

See [Plotting events / event display](Plotting-events-‐--event-display) for more details.

## Common next steps

### I want to change detector simulation

Start with:

- [TMS Simulation](TMS-Simulation)
- [`src/TMS_Event.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.cpp)
- [`src/TMS_Readout_Manager.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Readout_Manager.cpp)
- `config/TMS_Readout_Default_Config.toml`

### I want to change reconstruction

Start with:

- [dune-tms Primer](dune-tms-Primer)
- [`src/TMS_Reco.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Reco.cpp)
- [`src/TMS_Track.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Track.cpp)

### I want to add output branches

Start with:

- [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp)
- [`src/TMS_TreeWriter.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.h)
- [Output File Contents](Output-File-Contents)

When adding branches, update the relevant wiki page:

- [Reco_Tree](Reco_Tree)
- [Truth_Info](Truth_Info)
- [Truth_Spill](Truth_Spill)
- [Line_Candidates](Line_Candidates)
- [Metadata](Metadata)

### I want to validate a change

Start with:

- [Validating Changes](Validating-Changes)
- [Reconstruction Validation](Reconstruction-Validation)
- [Validation Plots](Validation-Plots)
- [Getting the reco efficiency](Getting-the-reco-efficiency)

## Getting help

For questions, ask in the DUNE Slack channel:

```text
#nd_muon_spectrometer
```

When asking for help, include:

- which GPVM/container environment you used
- the branch or commit you built
- the input file path
- the command you ran
- the error message or unexpected output
- whether you changed any config values
