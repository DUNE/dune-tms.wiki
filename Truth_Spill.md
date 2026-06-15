# `Truth_Spill` TTree

Last revised: 2026-06-15

`Truth_Spill` is the authoritative spill-level truth table in `dune-tms` reconstruction output. Use it for particle-by-particle and vertex-by-vertex truth.

Branch names below were checked against [`src/TMS_TreeWriter.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp).

## When to use this tree

Use `Truth_Spill` for:

- full particle truth
- full vertex truth
- particle ancestry (`Parent`, `TrackId`)
- particle/vertex run provenance
- fiducial flags for truth particles and vertices
- true path lengths and TMS/LAr boundary crossing information

Do **not** use duplicated particle-truth payloads in `Truth_Info` for new analyses. `Truth_Info` should be treated as the reco-to-truth matching/slice-summary tree; `Truth_Spill` is the particle and vertex truth source.

## Entry alignment

`Truth_Spill` is filled once per spill, while `Reco_Tree` and `Truth_Info` are filled per reconstructed event/time slice.

`Truth_Spill` includes:

| Branch | Meaning |
| --- | --- |
| `TruthInfoIndex` | Index of the corresponding first `Truth_Info` entry |
| `TruthInfoNSlices` | Number of `Truth_Info` entries/slices associated with this spill |

These are the bridge from spill-level truth to slice-level reconstruction.

## Shared event metadata

These branches are shared with `Truth_Info` through `MakeTruthBranches(...)`:

| Branch | Meaning |
| --- | --- |
| `EventNo` | Event number |
| `SpillNo` | Spill number |
| `RunNo` | Normalized run number for event-level use |
| `IsCC` | Whether the selected interaction is charged-current |
| `Interaction` | GENIE reaction string |
| `TruthInfoIndex` | First associated `Truth_Info` entry |
| `TruthInfoNSlices` | Number of associated `Truth_Info` slices |
| `nPrimaryVertices` | Number of primary vertices |
| `HasPileup` | Whether multiple vertices are present |
| `NeutrinoPDG` | Incoming neutrino PDG code |
| `NeutrinoP4` | Incoming neutrino four-momentum `[px, py, pz, E]` |
| `NeutrinoX4` | Incoming neutrino four-position `[x, y, z, t]` |

## Particle table

The particle table is indexed by `i = 0 ... nTrueParticles-1`.

| Branch | Meaning |
| --- | --- |
| `nTrueParticles` | Number of true particles stored |
| `nTruePrimaryParticles` | Number of particles marked primary |
| `nTrueForgottenParticles` | Number of true particles omitted upstream/forgotten |
| `VertexID[i]` | Vertex ID associated with particle `i` |
| `ParticleRunNo[i]` | Raw run number for particle `i`, preserving rock/fiducial provenance |
| `VertexGlobalID[i]` | Global vertex ID built from `ParticleRunNo[i]` and `VertexID[i]` |
| `Parent[i]` | Parent track ID; `-1` indicates a primary/root particle |
| `TrackId[i]` | Geant4 track ID |
| `PDG[i]` | PDG code |
| `IsPrimary[i]` | Whether the particle is primary |
| `TrueVisibleEnergy[i]` | True visible energy deposited by this particle |
| `TrueNHits[i]` | Number of true hits associated with this particle |

## Particle path lengths

| Branch | Meaning |
| --- | --- |
| `TruePathLength[i]` | True path length / range-like quantity |
| `TruePathLengthIgnoreY[i]` | Same, ignoring Y contribution |
| `TruePathLengthInTMS[i]` | True path length restricted to TMS volume |
| `TruePathLengthInTMSIgnoreY[i]` | Same in TMS, ignoring Y contribution |

## Particle fiducial flags

Interaction-level flags:

| Branch | Meaning |
| --- | --- |
| `InteractionTMSFiducial` | Interaction vertex is inside TMS fiducial volume |
| `InteractionTMSFirstTwoModules` | Interaction vertex is inside first two TMS modules |
| `InteractionTMSThin` | Interaction vertex is inside thin TMS region |
| `InteractionLArFiducial` | Interaction vertex is inside LAr fiducial volume |

Particle-level flags:

| Branch | Meaning |
| --- | --- |
| `TMSFiducialStart[i]` | Particle starts in TMS fiducial volume |
| `TMSFiducialTouch[i]` | Particle touches TMS fiducial volume |
| `TMSFiducialEnd[i]` | Particle ends in TMS fiducial volume |
| `LArFiducialStart[i]` | Particle starts in LAr fiducial volume |
| `LArFiducialTouch[i]` | Particle touches LAr fiducial volume |
| `LArFiducialEnd[i]` | Particle ends in LAr fiducial volume |

## Particle birth/death and detector-boundary states

Four-vectors use `[px, py, pz, E]` for momenta and `[x, y, z, t]` for positions.

| Region / condition | Momentum branch | Position branch |
| --- | --- | --- |
| Birth | `BirthMomentum[i][4]` | `BirthPosition[i][4]` |
| Death | `DeathMomentum[i][4]` | `DeathPosition[i][4]` |
| LAr start | `MomentumLArStart[i][4]` | `PositionLArStart[i][4]` |
| LAr end | `MomentumLArEnd[i][4]` | `PositionLArEnd[i][4]` |
| TMS start | `MomentumTMSStart[i][4]` | `PositionTMSStart[i][4]` |
| TMS first-two-modules end | `MomentumTMSFirstTwoModulesEnd[i][4]` | `PositionTMSFirstTwoModulesEnd[i][4]` |
| TMS thin-section end | `MomentumTMSThinEnd[i][4]` | `PositionTMSThinEnd[i][4]` |
| TMS end | `MomentumTMSEnd[i][4]` | `PositionTMSEnd[i][4]` |
| Z at LAr end | `MomentumZIsLArEnd[i][4]` | `PositionZIsLArEnd[i][4]` |
| Z at TMS start | `MomentumZIsTMSStart[i][4]` | `PositionZIsTMSStart[i][4]` |
| Z at TMS end | `MomentumZIsTMSEnd[i][4]` | `PositionZIsTMSEnd[i][4]` |

## Vertex table

The vertex table is indexed by `j = 0 ... TrueVtxN-1`.

| Branch | Meaning |
| --- | --- |
| `TrueVtxN` | Number of true vertices stored |
| `TrueVtxX[j]`, `TrueVtxY[j]`, `TrueVtxZ[j]`, `TrueVtxT[j]` | Vertex four-position components |
| `TrueVtxPx[j]`, `TrueVtxPy[j]`, `TrueVtxPz[j]`, `TrueVtxE[j]` | Vertex four-momentum components |
| `TrueVtxPDG[j]` | Vertex primary/lepton PDG code as stored by `dune-tms` |
| `TrueVtxID[j]` | Vertex ID |
| `TrueVtxRunNo[j]` | Raw run number for this vertex |
| `TrueVtxGlobalID[j]` | Global vertex ID built from `TrueVtxRunNo[j]` and `TrueVtxID[j]` |
| `TrueVtxReaction[j]` | GENIE reaction string |

## Vertex energy and cuts

| Branch | Meaning |
| --- | --- |
| `TrueVtxHadronicELarShell[j]` | Hadronic energy in LAr shell/collar |
| `TrueVtxHadronicELAr[j]` | Hadronic energy in LAr |
| `TrueVtxHadronicETMS[j]` | Hadronic energy in TMS |
| `TrueVtxHadronicE[j]` | Total hadronic energy |
| `TrueVtxVisibleETMS[j]` | Visible energy in TMS |
| `TrueVtxVisibleELAr[j]` | Visible energy in LAr |
| `TrueVtxVisibleE[j]` | Total visible energy |
| `TrueVtxFiducialCut[j]` | Vertex passes fiducial cut |
| `TrueVtxShellEnergyCut[j]` | Vertex passes shell-energy cut |
| `TrueVtxNDPhysicsCut[j]` | Vertex passes ND physics-sample cut |

## Provenance note

Top-level `RunNo` is normalized for event-level use. For particle/vertex provenance, use the raw run-number branches:

- `ParticleRunNo`
- `TrueVtxRunNo`

and the corresponding global IDs:

- `VertexGlobalID`
- `TrueVtxGlobalID`
