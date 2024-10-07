# Introduction

The TMS simulation uses as input the edep sim files used in ND-LAr, and 2x2. A similar simulation is also used in the FD simulation. More technical details are provided in the `Genie and Edep Sim (Geant4) Stages` section below.

# Dune-tms Det Sim

# Genie and Edep Sim (Geant4) Stages

There currently are two ways in which we can produce samples. The official "microprod" samples run on nersc, and the "old" technique that runs on the fermigrid. 

The microprod sample runs simulates events on the ND-LAr bath using genie. Then it uses the rockbox technique to generate rock muons. This technique removes rock muon interactions whose muons do not have enough energy to hit the near detector. This saves a lot of time on the edep sim step. The two streams are then sent through edep sim and then combined in a [spill building step](https://github.com/DUNE/2x2_sim/blob/main/run-spill-build/overlaySinglesIntoSpillsSorted.C) to simulate pileup

The current up-to-date geometry is geometry v1.0.3 `nd_hall_with_lar_tms_sand_TDR_Production_geometry_v_1.0.3.gdml`. See the [ND geometry here](https://github.com/DUNE/dunendggd). We are working on a finalized geometry with the most up-to-date engineering specifications

The "old" production script is similar except we're not using it to make rock muons. Plus it simulates pileup using edep sim directly, rather than using the overlay script. This version of pileup does not match the spill structure perfectly, but is pretty close.

## Technical details about new microprod/nersc production scripts version
Genie 3.04 `AR23_20i_00_000` tune with edep sim

[Specifically](https://github.com/DUNE/2x2_sim/blob/44526cf240654e5f14d6b411b7dc87a98adf704d/run-genie/maxpath/genmaxpath.MiniProdN1p1_NDLAr.sh), 
```
export ARCUBE_CONTAINER='mjkramer/sim2x2:genie_edep.3_04_00.20230620'
tune=AR23_20i_00_000
```

## Technical details about "old" production scripts version
Genie v3.02 `G1810a0211a` tune with edep sim v3.2. By default, it uses the `Flux/g4lbne/v3r5p4/QGSP_BERT/OptimizedEngineeredNov2017` flux



