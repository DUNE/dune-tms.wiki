Here's a revised and more concise version of the dataset guide, using markdown for better readability:

# DUNE TMS Dataset Guide

This guide categorizes datasets available for the TMS (Total Mass Sweep) detector at DUNE based on their key features.

## Table of Contents
1. [Realistic B Field](#realistic-b-field)
2. [New Geometry & XBar Det Sim Fix](#new-geometry-xbar)
3. [Hybrid Samples](#hybrid-samples)
4. [Double Scint Layer in First Layer](#double-scint-layer)
5. [Magnus's Muon Samples](#magnus-muons)
6. [MicroProdNxPy Samples](#microprod-nxp1-nxp2)
7. [Improved Truth Info Samples](#improved-truth-info)
8. [B Field Variation Samples](#b-field-variation)
9. [RHC NERSC Samples](#rhc-nersc-samples)
10. [Geometry Versions](#geometry-versions)
11. [Various TMS Geometry](#various-tms-geometry)
12. [Edep Sim & Other Files](#edep-sim-files)

## <a name="realistic-b-field"></a>Samples with Realistic B Field

| Dataset | Description | Location |
| --- | --- | --- |
| `2025-02-28_real_b_field_tms_fix` | LAr-only, RHC, genie v3_04_00, AR2320i00000. B-field applied only to TMS steel.<br>705 files with 1e16 pot each. | `/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-02-28_real_b_field_tms_fix.root` |
| `2025-02-18_real_b_field_tms` | LAr-only, RHC, genie v3_04_00, AR2320i00000. B-field applied to whole TMS.<br>895 files with 1e16 pot each. | `/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-02-18_real_b_field_tms.root` |

## <a name="new-geometry-xbar"></a>Files using new geometry and XBar Det Sim Fix

| Dataset | Description | Location |
| --- | --- | --- |
| Stereo Case |  | Edep-Sim files: `/pnfs/dune/persistent/users/pnehm/Production/TMSstereo_1E18_FHC-stereo/`<br>Reconstructed files: `/pnfs/dune/scratch/users/pnehm/stereo/production_stereo/tmsreco/FHC/00m/` |
| Hybrid Case |  | Edep-Sim files: `/pnfs/dune/persistent/users/pnehm/Production/TMShybrid_1E18_FHC-hybrid/`<br>Reconstructed files: `/pnfs/dune/scratch/users/pnehm/hybrid/production_hybrid/tmsreco/FHC/00m/` |

## <a name="hybrid-samples"></a>Hybrid Samples with XBar Det Sim Fix

| Dataset | Description | Location |
| --- | --- | --- |
| `2025-01-20_hybrid_with_xbar_fix` | Reflects PR #193. 19 input files hadded.<br>Reconstruction date: 2025-04-09, branch adapt-to-... | `/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-01-20_hybrid_with_xbar_fix.root` |

## <a name="double-scint-layer"></a>Files using new geometry with double scintillator layer in first layer and XBar Det Sim Fix

| Dataset | Description | Location |
| --- | --- | --- |
| `<xth>` Layer Samples | Every 3rd, 5th, 7th,..., 17th layer being a horizontal layer.<br>Edep-Sim files at: `/pnfs/dune/persistent/users/pnehm/Production/TMS<xth>_1E18_FHC/`<br>Reconstructed files at: `/pnfs/dune/scratch/users/pnehm/<xth>/production_<xth>/tmsreco/FHC/00m/` |  |

## <a name="magnus-muons"></a>Magnus's Muon Samples for Module Orientation Studies

| Dataset | Description | Location |
| --- | --- | --- |
| `muplus_gun_500_to_5000_MeV_flat_stereo` | Edep sim files for stereo case. | `/exp/dune/data/users/mhandley/lar_starting_samples/muplus_gun_500_to_5000_MeV_flat_stereo.root` |
| `muplus_gun_500_to_5000_MeV_flat_hybrid` | Edep sim files for hybrid case. | `/exp/dune/data/users/mhandley/lar_starting_samples/muplus_gun_500_to_5000_MeV_flat_hybrid.root` |
| `energy_angle_variations` | Includes orthogonal planes; geometries in `/exp/dune/data/users/mhandley/full_hall_nosand_geometries`. | `/exp/dune/data/users/mhandley/energy_angle_variations` |

## <a name="microprod-nxp1-nxp2"></a>MicroProdN3p1 (FHC) and MicroProdN1p2 (RHC)

| Dataset | Description | Location |
| --- | --- | --- |
| `MicroProdN3p1` | FHC reprocessed using 2024-12-18_candidate geometry. | `/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN3p1_2024-12-18_candidate`<br>`/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN3p1_2024-12-18_candidate.tmsreco.root` |
| `MicroProdN1p2` | RHC reprocessed using 2024-12-18_candidate geometry. | `/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN1p2_2024-12-18_candidate`<br>`/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN1p2_2024-12-18_candidate.tmsreco.root` |

## <a name="improved-truth-info"></a>Samples with Improved Truth Info

| Filename | Flux | POT |
| --- | --- | --- |
| 2024-04-18_add_truth_info_test.tmsreco.root | FHC | 7.8e16 |
| 2024-04-18_rhc_test_larger.tmsreco.root | RHC | 4.2e17 |
| 2024-04-18_rhc_test.tmsreco.root | RHC | 1.9e16 |

**Location:** `/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/`
**dune-tms tag:** `kleykamp_2024-04-18_add_truth_info_test`
**Genie version:** `v3_02_02_p01`
**Edep sim version:** `v3_2_0`


## <a name="b-field-variation"></a>B Field Variation Samples

| Filename | B-field (T) | Pot (PoT) |
| --- | --- | --- |
| 2024-04-19_bfield_0p0T.tmsreco.root | 0.0 | 1.21e18 |
| 2024-04-19_bfield_0p5T.tmsreco.root | 0.5 | 7.6e17 |
| 2024-04-19_bfield_0p5T_attempt2.tmsreco.root | 0.5 | 1.99e18 |
| 2024-04-19_bfield_0p7T.tmsreco.root | 0.7 | 1.99e18 |
| 2024-04-19_bfield_0p9T.tmsreco.root | 0.9 (default) | 1.24e18 |
| 2024-04-19_bfield_1p0T.tmsreco.root | 1.0 | 1.28e18 |
| 2024-04-19_bfield_1p1T.tmsreco.root | 1.1 | 1.27e18 |
| 2024-04-19_bfield_1p3T.tmsreco.root | 1.3 | 1.97e18 |
| 2024-04-19_bfield_1p5T.tmsreco.root | 1.5 | 1.97e18 |
| 2024-04-19_bfield_2p0T.tmsreco.root | 2.0 | 1.31e18 |

**Dataset Information**

- Base directory: `/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/`
- dune-tms tag: `kleykamp_2024-04-18_add_truth_info_test`
- genie version: `v3_02_02_p01`
- edep sim version: `v3_2_0`

**File Locations**

- Unmerged and edep files:
  ```
  /pnfs/dune/persistent/users/kleykamp/nd_production/2024-04-19_bfield_BBBT
  ```
  Replace `BBB` with the desired B-field value (e.g., `_0p9T`).

- Geometry files:
  ```
  /pnfs/dune/persistent/physicsgroups/dunendsim/geometries/special/TDR_Production_geometry_v_1.0.3/b_field_variations/
  ```

## <a name="rhc-nersc-samples"></a>RHC NERSC Samples

| Dataset | Description | Location |
| --- | --- | --- |
| Uses full spill building without rock muons, but no TMS-starting interactions.<br>TMS files don't overlay, reconstructed separately.<br>Truth info missing due to time slicer on. Geom v3. | TMS files: `/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MiniProdN1p2-v1r1/output/run-tms-reco/output/MiniProdN1p2_NDLAr_1E19_RHC.tmsreco/TMSRECO`<br>Edep sim files: `/pnfs/dune/persistent/physicsgroups/dunendsim/abooth/nd-production/MiniProdN1p2-v1r1/output/run-spill-build/output/MiniProdN1p2_NDLAr_1E19_RHC.spill/EDEPSIM_SPILLS` |  |

## <a name="geometry-versions"></a>Geometry Versions

| Version | Description |
| --- | --- |
| Geometry v3 | Unsure the difference between v2. |
| Geometry v2 | Fixes plane overlap issue present in v1. |
| Geometry v1 | Has serious plane overlap issue. Probably shouldn't use. |

**Location:** `/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/`

## <a name="various-tms-geometry"></a>Various TMS Geometry

| Dataset | Description |
| --- | --- |
| Different Widths: `nd_hall_with_lar_tms_nosand_x6m.gdml` | Different widths of TMS |
| XY layer: `nd_hall_with_lar_tms_nosand_7m_XY1.gdml` | XY layers in TMS |
| Off axis: `nd_hall_with_lar_tms_nosand_x6m+1m.gdml` | Off-axis geometry |

**Location:**
- Edep-sim files: `/pnfs/dune/persistent/users/kyjung/edep/FHC`
- TMS_Reco: `/pnfs/dune/persistent/users/kyjung/tmsreco/FHC`

## <a name="edep-sim-files"></a>Edep Sim and Other Files

**Location:** `/pnfs/dune/persistent/users/kleykamp/nd_production_output/` with base directories:
- `2023-10-24_test_geom_v_1.0.3`
- `2023-10-24_test_geom_v_1.0.2`
- `2023-10-24_test_geom_v_1.0.1`

These datasets are edep sim files for `ConvertToTMSTree.exe` input and include genie files if needed.