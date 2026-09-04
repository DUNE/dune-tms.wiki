# ND Acceptance Plot

Measures how much of the far-detector cross section falls into phase-space
regions that the near detector can only measure with poor efficiency, as a
function of neutrino energy, for several TMS widths.

The final plot answers: *if the ND accepts a (q3, q0) bin with efficiency below
β, what fraction of the FD event rate sits in those bins?*

---

## Overview

Four scripts run in order. Steps 0 and 1 are independent (FD side and ND side);
step 3 combines them.

```
  FD CAF ────► [0] fd_acc.py ────────────────► fd_acc.root
                                                    │
  edep-sim ──► [1] hadronaccep_double.py ──► width*.root
                                                    │
                    [2] MakeNDhist_gst_FV.py ──► nd_acc{7,6,5}.root
                                                    │
                    [3] FDvsND_..._recent.py ◄──────┘
                                   │
                                   ▼
                        Frac_Enu_<beta>_*.pdf
```

Steps 0 and 1 are expensive and are usually run once. Day-to-day work is
re-running steps 2 and 3.

---

## Setup

Everything runs on a `dunegpvm` inside the SL7 container.

```bash
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell \
  --shell=/bin/bash \
  -B /cvmfs,/exp,/nashome,/pnfs/dune,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf \
  --ipc --pid \
  /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```

```bash
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup dune_plot_style
setup root v6_22_08d -q e20:p392:prof
```

`dune_plot_style` is only needed by step 3.

### Paths

All four scripts read their paths from environment variables, so nothing in the
code needs editing — point them wherever suits you.

```bash
export ACCEP_BASE=/pnfs/dune/persistent/users/kyjung/Accep_plotting  # scripts, shared inputs
export ACCEP_OUT=/exp/dune/data/users/$USER/Accep_run                # outputs go here

mkdir -p $ACCEP_OUT && cd $ACCEP_OUT
cp $ACCEP_BASE/*.py .
```

---

## Scripts

### Step 0 (One time only). `fd_acc.py` — far detector

**What it does.** Loops over the FD CAF file and, for each neutrino-energy
slice, histograms the true (q3, q0) distribution of CC-νμ events in the FD
fiducial volume. This is the FD weighting used in step 3.

**Input**

| | |
|---|---|
| FD CAF (`cafTree`) | `/pnfs/dune/persistent/users/LBL_TDR/CAFs/v4/FD_FHC_nonswap.root` |

Override with `ACCEP_FD_CAF`.

**Output** — `$ACCEP_OUT/finalhistograms/fd_acc.root`

| histogram | contents |
|---|---|
| `all_<lo>_<hi>` | TH2D of (q3, q0), true CC νμ in the FD FV — **the one step 3 uses** |
| `acc_<lo>_<hi>` | same, but also passing the CVN νμ selection |
| `eff_<lo>_<hi>` | `acc / all` |

Also writes `plot_recent/NuE.pdf` (selected-event energy spectrum).

**Run**

```bash
python fd_acc.py
```

---

### Step 1. `hadronaccep_double.py` — near detector, event by event

**What it does.** Reads a deep-sim (edep-sim) file plus its matching GENIE
`gst` file and flattens them into one ntuple. Per CC-νμ event with a vertex in
the LAr fiducial volume it records the primary muon kinematics, where the muon
stopped, whether that point is inside the TMS or the LAr, whether the hadronic
system is contained (collar energy below threshold), and the GENIE truth
quantities (Eν, q0, q3, Q², W, interaction mode).

**Input**

| | |
|---|---|
| edep-sim | `<topdir>/neutrino.<run>.edep.root` |
| GENIE | `<topgeniedir>/neutrino.<run>.gst.root` |

The two files must have the same number of entries — they are read in lockstep,
and the script stops if they do not match.

**Output** — one flat ROOT tree, e.g. `width3_2b.root`, with branches including
`muonEndPt`, `islar`, `ishad`, `istms`, `nuE`, `Q0`, `Q3`, `Q2`, `W`,
`p_muonP`, `p_muontheta`.

**Run**

```bash
python hadronaccep_double.py --width 7 \
  --topdir <edep dir> --topgeniedir <genie dir> \
  --first_run 0 --last_run 999 --outfile width3_2b.root
```

`width3_2b.root` is just the ntuple that happens to exist right now
(`/pnfs/dune/persistent/users/kyjung/edep/python/width3_2b.root`). For a new
production, point `--topdir` / `--topgeniedir` at the new edep-sim and GENIE
files and name the output whatever you like.

> **Note.** Step 2 recomputes TMS containment offline from `muonEndPt`, so
> `--width` does **not** need to be scanned here. Run this once with the widest
> geometry. The `islar_2m…6m` / `ishad_2m…6m` branches are likewise not read by
> anything downstream.

**Many input files.** The script already chains everything between `--first_run`
and `--last_run`, but for a large production it is faster to run several jobs
over sub-ranges and merge the outputs afterwards — the output is a plain flat
tree, so `hadd` is safe:

```bash
hadd width_all.root width_run0-99.root width_run100-199.root ...
```

---

### Step 2. `MakeNDhist_gst_FV.py` — near detector acceptance maps

**What it does.** Turns the flat tree into 2D acceptance maps. For each energy
slice and each TMS width it fills three histograms and divides them to get
efficiencies. An event counts as accepted if the muon stopped in the LAr **or**
inside the TMS volume for that width.

