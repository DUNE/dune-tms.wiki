# `Reco_Tree` TTree

Last revised: 2026-06-16

`Reco_Tree` is the main reconstructed-track output tree. It stores reconstructed TMS tracks, reconstructed track-hit information, range/momentum/charge estimates, Kalman information, and time-slice boundaries.

Branch names and shapes below were checked against [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp).

For truth matching, use [`Truth_Info`](Truth_Info) as the bridge to authoritative particle/vertex truth in [`Truth_Spill`](Truth_Spill).

## Entry alignment

`Reco_Tree` is filled with `Truth_Info` and `Line_Candidates` for reconstructed events/time slices.

One entry may contain multiple reconstructed tracks:

```text
nTracks = number of reconstructed tracks in this entry/slice
```

## Event and slice metadata

| Branch | Meaning |
| --- | --- |
| `EventNo` | Event number |
| `SliceNo` | Time-slice number within the spill/event |
| `SpillNo` | Spill number |
| `RunNo` | Normalized run number |
| `TimeSliceStartTime` | Start time of the reconstructed time slice |
| `TimeSliceEndTime` | End time of the reconstructed time slice |

These two branches are the explicit slice-level timing fields in `Reco_Tree`.

## Reconstructed-track counts

| Branch | Meaning |
| --- | --- |
| `nTracks` | Number of reconstructed tracks in this entry |
| `nHits[nTracks]` | Number of hits assigned to each reconstructed track |

## Track positions and directions

| Branch | Shape | Meaning |
| --- | --- | --- |
| `StartPos` | `[nTracks][4]` | Reconstructed track start four-position array `[x, y, z, t]` |
| `EndPos` | `[nTracks][4]` | Reconstructed track end four-position array `[x, y, z, t]` |
| `StartDirection` | `[nTracks][3]` | Reconstructed start direction |
| `EndDirection` | `[nTracks][3]` | Reconstructed end direction |

For `StartPos` and `EndPos`, the time coordinate is the 4th component: `[...,3] = t`.

Note: older docs sometimes described `StartPos` and `EndPos` as `[3]`; the current writer uses `[4]`.

## Track energy, momentum, length, and charge

| Branch | Shape | Meaning |
| --- | --- | --- |
| `EnergyRange` | `[nTracks]` | Energy estimate from range |
| `EnergyDeposit` | `[nTracks]` | Energy deposited along the reconstructed track |
| `Momentum` | `[nTracks]` | Momentum estimate |
| `Length` | `[nTracks]` | Reconstructed projected areal density, not plain geometric length |
| `Length_3D` | `[nTracks]` | Reconstructed 3D areal density |
| `Charge` | `[nTracks]` | Reconstructed charge sign |
| `Charge_Kalman` | `[nTracks]` | Charge estimate from Kalman fit |
| `Charge_Kalman_curvature` | `[nTracks]` | Charge estimate from Kalman curvature |
| `Chi2_minus` | `[nTracks]` | Kalman/charge fit chi-squared for negative-charge hypothesis |
| `Chi2_plus` | `[nTracks]` | Kalman/charge fit chi-squared for positive-charge hypothesis |

Important: `Length` and `Length_3D` are areal-density-like quantities in `g/cm^2`, not simply distances in mm.

## Track-hit information

| Branch | Shape | Meaning |
| --- | --- | --- |
| `TrackHitPos` | `[nTracks][200][4]` | Reconstructed hit positions for each track, stored as `[x, y, z, t]` |
| `TrackHitEnergies` | `[nTracks][200]` | Reconstructed hit energies for each track |
| `TrackHitBarType` | `[nTracks][200]` | Bar/view/type information for each track hit |

For `TrackHitPos`, the time coordinate is the 4th component: `TrackHitPos[track][hit][3] = t`.
There is no separate per-hit `TrackHitTime` branch in `Reco_Tree`; the hit time is packed into `TrackHitPos`.

Note: older docs sometimes described `TrackHitPos` as `[3]`; the current writer uses `[4]`.

## Kalman information

| Branch | Shape | Meaning |
| --- | --- | --- |
| `nKalmanNodes` | `[nTracks]` | Number of Kalman nodes for each track |
| `KalmanPos` | `[nTracks][200][3]` | Kalman-smoothed position estimates `[x, y, z]` |
| `KalmanPos_plus_chi2` | `[nTracks][200][4]` | Kalman positions/diagnostics for positive-charge hypothesis |
| `KalmanPos_minus_chi2` | `[nTracks][200][4]` | Kalman positions/diagnostics for negative-charge hypothesis |
| `KalmanTruePos` | `[nTracks][200][3]` | Truth-matched positions at Kalman nodes, for validation/debugging |

`KalmanPos` and `KalmanTruePos` do not carry a time component; they are 3-position arrays.

## Kalman bar/view/plane mapping

Each `[3]` stores bar/view/plane-style indices.

| Branch | Shape | Meaning |
| --- | --- | --- |
| `RecoTrackKalmanFirstPlaneBarView` | `[nTracks][3]` | Bar/view/plane at first Kalman node |
| `RecoTrackKalmanLastPlaneBarView` | `[nTracks][3]` | Bar/view/plane at last Kalman node |
| `RecoTrackKalmanPlaneBarView` | `[nTracks][200][3]` | Bar/view/plane at each Kalman node |
| `RecoTrackKalmanFirstPlaneBarViewTrue` | `[nTracks][3]` | Truth-matched bar/view/plane at first Kalman node |
| `RecoTrackKalmanLastPlaneBarViewTrue` | `[nTracks][3]` | Truth-matched bar/view/plane at last Kalman node |
| `RecoTrackKalmanPlaneBarViewTrue` | `[nTracks][200][3]` | Truth-matched bar/view/plane at each Kalman node |

## Related trees

- [`Truth_Info`](Truth_Info): reco-to-truth matching and slice-level truth summaries
- [`Truth_Spill`](Truth_Spill): authoritative particle and vertex truth
- [`Line_Candidates`](Line_Candidates): Hough lines, per-view candidates, clusters, and lower-level reco debugging information
- [`Metadata`](Metadata): geometry/version information
