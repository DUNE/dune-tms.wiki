# List of TMS datasets:

## Samples with a realistic B field

```bash
# Both files use the same B-field map:
/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/candidates/2024-02-14_b-field_map/B-field_mapv4.txt
# 2025-02-28 applies it only to the TMS steel, while 2025-02-18 applies it to the whole TMS.

# 705 files with 1e16 pot each. LAr-only, RHC, genie v3_04_00, AR2320i00000
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-02-28_real_b_field_tms_fix.root
# This one applies the field only to the steel. Since the scintillator component is ~1/70th the size, we can ignore it for now.
# Geometry:
/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/candidates/2025-02-28_b-field_ma[/nd_hall_with_lar_tms_sand.gdml 

# 895 files with 1e16 pot each. LAr-only, RHC, genie v3_04_00, AR2320i00000
# This one is incorrect because the B-field is applied to the whole TMS. That means the scintillator gets the same
# field as the steel. IRL, the scint gets about 1/70th the field. So this one has too big a field so the tracks curve too much.
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-02-18_real_b_field_tms.root 
# Geometry:
/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/candidates/2024-02-14_b-field_map/nd_hall_with_lar_tms_sand.gdml
```
This B-field map was v4 created by ANL. It's created on an older version of the geometry, so we're not 100% clear if the map will line up with the geometry correctly. Learn more about defining an arbitrary b-field map [here](https://github.com/ClarkMcGrew/edep-sim?tab=readme-ov-file#auxiliary-field-to-define-the-electric-and-magnetic-field).

## Files using the new geometry and XBar Det Sim Fix

Edep-Sim files for stereo case: `/pnfs/dune/persistent/users/pnehm/Production/TMSstereo_1E18_FHC-stereo/`...
Edep-Sim files for hybrid case (every 3rd layer horizontal starting with first one): `/pnfs/dune/persistent/users/pnehm/Production/TMShybrid_1E18_FHC-hybrid/`...

Reconstructed files for both (potential problems still in there, reconstruction date: 2025-04-09, branch 166-...) [without Kalman filter!!!] at `/pnfs/dune/scratch/users/pnehm/stereo/production_stereo/tmsreco/FHC/00m/`... and `/pnfs/dune/scratch/users/pnehm/hybrid/production_hybrid/tmsreco/FHC/00m/`...

## Files using the new geometry with double scintillator layer in first layer and XBar Det Sim Fix

Every 3rd, 5th, 7th, ..., 17th layer being a horizontal layer. First layer is V, then horizontal -> steel -> UVX...
Replace <xth> with number as given above.

Edep-Sim files at: `/pnfs/dune/persistent/users/pnehm/Production/TMS<xth>_1E18_FHC/`...

Reconstructed files (potential problems still in there, reconstruction date: 2025-04-09, branch adapt-to-...) [without Kalman filter!!!] at `/pnfs/dune/scratch/users/pnehm/<xth>/production_<xth>/tmsreco/FHC/00m/`...

## Hybrid Sample with XBar Det Sim Fix 

File reflecting [this PR](https://github.com/DUNE/dune-tms/pull/193):
```
# 19 input files are hadded
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2025-01-20_hybrid_with_xbar_fix.root
# Input files: runs 1-20 (excluding run 2), with kalman filter set to off in config
/pnfs/dune/persistent/users/mdolce/Production/TMSGeometryStudy-hybrid/output/run-spill-build/TMSGeometryStudy_1E18_FHC.spill.nu/
```

## Files using new geometry

Merged files using the new geometry, which has matches the newer engineering design with thin, thick, and double thick steel. Run on Asa's branch `166-...` which has some adjustments to correspond to the different geometry. Stereo is run with and without kalman, while hybrid is run without kalman only because kalman is not supported yet.
```
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/
  new_geom_hybrid_no_kalman_2025-01-08.tmsreco.root
  new_geom_stereo_no_kalman_2025-01-08.tmsreco.root
  new_geom_stereo_kalman_2025-01-08.tmsreco.root

N input files are 
hybrid 189
stereo_Kalman 249
stereo_noKalman 256
```
Currently the unmerged files are [in this slack message](https://dunescience.slack.com/archives/C0183BT3W1W/p1736356382085659) though they will be moved somewhere permanent. The input edep sim files are 

`/pnfs/dune/persistent/users/mdolce/Production/TMSGeometryStudy-hybrid/output/run-spill-build/TMSGeometryStudy_1E18_FHC.spill.nu/EDEPSIM_SPILLS/`

## MicroProdN3p1 (FHC) and MicroProdN1p2 (RHC) reprocessed using 2024-12-18_candidate

```
# Merged files with kalman filter
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN3p1_2024-12-18_candidate.tmsreco.root 
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN1p2_2024-12-18_candidate.tmsreco.root 

# Unmerged files with kalman filter
/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN3p1_2024-12-18_candidate
/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN1p2_2024-12-18_candidate

# Merged files without kalman filter
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN3p1_2024-12-18_candidate_without_kalman.tmsreco.root 
/pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/MicroProdN1p2_2024-12-18_candidate_without_kalman.tmsreco.root 

# Unmerged files without kalman filter
/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN3p1_2024-12-18_candidate_without_kalman
/pnfs/dune/persistent/users/kleykamp/nd_production/MicroProdN1p2_2024-12-18_candidate_without_kalman
```

## Magnus's Muon Samples for Module Orientation Studies

```
Edep sim files:
/exp/dune/data/users/mhandley/lar_starting_samples/muplus_gun_500_to_5000_MeV_flat_stereo.root
/exp/dune/data/users/mhandley/lar_starting_samples/muplus_gun_500_to_5000_MeV_flat_hybrid.root
```

## MicroProdN3p1 (FHC)
`/pnfs/dune/persistent/users/abooth/nd-production/MicroProdN3p1`
```
/pnfs/dune/persistent/users/kleykamp/dune-tms/MicroProdN3p1.tmsreco.root
root [2] Truth_Spill->GetEntries()
(long long) 33391
root [3] Truth_Info->GetEntries()
(long long) 449446
```

## MicroProdN1p2 (RHC)
`/pnfs/dune/persistent/users/abooth/nd-production/MicroProdN1p2`

## Magnus's muon samples
```
/exp/dune/data/users/mhandley/energy_angle_variations. 
Any of the ones with hybrid in the name include orthogonal planes. 
The geometries used to create them are in 
/exp/dune/data/users/mhandley/full_hall_nosand_geometries
```

## LAr-only RHC sample
This sample is RHC using geometry v3. It uses `volLArBath` so all events are generated exclusively on the LAr inside the LAr detector.
```
merged file: /pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/2024-05-13_lar_only_rhc.tmsreco.root - 9.78e18 PoT
unmerged and edep/genie files: /pnfs/dune/persistent/users/kleykamp/nd_production/2024-05-13_lar_only_rhc
```


## Samples with improved truth info:

Sample with more truth info, like [this pull request](https://github.com/DUNE/dune-tms/pull/86). Exact tag is [kleykamp_2024-04-18_add_truth_info_test](https://github.com/DUNE/dune-tms/tree/kleykamp_2024-04-18_add_truth_info_test). See [TMS_TreeWriter.cpp](https://github.com/DUNE/dune-tms/pull/86/files#diff-e08a1b0d412084023d7b6f21acc0fd1b471a7744e4da61bff6a2bbad2a6ab663R260) for list of new branches. Of interest to track matching studies are PositionLArEnd, MomentumLArEnd, PositionTMSStart, and MomentumTMSStart. For track reco, RecoTrackN, RecoTrackTrueVisibleEnergy, RecoTrackPrimaryParticleIndex, RecoTrackPrimaryParticleTrueVisibleEnergy, and RecoTrackSecondaryParticleTrueVisibleEnergy, as well as RecoTrackPrimaryParticleTruePositionTrackStart and RecoTrackPrimaryParticleTrueMomentumTrackStart. RecoTrackPrimaryParticleIndex is index that hold genie info including PDG, BirthMomentum, BirthPosition, DeathPosition, and TrueVisibleEnergy. See also the [talk about adding truth variables](https://indico.fnal.gov/event/64284/contributions/289036/attachments/176723/240279/Kleykamp_2024-04-12.pdf). 

```
Geometry v3 with more truth info.
base dir: /pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/
2024-04-18_add_truth_info_test.tmsreco.root - fhc, 7.8e16
2024-04-18_rhc_test_larger.tmsreco.root - rhc, 4.2e17
2024-04-18_rhc_test.tmsreco.root - rhc, 1.9e16
** pot counting approximate, some edep sim files are partial due to crashes. Fixed in future versions **

dune-tms tag: kleykamp_2024-04-18_add_truth_info_test
genie version:  v3_02_02_p01
edep sim version: v3_2_0

Location of unmerged and edep files (replace <name> with name above): 
/pnfs/dune/persistent/users/kleykamp/nd_production/<name>
```

## B-field variation samples:

```
FHC with geometry v3 with b-field modified to 0T, 0.9T, 1T (default), 1.1T, and 2T. 
base dir: /pnfs/dune/persistent/users/kleykamp/tmsreco_combined_files/
2024-04-19_bfield_0p0T.tmsreco.root - 1.21e18 PoT
2024-04-19_bfield_0p5T.tmsreco.root - 0.76e18 PoT
2024-04-19_bfield_0p5T_attempt2.tmsreco.root - 1.99e18 PoT
2024-04-19_bfield_0p7T.tmsreco.root - 1.99e18 PoT
2024-04-19_bfield_0p9T.tmsreco.root - 1.24e18 PoT
2024-04-19_bfield_1p0T.tmsreco.root - 1.28e18 PoT
2024-04-19_bfield_1p1T.tmsreco.root - 1.27e18 PoT
2024-04-19_bfield_1p3T.tmsreco.root - 1.97e18 PoT
2024-04-19_bfield_1p5T.tmsreco.root - 1.97e18 PoT
2024-04-19_bfield_2p0T.tmsreco.root - 1.31e18 PoT

dune-tms tag: kleykamp_2024-04-18_add_truth_info_test
genie version:  v3_02_02_p01
edep sim version: v3_2_0

Location of unmerged and edep files (replace BBB with b-field): 
/pnfs/dune/persistent/users/kleykamp/nd_production/2024-04-19_bfield_BBBT
Location of geometry files:
/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/special/TDR_Production_geometry_v_1.0.3/b_field_variations/
```

## RHC nersc samples:
Uses full spill building _without_ rock muons, but no TMS-starting interactions. TMS files don't actually overlay, so each interaction is reconstructed separately. But also the files are missing some truth info because the time slicer is on, and in this version the truth info isn't saved correctly with time slicer on. We will reprocess the edep sim files with improved truth info shortly. Geom v3.
TMS files:
* `/pnfs/dune/persistent/users/abooth/Production/MiniProdN1p2-v1r1/run-tms-reco/output/MiniProdN1p2_NDLAr_1E19_RHC.tmsreco/TMSRECO`

Edep sim files: 
* `/pnfs/dune/persistent/users/abooth/Production/MiniProdN1p2-v1r1/run-spill-build/output/MiniProdN1p2_NDLAr_1E19_RHC.spill/EDEPSIM_SPILLS`

## Geometry v3:

A sample made with geometry v3, using det sim. It uses a det sim and reco consistent with [this pull request](https://github.com/DUNE/dune-tms/pull/44). dune-tms code is tagged using `kleykamp_areal_density_fix_processing_2023-11-20`

`/pnfs/dune/persistent/users/kleykamp/copy_of_data/tms_testing_files/2023-11-22/2023-11-20_areal_density_fix_processing_geom_v_1.0.3.root`

Edep sim input files for this dataset are `/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.3`. The dune-tms tar file is `/pnfs/dune/persistent/users/kleykamp/dune-tms_tarfiles/2023-11-20_areal_density_fix_processing.tar.gz`. Unhadded TMSreco files are available here `/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-11-20_areal_density_fix_processing_geom_v_1.0.3`.

The geometry corresponding to this dataset is located here:
`/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/TDR_Production_geometry_v_1.0.3/nd_hall_with_lar_tms_sand_TDR_Production_geometry_v_1.0.3.gdml`
See also #nd_geometry on slack and https://dune.github.io/dunendggd/

## Geometry v2: 

Uses `nd_hall_with_lar_tms_sand_TDR_Production_geometry_v_1.0.2.gdml`

* `/pnfs/dune/persistent/users/kleykamp/copy_of_data/tms_testing_files/2023-10-26/geom_v_1.0.2_no_det_sim.root`

## Geometry v1:

Uses `nd_hall_with_lar_tms_sand_TDR_Production_geometry_v_1.0.1.gdml`

* `/pnfs/dune/persistent/users/kleykamp/copy_of_data/tms_testing_files/2023-10-26/geom_v_1.0.1_no_det_sim.root`
* `/pnfs/dune/persistent/users/kleykamp/copy_of_data/tms_testing_files/2023-10-26/geom_v_1.0.1_with_det_sim.root`

## No TMS plane rotation:

* `2023-10-16_fixing_reco_everything_off_fixed_time_slicer_off_all_events.tmsreco.root`

1000 events:

* `/pnfs/dune/persistent/users/kleykamp/copy_of_data/tms_testing_files/2023-10-16_fixing_reco_everything_off_fixed_time_slicer_off.tmsreco.root`

Uses this old file as input
`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2022-12-15_simple_spill/edep/FHC/00m/00/neutrino.0_1671124115.edep.root`

***

# Geometry versions:

Full differences between geometry versions in [changelog](https://github.com/DUNE/dunendggd/blob/master/CHANGELOG.md).

* Geometry v3 - Unsure the difference betwee v2 
* Geometry v2 - Fixes the plane overlap
* Geometry v1 - Has serious plane overlap. Probably shouldn't use.

Geometries located in `/pnfs/dune/persistent/physicsgroups/dunendsim/geometries/`.

***

# Various TMS geometry

Different width of TMS, off axis, XY layers in `/pnfs/dune/persistent/users/kyjung/Geometry`

* Different Widths: `nd_hall_with_lar_tms_nosand_x6m.gdml`
* XY layer: `nd_hall_with_lar_tms_nosand_7m_XY1.gdml`
* off axis: `nd_hall_with_lar_tms_nosand_x6m+1m.gdml`

Edep-sim files in `/pnfs/dune/persistent/users/kyjung/edep/FHC`, TMS_Reco in `/pnfs/dune/persistent/users/kyjung/tmsreco/FHC`
***
# Edep Sim and Other Files

These datasets are edep sim files that can be used as input for ConvertToTMSTree.exe. These are useful when you want to update the reconstruction or detector simulation. These files are *not* tmsreco files and so cannot be used in `dune-tms/scripts/Reco scripts`. They are all 100 files of 1e15 pot each.

`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.3/edep`
`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.2/edep`
`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.1/edep`

The base directories also have genie files if they're needed for a study.