**Check the fiducial volume definitions before running.** `TMS_FV` is a plain
dict of (x, y, z) boxes in cm, one per width, and it is what actually decides
whether a muon is contained. You can compare as many widths as you like: add an
entry to `TMS_FV` with a new tag, list that tag in `DETECTOR_SIZES`, then add the
same tag to `DETECTOR_SIZES` and `LABELS` in step 3.

```python
TMS_FV = {
    "7": {'x': (-350., 350.),   'y': (-290.023, 19.577), 'z': (1109., 1863.)},
    "6": {'x': (-280.6, 280.6), 'y': (-282.723, 12.277), 'z': (1109., 1829.2)},
    "5": {'x': (-242.6, 242.6), 'y': (-282.723, 12.277), 'z': (1109., 1842.)},
    "4": {'x': (-192.6, 192.6), 'y': (-282.723, 12.277), 'z': (1109., 1842.)},  # new
}
DETECTOR_SIZES = ["7", "6", "5", "4"]
```

The LAr side is not scanned here — containment in LAr comes from the `islar`
branch written by step 1.

**Input**

| | |
|---|---|
| step-1 ntuple | `$ACCEP_INPUT` — whatever step 1 produced |

**Output** — `$ACCEP_OUT/finalhistograms/nd_acc{7,6,5}_3_2bstacking_FV.root`

| histogram | contents |
|---|---|
| `all_<lo>_<hi>,<width>` | denominator: all CC νμ in the LAr FV |
| `acc_<lo>_<hi>,<width>` | muon contained in LAr or TMS |
| `had_<lo>_<hi>,<width>` | the above **and** hadrons contained |
| `eff_…` / `had_effi_…` | `acc / all` and `had / all` — **used by step 3** |

Equivalent sets are written in (p_μ, θ_μ), plus W and Q² projections.

**Run**

```bash
export ACCEP_INPUT=/pnfs/dune/persistent/users/kyjung/edep/python/width3_2b.root
python MakeNDhist_gst_FV.py
```

The input is read once per width (3×), so copying it to local disk first is
noticeably faster than three passes over `/pnfs`:

```bash
ifdh cp $ACCEP_INPUT $ACCEP_OUT/width3_2b.root
export ACCEP_INPUT=$ACCEP_OUT/width3_2b.root
```

**Settings** — `DETECTOR_SIZES` (which widths), `TMS_FV` (the TMS volumes),
`BIN_EDGES` (energy slices), `N_BINS` (2D binning).

---

### Step 3. `FDvsND_newgeo_FV_width_recent.py` — the plot

**What it does.** For every (q3, q0) bin where the ND efficiency is below β, it
adds up the FD event rate in that same bin. Dividing by the FD total per energy
slice gives the fraction plotted on the y axis. The FD statistical uncertainty
is overlaid for scale.

**Input**

| | |
|---|---|
| FD maps | `$ACCEP_FD` → `fd_acc.root` (step 0) |
| ND maps | `$ACCEP_OUT/finalhistograms/nd_acc*.root` (step 2) |
| FD stat unc. | `$ACCEP_STATUNC` → `statunc.root`, histogram `statuncP1_300MeV` |

**Output** — `$ACCEP_OUT/plot_recent/Frac_Enu_<beta>_newgeo_FV_width.pdf`,
plus the per-bin numbers printed to the terminal.

**Run**

```bash
export ACCEP_FD=$ACCEP_OUT/finalhistograms/fd_acc.root
export ACCEP_STATUNC=$ACCEP_BASE/statunc.root
python FDvsND_newgeo_FV_width_recent.py
```

**Settings** — `ACCEPTANCE` (β, default 0.05), `DETECTOR_SIZES`, `LABELS`.

---

## Quick start

Steps 0 and 1 already have products on `/pnfs`, so a normal cycle is just:

```bash
# container + setup as above
export ACCEP_BASE=/pnfs/dune/persistent/users/kyjung/Accep_plotting
export ACCEP_OUT=/exp/dune/data/users/$USER/Accep_run
export ACCEP_INPUT=/pnfs/dune/persistent/users/kyjung/edep/python/width3_2b.root
export ACCEP_FD=$ACCEP_BASE/fd_acc.root
export ACCEP_STATUNC=$ACCEP_BASE/statunc.root

mkdir -p $ACCEP_OUT && cd $ACCEP_OUT
cp $ACCEP_BASE/*.py .

python MakeNDhist_gst_FV.py
python FDvsND_newgeo_FV_width_recent.py
```

Check the plot landed in `$ACCEP_OUT/plot_recent/`, the histograms in
`$ACCEP_OUT/finalhistograms/`.
[Frac_Enu_0.05_newgeo_FV_width.pdf](https://github.com/user-attachments/files/31850431/Frac_Enu_0.05_newgeo_FV_width.pdf)
![alt](url)

---

## Things to watch

* **Binning must match across steps.** `EV_BINS` / `TWOD_BIN` in step 0 and
  `BIN_E
DGES` / `N_BINS` in step 2 are used to look up histograms by name and to
  index the ND maps with FD bin numbers. Step 3 stops with an explicit error if
  they disagree. Change them together and re-run steps 0 and 2.
* **With `dune_plot_style` loaded, TH1 draw options need `"HIST"`.** A bare
  `"L"` draws markers instead of a line.
* **The `TMS_FV` numbers may need re-checking.** They were carried over verbatim
  from earlier versions of the script and are not fully consistent between
  widths. Kept as-is so older results reproduce — worth confirming against the
  current geometry.
