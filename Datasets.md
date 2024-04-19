# List of TMS datasets:

## RHC nersc samples:
Uses full spill building with rock muons, but no TMS-starting interactions. TMS files don't actually overlay, so each interaction is reconstructed separately. But also the files are missing some truth info because the time slicer is on, and in this version the truth info isn't saved correctly with time slicer on. We will reprocess the edep sim files with improved truth info shortly. Geom v3.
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

# Edep Sim and Other Files

These datasets are edep sim files that can be used as input for ConvertToTMSTree.exe. These are useful when you want to update the reconstruction or detector simulation. These files are *not* tmsreco files and so cannot be used in `dune-tms/scripts/Reco scripts`. They are all 100 files of 1e15 pot each.

`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.3/edep`
`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.2/edep`
`/pnfs/dune/persistent/users/kleykamp/nd_production_output/2023-10-24_test_geom_v_1.0.1/edep`

The base directories also have genie files if they're needed for a study.