# `Line_Candidates` TTree

Last revised: 2026-06-15

`Line_Candidates` stores lower-level reconstruction information from Hough-line finding, per-view candidates, clusters, and reconstructed hits. It is useful for debugging reconstruction internals, but most physics analyses should start from [`Reco_Tree`](Reco_Tree).

Branch names below were checked against [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp), where this tree is called `Branch_Lines` in the writer code.

## Entry alignment

`Line_Candidates` is filled with `Reco_Tree` and `Truth_Info` for reconstructed events/time slices.

## Event metadata

| Branch | Meaning |
| --- | --- |
| `EventNo` | Event number |
| `SliceNo` | Time-slice number |
| `SpillNo` | Spill number |
| `RunNo` | Normalized run number |

## Hough line counts

| Branch | Meaning |
| --- | --- |
| `nLinesU`, `nLinesV`, `nLinesX`, `nLinesY` | Number of 2D line candidates in each view/orientation |
| `nLines3D` | Number of matched 3D line candidates |

## 2D Hough-line parameters

For each view/orientation, the tree stores slopes, intercepts, upstream/downstream fits, direction components, endpoint positions/times/planes, occupancies, lengths, energies, stopping flags, and per-hit arrays.

Examples:

- `SlopeU`, `InterceptU`
- `Slope_DownstreamU`, `Intercept_DownstreamU`
- `Slope_UpstreamU`, `Intercept_UpstreamU`
- analogous `V`, `X`, and `Y` branches
- `DirectionZU`, `DirectionXU`, etc.
- `FirstHoughHitU`, `LastHoughHitU`
- `FirstHoughHitTimeU`, `LastHoughHitTimeU`
- `HoughEarliestHitTimeU`, `HoughLatestHitTimeU`
- `FirstHoughPlaneU`, `LastHoughPlaneU`
- `OccupancyU`
- `TrackLengthU`
- `TotalTrackEnergyU`
- `TrackStoppingU`

## 3D Hough/track-candidate branches

3D matched candidates include:

- `FirstHoughHit3D`, `LastHoughHit3D`
- `FirstHoughHitTime3D`, `LastHoughHitTime3D`
- `HoughEarliestHitTime3D`, `HoughLatestHitTime3D`
- `FirstHoughPlane3D`, `LastHoughPlane3D`
- `Occupancy3D`
- `TrackLength3D`
- `TotalTrackEnergy3D`
- `TrackStopping3D`
- `nHitsInTrack3D`
- `TrackHitEnergy3D`
- `TrackHitPos3D`
- `TrackHitTime3D`

## Per-view track-hit branches

For individual views/orientations:

- `nHitsInTrackU`, `nHitsInTrackV`, `nHitsInTrackX`, `nHitsInTrackY`
- `TrackHitEnergyU`, `TrackHitEnergyV`, `TrackHitEnergyX`, `TrackHitEnergyY`
- `TrackHitPosU`, `TrackHitPosV`, `TrackHitPosX`, `TrackHitPosY`
- `TrackHitTimeU`, `TrackHitTimeV`, `TrackHitTimeX`, `TrackHitTimeY`

## Cluster branches

Clusters are stored separately by view/orientation.

Counts and summary quantities:

- `nClustersU`, `nClustersV`, `nClusterX`, `nClusterY`
- `ClusterEnergyU`, `ClusterEnergyV`, `ClusterEnergyX`, `ClusterEnergyY`
- `ClusterTimeU`, `ClusterTimeV`, `ClusterTimeX`, `ClusterTimeY`
- `ClusterPosMeanU`, `ClusterPosMeanV`, `ClusterPosMeanX`, `ClusterPosMeanY`
- `ClusterPosStdDevU`, `ClusterPosStdDevV`, `ClusterPosStdDevX`, `ClusterPosStdDevY`

Per-cluster hit information:

- `nHitsInClusterU`, `nHitsInClusterV`, `nHitsInClusterX`, `nHitsInClusterY`
- `ClusterHitPosU`, `ClusterHitPosV`, `ClusterHitPosX`, `ClusterHitPosY`
- `ClusterHitEnergyU`, `ClusterHitEnergyV`, `ClusterHitEnergyX`, `ClusterHitEnergyY`
- `ClusterHitTimeU`, `ClusterHitTimeV`, `ClusterHitTimeX`, `ClusterHitTimeY`
- `ClusterHitSliceU`, `ClusterHitSliceV`, `ClusterHitSliceX`, `ClusterHitSliceY`

## Reconstructed hit branches

`Line_Candidates` also stores event/slice-level reconstructed-hit arrays:

- `nHits`
- `RecoHitPos`
- `RecoHitEnergy`
- `RecoHitPE`
- `RecoHitBar`
- `RecoHitBarType`
- `RecoHitPlane`
- `RecoHitSlice`

## Notes

- This tree is mainly for reconstruction debugging and algorithm development.
- For final reconstructed tracks, use [`Reco_Tree`](Reco_Tree).
- For truth matching, use [`Truth_Info`](Truth_Info) and [`Truth_Spill`](Truth_Spill).
