# dune-tms Primer

Last revised: 2026-06-15

This page is a code-level overview of `dune-tms`: where the major pieces live and how an edep-sim input becomes a `tmsreco.root` output.

For detector-simulation physics details, see [TMS Simulation](TMS-Simulation). For production input/output locations, see [Datasets](Datasets).

## Repository layout

Most of the code lives in [`src/`](https://github.com/DUNE/dune-tms/tree/main/src). The main executable is [`app/ConvertToTMSTree.cpp`](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp), which currently runs both detector simulation and reconstruction.

Important files:

| Area | Files | Purpose |
| --- | --- | --- |
| Main executable | [`app/ConvertToTMSTree.cpp`](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp) | Reads input, drives detector simulation, optional time slicing, reconstruction, and output writing |
| Detector simulation / event container | [`src/TMS_Event.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.cpp), [`src/TMS_Event.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.h) | Converts edep-sim deposits into reconstructed TMS hits and holds event-level information |
| Hits and true hits | [`src/TMS_Hit.*`](https://github.com/DUNE/dune-tms/tree/main/src), [`src/TMS_TrueHit.*`](https://github.com/DUNE/dune-tms/tree/main/src) | Represent reconstructed and truth-level hit information |
| Reconstruction | [`src/TMS_Reco.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Reco.cpp), [`src/TMS_Reco.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Reco.h), [`src/TMS_Track.*`](https://github.com/DUNE/dune-tms/tree/main/src) | Track finding, matching, clustering, and reconstructed-track objects |
| Time slicing | [`src/TMS_TimeSlicer.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TimeSlicer.cpp), [`src/TMS_TimeSlicer.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TimeSlicer.h) | Splits spill hits into time slices before reconstruction |
| Output writing | [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp), [`src/TMS_TreeWriter.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.h) | Writes `Reco_Tree`, `Truth_Info`, `Truth_Spill`, metadata, and other output trees |
| Geometry/constants | [`src/TMS_Geom.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Geom.h), [`src/TMS_Constants.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Constants.h) | Geometry access and detector constants |
| Configuration | [`config/TMS_Default_Config.toml`](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Default_Config.toml), [`config/TMS_Readout_Default_Config.toml`](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Readout_Default_Config.toml) | Reconstruction and detector-simulation/readout settings |
| Analysis/validation scripts | [`scripts/`](https://github.com/DUNE/dune-tms/tree/main/scripts) | Plotting, validation, event displays, and analysis helpers |

## High-level processing flow

A typical `dune-tms` run looks like this:

```text
edep-sim input file
  -> ConvertToTMSTree.exe
  -> TMS_Event construction
  -> detector-simulation/readout effects
  -> optional time slicing
  -> track reconstruction
  -> truth and reco output writing
  -> tmsreco.root
```

In more detail:

1. `ConvertToTMSTree.exe` opens the edep-sim input file.
2. `TMS_Event` reads edep-sim deposits and converts them into TMS hit objects.
3. Detector-simulation/readout effects are applied, including light yield, attenuation, timing, hit merging, and thresholds.
4. If enabled, the time slicer splits a spill into time slices.
5. Reconstruction runs on each event or time slice.
6. Truth information, reconstructed tracks, hit information, and metadata are written to ROOT TTrees.

## Detector simulation step

The detector simulation converts edep-sim energy deposits into reconstructed TMS hits. Conceptually, this is where true energy deposits become things that look more like readout-level detector hits.

Important effects include:

- scintillator light yield
- Birks suppression
- Poisson fluctuations
- WLS fiber attenuation and timing
- readout-window hit merging
- pedestal thresholding
- rough calibration back to reconstructed hit energy

Most users changing the detector simulation should start with:

- [`src/TMS_Event.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.cpp)
- [`src/TMS_Readout_Manager.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Readout_Manager.cpp)
- [`config/TMS_Readout_Default_Config.toml`](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Readout_Default_Config.toml)

For the detector-simulation model itself, see [TMS Simulation](TMS-Simulation).

## Time slicing

The time slicer groups hits into time slices before reconstruction. This is meant to reduce pileup by separating hits likely associated with different interactions in the same spill.

Important consequence: output trees such as `Reco_Tree` and `Truth_Info` can be effectively per time slice, while `Truth_Spill` is per spill. This matters when computing efficiencies or comparing truth and reconstruction.

See also:

- [Getting the reco efficiency](Getting-the-reco-efficiency)
- [Timing slicer slides](https://indico.fnal.gov/event/53965/contributions/258132/attachments/163184/215898/Kleykamp_2023-01-24_timing.pdf)

## Track reconstruction flow

The reconstruction is designed to find tracks in TMS scintillator hits and combine 2D view information into 3D tracks.

For visualizations of the reconstruction steps, see [Asa Nehm's TMS reconstruction slides](https://indico.fnal.gov/event/60082/contributions/291957/attachments/178121/242942/TMS_Nehm_002_CM.pdf), especially slide 30 and after.

A simplified flow is:

```text
input hits
  -> duplicate/quality checks
  -> split hits by detector view/orientation
  -> Hough line finding in each view
  -> A* path finding to fill gaps
  -> endpoint extrapolation
  -> match 2D tracks across views
  -> construct 3D TMS_Track objects
  -> cluster leftover hits
  -> write reconstructed output
```

### 1. Preselection and view splitting

Per event, the reconstruction first checks for duplicate hits and whether the event has enough energy to attempt reconstruction.

Hits are then separated by orientation/view. In the common stereo geometry, U and V layers are tilted by approximately -3 degrees and +3 degrees. Other views, such as X/Y planes, may also be present depending on the geometry.

### 2. Hough line finding

Track finding starts with a Hough transformation in each view. The Hough transform identifies likely straight-line track candidates.

This is a good first approximation, but real tracks can curve, especially in the magnetic field.

### 3. A* gap filling

After the Hough step, an A* path-finding algorithm runs over hits between the start and end of the Hough candidate. This can fill in gaps and recover track shapes that are not perfectly straight.

### 4. Endpoint extrapolation

Because the A* step is bounded by the first and last hits of the Hough line, the reconstruction then extrapolates at the start and end of the candidate to recover hits missed by the initial straight-line approximation.

### 5. Matching views into 3D tracks

The reconstruction repeats the Hough/A*/extrapolation process separately for each detector view. It then tries to match 2D tracks across views.

The matching compares start and end positions in:

- `z`, along the beam direction
- transverse coordinate / neighboring bars
- time

When tracks match, hits from the matched views are copied into a `TMS_Track`, and quantities such as start point, end point, track length, and track energy are calculated.

See also: [TrackMatching3D logic PDF](https://github.com/user-attachments/files/16234380/TrackMatching3D_logic.pdf)

### 6. Clustering leftover hits

After track reconstruction, hits not used in reconstructed tracks can be passed to a clustering step.

## Output writing

Output branches are written by:

- [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp)
- [`src/TMS_TreeWriter.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.h)

Important output reference pages:

- [Reco_Tree](Reco_Tree)
- [Truth_Info](Truth_Info)
- [Output File Contents](Output-File-Contents)

When adding output branches, try to keep backward compatibility where possible so existing analysis code does not break. If a branch changes meaning, document it clearly in the relevant output-reference page.

## Common modification tasks

### I want to add a branch to `tmsreco.root`

Start with:

- `src/TMS_TreeWriter.h`
- `src/TMS_TreeWriter.cpp`

Then update the relevant documentation:

- [Reco_Tree](Reco_Tree) for reconstruction branches
- [Truth_Info](Truth_Info) for reco/truth matching branches
- [Output File Contents](Output-File-Contents) for the high-level output map

### I want to change detector simulation

Start with:

- `src/TMS_Event.cpp`
- `src/TMS_Readout_Manager.cpp`
- `config/TMS_Readout_Default_Config.toml`

Then validate using spill-like edep-sim files from [Datasets](Datasets).

### I want to change reconstruction

Start with:

- `src/TMS_Reco.cpp`
- `src/TMS_Reco.h`
- `src/TMS_Track.cpp`
- `src/TMS_Track.h`

Then check reconstructed output in [Reco_Tree](Reco_Tree) and relevant validation plots.

### I want to validate a change

Start with:

- [Validating Changes](Validating-Changes)
- [Reconstruction Validation](Reconstruction-Validation)
- [Validation Plots](Validation-Plots)
- [Getting the reco efficiency](Getting-the-reco-efficiency)

For local tests, spill-like edep-sim files are usually the most useful input. See [Datasets](Datasets).

## Notes on old validation plots

Older versions of this page included a small set of start/end point resolution plots. Those are useful validation examples, but they belong better on [Reconstruction Validation](Reconstruction-Validation) or [Validation Plots](Validation-Plots) than in the code primer.
