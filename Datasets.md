# DUNE TMS Dataset Guide

This page is a TMS-oriented guide to finding useful production files. For the authoritative list of DUNE ND production samples, use the official ND Production wiki:

- [ND Production Samples](https://github.com/DUNE/ND_Production/wiki/Production-Samples)

If you have questions about specific files, try to see if they're in MetaCat. For example, [this file](https://metacat.fnal.gov:9443/dune_meta_prod/app/gui/show_file?fid=AMm2cZBHT2Ws9Wce) is genie tune `AR23_20i_00_000` using geometry version `nd_hall_with_lar_tms_sand_drift1_v2026.03.06.gdml`.

The notes below are meant to answer the practical TMS question: "Which files are useful if I want to run or test `dune-tms` locally?"

## Official ND production area

Current MicroProd and MiniProd samples are stored under:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/
```

As of this writing, relevant productions include:

```text
MicroProdN1p1
MicroProdN1p2
MicroProdN3p1
MicroProdN3p2
MicroProdN3p4
MicroProdN4p1
MiniProdN5
```

See the [official production samples page](https://github.com/DUNE/ND_Production/wiki/Production-Samples) for what each production contains, which geometry/software versions were used, and which samples are considered current.

## Useful files for local TMS development

When changing `dune-tms`, the most useful inputs are usually **spill-like edep-sim files**. These are already grouped into spill-like units and can be passed through local `dune-tms` processing to test detector simulation, reconstruction, and output changes.

For example, in `MicroProdN4p1`:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1/run-spill-build/MicroProdN4p1_NDComplex_FHC.spill.full/
```

These files are useful when you want to process spills locally after making changes to `dune-tms`.

## Individual edep-sim event files

Individual edep-sim event files are also available. These are useful when you want lower-level inputs before spill building.

For `MicroProdN4p1`, fiducial ND-LAr events are located in subdirectories like:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1/run-edep-sim/MicroProdN4p1_NDComplex_FHC.edep.ndlarfid/
```

Anti-fiducial events, including interactions in the TMS and rock muons, are located in subdirectories like:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1/run-edep-sim/MicroProdN4p1_NDComplex_FHC.edep.rockantindlarfid/
```

Terminology:

- **fiducial**: events on ND-LAr argon
- **anti-fiducial**: events outside the ND-LAr fiducial argon region, including TMS interactions and rock muons

## TMS reconstruction output

Spill-specific TMS reconstruction output is located in `run-tms-reco` subdirectories. For example:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN4p1/run-tms-reco/MicroProdN4p1_NDComplex_FHC.tmsreco.full/TMSRECO/
```

These files are useful when you want existing TMS output rather than rerunning `dune-tms` yourself.

## Pattern to look for in a production

For a production such as `MicroProdN4p1`, the common directory pattern is:

```text
.../MicroProdN4p1/run-edep-sim/      # individual edep-sim event files
.../MicroProdN4p1/run-spill-build/   # spill-like edep-sim files
.../MicroProdN4p1/run-tms-reco/      # TMS reconstruction output
```

The exact subdirectory names encode the detector configuration, horn current, sample type, and stage. For example:

```text
MicroProdN4p1_NDComplex_FHC.spill.full
MicroProdN4p1_NDComplex_FHC.edep.ndlarfid
MicroProdN4p1_NDComplex_FHC.edep.rockantindlarfid
MicroProdN4p1_NDComplex_FHC.tmsreco.full
```

## Historical and special-purpose samples

The samples below are older, special-purpose, or user-produced datasets. They may still be useful for reproducing older studies, checking geometry changes, or comparing against historical plots, but they should not be treated as the default place to look for current production samples. Prefer the official ND production area above unless you specifically need one of these samples.

### Realistic B-field samples

Base directory:

```text
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/
```

Files:

- `2025-02-28_real_b_field_tms_fix.root`
  - LAr-only, RHC, GENIE `v3_04_00`, `AR2320i00000`
  - B-field applied only to TMS steel
  - 705 files with `1e16` POT each
- `2025-02-18_real_b_field_tms.root`
  - LAr-only, RHC, GENIE `v3_04_00`, `AR2320i00000`
  - B-field applied to the whole TMS
  - 895 files with `1e16` POT each

### New geometry and XBar detector-simulation fix

Stereo case:

```text
Edep-sim: /pnfs/dune/persistent/users/pnehm/Production/TMSstereo_1E18_FHC-stereo/
TMS reco: /pnfs/dune/scratch/users/pnehm/stereo/production_stereo/tmsreco/FHC/00m/
```

Hybrid case:

```text
Edep-sim: /pnfs/dune/persistent/users/pnehm/Production/TMShybrid_1E18_FHC-hybrid/
TMS reco: /pnfs/dune/scratch/users/pnehm/hybrid/production_hybrid/tmsreco/FHC/00m/
```

Hybrid sample with XBar fix:

```text
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-01-20_hybrid_with_xbar_fix.root
```

Notes:

- Reflects PR #193
- 19 input files were merged in the original note
- Reconstruction date: 2025-04-09
- Branch name was `adapt-to-...` in the original note

### Double scintillator layer in first layer

Samples with every 3rd, 5th, 7th, ..., 17th layer as a horizontal layer:

```text
Edep-sim: /pnfs/dune/persistent/users/pnehm/Production/TMS<xth>_1E18_FHC/
TMS reco: /pnfs/dune/scratch/users/pnehm/<xth>/production_<xth>/tmsreco/FHC/00m/
```

Replace `<xth>` with the specific layer configuration.

### Magnus's muon samples for module-orientation studies

```text
/exp/dune/data/users/mhandley/lar_starting_samples/muplus_gun_500_to_5000_MeV_flat_stereo.root
/exp/dune/data/users/mhandley/lar_starting_samples/muplus_gun_500_to_5000_MeV_flat_hybrid.root
/exp/dune/data/users/mhandley/energy_angle_variations
```

The `energy_angle_variations` sample includes orthogonal planes. Related geometries were noted in:

```text
/exp/dune/data/users/mhandley/full_hall_nosand_geometries
```

### Earlier MicroProd reprocessing notes

Older TMS-specific reprocessing notes:

```text
/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN3p1_2024-12-18_candidate
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN3p1_2024-12-18_candidate.tmsreco.root
```

```text
/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN1p2_2024-12-18_candidate
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN1p2_2024-12-18_candidate.tmsreco.root
```

Notes from the older page:

- `MicroProdN3p1`: FHC reprocessed using `2024-12-18_candidate` geometry
- `MicroProdN1p2`: RHC reprocessed using `2024-12-18_candidate` geometry

### Improved truth-info test samples

Base directory:

```text
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/
```

Files:

- `2024-04-18_add_truth_info_test.tmsreco.root`
  - FHC, `7.8e16` POT
- `2024-04-18_rhc_test_larger.tmsreco.root`
  - RHC, `4.2e17` POT
- `2024-04-18_rhc_test.tmsreco.root`
  - RHC, `1.9e16` POT

Production notes:

- `dune-tms` tag: `kleykamp_2024-04-18_add_truth_info_test`
- GENIE version: `v3_02_02_p01`
- edep-sim version: `v3_2_0`

### B-field variation samples

Base directory:

```text
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/
```

Files:

- `2024-04-19_bfield_0p0T.tmsreco.root` — 0.0 T, `1.21e18` POT
- `2024-04-19_bfield_0p5T.tmsreco.root` — 0.5 T, `7.6e17` POT
- `2024-04-19_bfield_0p5T_attempt2.tmsreco.root` — 0.5 T, `1.99e18` POT
- `2024-04-19_bfield_0p7T.tmsreco.root` — 0.7 T, `1.99e18` POT
- `2024-04-19_bfield_0p9T.tmsreco.root` — 0.9 T default, `1.24e18` POT
- `2024-04-19_bfield_1p0T.tmsreco.root` — 1.0 T, `1.28e18` POT
- `2024-04-19_bfield_1p1T.tmsreco.root` — 1.1 T, `1.27e18` POT
- `2024-04-19_bfield_1p3T.tmsreco.root` — 1.3 T, `1.97e18` POT
- `2024-04-19_bfield_1p5T.tmsreco.root` — 1.5 T, `1.97e18` POT
- `2024-04-19_bfield_2p0T.tmsreco.root` — 2.0 T, `1.31e18` POT

Production notes:

- `dune-tms` tag: `kleykamp_2024-04-18_add_truth_info_test`
- GENIE version: `v3_02_02_p01`
- edep-sim version: `v3_2_0`

Unmerged and edep files were noted under:

```text
/pnfs/dune/persistent/users/kleykamp/nd_production/2024-04-19_bfield_BBBT
```

Replace `BBB` with the desired B-field value, for example `_0p9T`.

Geometry files were noted under:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/special/TDR_Production_geometry_v_1.0.3/b_field_variations/
```

### Older RHC NERSC sample note

Older note from the previous page:

- Uses full spill building without rock muons, but no TMS-starting interactions
- TMS files do not overlay; they were reconstructed separately
- Truth info was missing because the time slicer was on
- Geometry v3

Locations:

```text
TMS files:
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN1p2/output/run-tms-reco/MicroProdN1p2_NDLAr_1E18_RHC.tmsreco.nu/TMSRECO/

Edep-sim spill files:
/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MicroProdN1p2/output/run-spill-build/MicroProdN1p2_NDLAr_1E18_RHC.spill.nu/EDEPSIM_SPILLS/
```

### Older geometry-version notes

Geometry files are generally under:

```text
/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/
```

Older notes:

- Geometry v3: previous page did not specify the difference relative to v2
- Geometry v2: fixed plane-overlap issue present in v1
- Geometry v1: had a serious plane-overlap issue and should probably not be used

### Various older TMS geometry samples

Older TMS geometry samples included:

- Different widths: `nd_hall_with_lar_tms_nosand_x6m.gdml`
- XY layer: `nd_hall_with_lar_tms_nosand_7m_XY1.gdml`
- Off-axis: `nd_hall_with_lar_tms_nosand_x6m+1m.gdml`

Locations from the older page:

```text
Edep-sim: /pnfs/dune/persistent/users/kyjung/edep/FHC
TMS reco: /pnfs/dune/persistent/users/kyjung/tmsreco/FHC
```

### Older edep-sim files

Older edep-sim files for `ConvertToTMSTree.exe` input, including GENIE files if needed, were noted under:

```text
/pnfs/dune/persistent/users/kleykamp/nd_production_output/
```

With base directories:

```text
2023-10-24_test_geom_v_1.0.3
2023-10-24_test_geom_v_1.0.2
2023-10-24_test_geom_v_1.0.1
```
