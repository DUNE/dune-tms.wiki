# **Running Validation Scripts**

The validation scripts were developed on the `kleykamp_validation` branch, and have been now merged into `main`. To use them:

0. Navigate to the `scripts/Validation` directory.
1. Run `setup.sh` to set up DUNE plotting utilities.
2. Execute `run_validation.sh` with the following arguments:
```bash
./run_validation.sh <input tmsreco.root file> <n events> <n event displays>
```

To read the `Cluster3D` trees, you must pass the flag `--cluster3d` to the validation script as `./run_validation.sh --cluster3d ...`.

Upon completion, the output will be stored in a directory structured like this:

```bash
/exp/dune/data/users/$USER/dune-tms/Validation/Tracking_Validation/<input filename>.root
<input filename>_images

# Inside the images directory
# special has a selection of important plots like reco eff, charge id
├── basic                # Plots of raw branches
├── charge_id            # Plots related to charge ID
├── energy_resolution    # Energy resolution plots
├── EventDisplays        # All event displays
├── event_rates          # Event rate counts for TMS events, lar events, rock muons (incomplete)
├── nd_physics_cut       # Plots related to the nd physics cut
├── reco_eff             # Reco eff vs enter KE and angle, multi-reco checks
├── reco_track           # track cleanliness/completeness, primary/secondary pdg, track start/endpoint resolution
├── resolution           # Plots related to individual hit resolution on tracks
├── special              # a selection of important plots like reco eff, and charge id
└── time_slicing         # Time slice cleanliness and completeness plots

# Inside EventDisplays
├── completeness_cleanliness   # Event displays with suspect slice completeness/cleanliness
├── energy_resolution          # Issues with event resolution
├── first_n_events             # Just the first 500 events
├── issues                     # Misc issues
├── reco_eff                   # Issues with reco efficiency like multi-reco
├── resolution                 # Issues with poor resolution, like poor y resolution
├── single_muon                # First 500 events with single true muons, either throughgoing (all) or tms-ending (tms_end)
└── track_multiplicity         # Event displays with multi-track events
```

You can find examples of these outputs in `/exp/dune/data/users/kleykamp/dune-tms/Validation/Tracking_Validation/`.

# Example Output from the Special Directory

---

## 🧩 Reconstruction Efficiency

<div align="center">
  <img src="https://github.com/user-attachments/assets/abf639ae-07f4-4d87-84c4-5e83cfd52a71" width="50%" style="margin: 10px;">
</div>

---

## ⚡ Charge ID

<div align="center">
  <img src="https://github.com/user-attachments/assets/c2109961-88d2-46e6-b9ad-df4cdd7f66b6" width="40%" style="margin: 10px;">
  <img src="https://github.com/user-attachments/assets/bb00defc-710b-4dbd-8a4c-3b33e5852487" width="40%" style="margin: 10px;">
</div>

---

## 📊 Reconstructed Variables

<div align="center">
  <img src="https://github.com/user-attachments/assets/dc05021b-e16a-4082-bad2-b4ed0561207f" width="40%" style="margin: 10px;">
  <img src="https://github.com/user-attachments/assets/4185ad3f-63cb-41fa-bd7f-e8a18aac8fca" width="40%" style="margin: 10px;">
</div>

---

## 🎯 Resolution Variables

### Energy Resolution

<div align="center">
  <img src="https://github.com/user-attachments/assets/6b5dc631-cc7d-4106-835c-64de7762ac59" width="50%" style="margin: 10px;">
</div>

### Hit Resolution

<div align="center">
  <img src="https://github.com/user-attachments/assets/f367382f-74f6-4e12-b987-157f3725d768" width="40%" style="margin: 10px;">
  <img src="https://github.com/user-attachments/assets/61b81bce-ce2a-4db9-a458-2123c93eeec0" width="40%" style="margin: 10px;">
</div>

### Track Resolution

<div align="center">
  <img src="https://github.com/user-attachments/assets/6adc9b2b-9315-4d49-a4ce-b762bc41c48c" width="30%" style="margin: 10px;">
  <img src="https://github.com/user-attachments/assets/2d6d98d6-f5c7-4fb8-8ebe-06633959159b" width="30%" style="margin: 10px;">
  <img src="https://github.com/user-attachments/assets/448e2dfc-fa1d-427c-a8c6-304a09541cd7" width="30%" style="margin: 10px;">
</div>

---

## 🖼️ Event Display Example

<div align="center">
  <img src="https://github.com/user-attachments/assets/19efb9c0-7d24-44b3-8286-dd09ec8e6d9a" width="50%" style="margin: 10px;">
</div>

