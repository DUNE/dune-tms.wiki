# `Truth_Info` TTree

Last revised: 2026-06-15

`Truth_Info` is the slice/reconstruction-associated truth-summary tree. Use it mainly to connect reconstructed tracks in [`Reco_Tree`](Reco_Tree) back to authoritative particle and vertex truth in [`Truth_Spill`](Truth_Spill).

Branch names below were checked against [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp).

## Strong usage rule

For new analyses:

- Use [`Truth_Spill`](Truth_Spill) for full particle and vertex truth.
- Use `Truth_Info` for reco-to-truth matching, slice-level summaries, and true-hit debugging.
- Use `RecoTrackPrimaryParticle*` and `RecoTrackSecondaryParticle*` as summaries of the top truth contributors to each reconstructed track. For the full particle record, use `Truth_Spill`.

The most important `Truth_Info` branches are the reco-track matching branches, especially:

- `RecoTrackPrimaryParticleIndex`
- `RecoTrackSecondaryParticleIndex`
- `RecoTrackTrueVisibleEnergy`
- `RecoTrackPrimaryParticleTrueVisibleEnergy`
- `RecoTrackSecondaryParticleTrueVisibleEnergy`

The particle indices refer to the particle arrays in `Truth_Spill` for the corresponding spill.

## Entry alignment

`Truth_Info` is filled with `Reco_Tree` and `Line_Candidates` for reconstructed events/time slices.

`Truth_Spill` is spill-level. Use `TruthInfoIndex` and `TruthInfoNSlices` in `Truth_Spill` to connect spill-level truth to the relevant `Truth_Info` slices.

## Shared event metadata

These branches are also present in `Truth_Spill`:

| Branch | Meaning |
| --- | --- |
| `EventNo` | Event number |
| `SpillNo` | Spill number |
| `RunNo` | Normalized run number for event-level use |
| `IsCC` | Whether the selected interaction is charged-current |
| `Interaction` | GENIE reaction string |
| `TruthInfoIndex` | For spill entries, first associated `Truth_Info` entry |
| `TruthInfoNSlices` | Number of associated `Truth_Info` slices |
| `nPrimaryVertices` | Number of primary vertices |
| `HasPileup` | Whether multiple vertices are present |
| `NeutrinoPDG` | Incoming neutrino PDG code |
| `NeutrinoP4` | Incoming neutrino four-momentum `[px, py, pz, E]` |
| `NeutrinoX4` | Incoming neutrino four-position `[x, y, z, t]` |

## Lepton and dominant-vertex summary

These branches summarize the selected/dominant interaction in the time slice. In pileup, branches with only one value generally correspond to the vertex depositing the most visible energy in the slice.

| Branch | Meaning |
| --- | --- |
| `nParticles` | Number of true particles seen by this event object |
| `LeptonPDG` | Outgoing lepton PDG code |
| `LeptonP4` | Outgoing lepton four-momentum `[px, py, pz, E]` |
| `LeptonX4` | Outgoing lepton four-position `[x, y, z, t]` |
| `MuonP4` | True muon birth four-momentum, when a fundamental muon is found |
| `Muon_Vertex` | True muon birth position |
| `Muon_Death` | True muon death position |
| `Muon_TrueKE` | True muon kinetic energy |
| `Muon_TrueTrackLength` | True muon track length / areal-density-like range quantity |

## Slice energy summaries

These branches are useful for pileup and time-slicer studies.

| Branch | Meaning |
| --- | --- |
| `VertexIdOfMostEnergyInEvent` | Vertex ID with most visible energy in this event/slice |
| `VisibleEnergyFromVertexInSlice` | Visible energy from the dominant vertex in this slice |
| `TotalVisibleEnergyFromVertex` | Total visible energy from that vertex |
| `VisibleEnergyFromOtherVerticesInSlice` | Visible energy in the slice from other vertices |
| `VertexVisibleEnergyFractionInSlice` | Fraction of that vertex's total visible energy captured in the slice |
| `PrimaryVertexVisibleEnergyFraction` | Fraction of slice visible energy from the dominant vertex |
| `LArOuterShellEnergy` | Energy in LAr shell/collar |
| `LArTotalEnergy` | Total LAr energy |
| `TotalNonTMSEnergy` | Total non-TMS energy |
| `LArOuterShellEnergyFromVertex` | LAr shell/collar energy from dominant vertex |
| `LArTotalEnergyFromVertex` | LAr energy from dominant vertex |
| `TotalNonTMSEnergyFromVertex` | Non-TMS energy from dominant vertex |

## Reco-track truth matching

A reconstructed track can contain visible energy from more than one truth particle. `Truth_Info` labels the particle contributing the most visible energy as the primary particle for that reco track, and the second-largest contributor as the secondary particle.

| Branch | Meaning |
| --- | --- |
| `RecoTrackN` | Number of reconstructed tracks |
| `RecoTrackTrueVisibleEnergy[i]` | Total true visible energy in reco track `i` |
| `RecoTrackPrimaryParticleIndex[i]` | Index of dominant truth particle in `Truth_Spill` particle arrays |
| `RecoTrackPrimaryParticleTrueVisibleEnergy[i]` | Visible energy in the reco track from the primary truth particle |
| `RecoTrackPrimaryParticleTrueNHits[i]` | Number of hits in the reco track from the primary truth particle |
| `RecoTrackSecondaryParticleIndex[i]` | Index of second-largest truth contributor in `Truth_Spill` particle arrays |
| `RecoTrackSecondaryParticleTrueVisibleEnergy[i]` | Visible energy from the secondary truth particle |
| `RecoTrackSecondaryParticleTrueNHits[i]` | Number of hits from the secondary truth particle |
| `RecoTrackNHits[i]` | Number of reco hits in track `i` |
| `RecoTrackTrueHitPosition[i][hit][4]` | Truth position associated with reco-track hits |

## Matched-particle summaries

The `RecoTrackPrimaryParticle*` branches describe the true particle that contributed the most visible energy to each reconstructed track. The `RecoTrackSecondaryParticle*` branches describe the true particle with the second-highest visible-energy contribution.

These branches summarize the top two truth contributors to each reconstructed track. `dune-tms` does **not** save equivalent per-track summaries for the third, fourth, etc. truth particles contributing to the same reco track.

Examples:

- `RecoTrackPrimaryParticlePDG`
- `RecoTrackPrimaryParticleIsPrimary`
- `RecoTrackPrimaryParticleTrueMomentum`
- `RecoTrackPrimaryParticleTruePositionStart`
- `RecoTrackPrimaryParticleTruePositionEnd`
- `RecoTrackPrimaryParticleTrueTrackLength`
- `RecoTrackPrimaryParticleTrueTrackLengthIgnoreY`
- `RecoTrackPrimaryParticleTrueTrackLengthInTMS`
- `RecoTrackPrimaryParticleTrueMomentumEnteringTMS`
- `RecoTrackPrimaryParticleTrueMomentumLeavingTMS`
- `RecoTrackPrimaryParticleTruePositionEnteringTMS`
- `RecoTrackPrimaryParticleTruePositionLeavingTMS`
- `RecoTrackPrimaryParticleTruePositionLeavingLAr`
- `RecoTrackPrimaryParticleTrueMomentumLeavingLAr`
- `RecoTrackPrimaryParticleTMSFiducialStart/Touch/End`
- `RecoTrackPrimaryParticleLArFiducialStart/Touch/End`
- `RecoTrackPrimaryParticleVtxId`
- `RecoTrackPrimaryParticleVtxFiducialCut`
- `RecoTrackPrimaryParticleVtxShellEnergyCut`
- `RecoTrackPrimaryParticleVtxNDPhysicsCut`
- `RecoTrackSecondaryParticlePDG`
- `RecoTrackSecondaryParticleIsPrimary`
- `RecoTrackSecondaryParticleTrueMomentum`
- `RecoTrackSecondaryParticleTruePositionStart`
- `RecoTrackSecondaryParticleTruePositionEnd`

Use these branches when you want the true reconstructed particle summary for each reco track. Use `RecoTrackPrimaryParticleIndex` / `RecoTrackSecondaryParticleIndex` plus [`Truth_Spill`](Truth_Spill) when you need the full particle record or stable particle/vertex provenance.

## True-hit debugging branches

`Truth_Info` also includes detailed true-hit and reco-hit debugging branches. These are useful for detector-simulation validation, time-slicer studies, and debugging hit-level truth matching.

Examples include:

- `NTrueHits`
- `TrueHitX`, `TrueHitY`, `TrueHitZ`, `TrueHitT`, `TrueHitE`
- `TrueHitPE`, `TrueHitPEAfterFibers`, `TrueHitPEAfterFibersLongPath`, `TrueHitPEAfterFibersShortPath`
- `TrueNTrueParticles`
- `TrueLeptonicEnergy`, `TrueHadronicEnergy`
- `TrueRecoHitX`, `TrueRecoHitY`, `TrueRecoHitZ`, `TrueRecoHitT`, `TrueRecoHitE`
- `TrueRecoHitTrackX`, `TrueRecoHitTrackY`
- `TrueRecoHitTrackXUncertainty`, `TrueRecoHitTrackYUncertainty`
- `TrueRecoHitPE`, `TrueRecoHitEVis`, `TrueRecoHitIsPedSupped`
- `TrueHitBar`, `TrueHitPlane`, `TrueHitView`

## PDG reference

Useful PDG codes:

- muon: `13`
- anti-muon: `-13`
- proton: `2212`
- neutron: `2112`

For full PDG references, use the [Particle Data Group](https://pdg.lbl.gov/).
