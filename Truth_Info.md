# `Truth_Info` TTree

The `Truth_Info` TTree contains **truth-level (generator/Geant4)** information for each interaction in the event. It is aligned entry-by-entry with the `Reco_Tree` and `Line_Candidates` trees. There's also the `Truth_Spill` tree which is similar but has no reco-matching stuff and is aligned to the spill.

> ⚠️ Do **not** use this tree for reconstruction-level plots, except where no reco exists (e.g. LAr tracks). For example, use `PositionLArEnd` to match to the TMS in absence of LAr reco.

📌 Branch definitions:  
https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp#L238

---

## ⚠️ General Usage Notes

- In cases of pileup, the interaction with the most visible energy deposited in the TMS during the time slice will be used for branches with only one option.
- Most reconstruction related quantities only care about what was reconstructed, not which during which interaction. Use *Truth-Reco Track Matching* variables.

---

## 🚀 High Level Overview

The `Truth_Info` TTree contains:
- **Truth-matched information for the reco tracks** - see *Truth-Reco Track Matching*
- **Neutrino information** - see *Incoming Neutrino Information*
- **Particle by particle information** - see *Other Particles in the Interaction*

---

## 🗂️ Event Metadata

| Branch | Description |
|--------|-------------|
| `EventNo`, `SpillNo`, `RunNo` | Basic identifiers for the current event/spill/run |
| `TruthInfoIndex` | Index of this event in `Truth_Info` |
| `TruthInfoNSlices` | Number of slices this event was divided into |
| `nPrimaryVertices` | Number of primary vertices in the spill |
| `HasPileup` | Whether multiple interactions are present |

---

## 🔗 Truth-Reco Track Matching

A reco track may be composed of energy from multiple particles. The one contributing most visible energy is labeled the **primary**.

| Branch | Description |
|--------|-------------|
| `RecoTrackN` | Number of reconstructed tracks |
| `RecoTrackTrueVisibleEnergy` | Total true energy in reco hits |
| `RecoTrackPrimaryParticleIndex` | Index into `PDG[]` of dominant truth particle |
| `RecoTrackPrimaryParticleTrueVisibleEnergy` | Energy from primary particle |
| `RecoTrackSecondaryParticleIndex` | Same as above, for secondary |
| `RecoTrackSecondaryParticleTrueVisibleEnergy` | Energy from secondary particle |
| `RecoTrackPrimaryParticleTrueMomentumTrackStart` | Start momentum 4-vector of matched truth particle |
| `RecoTrackPrimaryParticleTrueMomentumTrackEnd` | End momentum 4-vector |
| `RecoTrackPrimaryParticleTruePositionTrackStart` | Start position (closest in Z to reco start) |
| `RecoTrackPrimaryParticleTruePositionTrackEnd` | End position (closest in Z to reco end) |

📌 Full list is here:  
https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp#L344

---

## 🧊 Incoming Neutrino Information

| Branch         | Description |
|----------------|-------------|
| `Interaction`  | GENIE reaction string. E.g. `[CC]QES`, `[NC]dis`, etc. |
| `IsCC`         | 1 = Charged Current; 0 = Neutral Current |
| `NeutrinoPDG`  | PDG code: 12 = νₑ, 14 = ν_μ |
| `NeutrinoP4`   | Neutrino 4-momentum: Px, Py, Pz, Energy |
| `NeutrinoX4`   | Neutrino 4-position: X, Y, Z, Time |

---

## 🧪 Outgoing Lepton Information

Only filled if a vertex deposited visible energy in the TMS. In pileup, selects lepton whose vertex deposited the highest visible energy in the TMS.

| Branch              | Description |
|---------------------|-------------|
| `LeptonPDG`         | PDG code |
| `LeptonP4`, `LeptonX4` | 4-momentum and 4-position |
| `MuonP4`            | Muon starting 4-momentum |
| `Muon_Vertex`       | Starting 4-position |
| `Muon_Death`        | Stopping 4-position |
| `Muon_TrueKE`       | True starting kinetic energy |
| `Muon_TrueTrackLength` | Track length weighted by areal density |

---

## 🚧 Fiducial Volume Flags

Use these flags to select interactions/particles that are within the LAr or TMS fiducial regions.
- **Start** - Starts in the region
- **Touch** - Touches the region at some point in its lifespan
- **End** - Ends in the region

### Per interaction:
- `InteractionTMSFiducial`, `InteractionLArFiducial`
### Per particle:
- `TMSFiducialStart[i]`, `TMSFiducialTouch[i]`, `TMSFiducialEnd[i]`
- `LArFiducialStart[i]`, `LArFiducialTouch[i]`, `LArFiducialEnd[i]`
### Per reco track:
- `RecoTrackPrimaryParticleTMSFiducialStart[i]`, `RecoTrackPrimaryParticleTMSFiducialTouch[i]`, `RecoTrackPrimaryParticleTMSFiducialEnd[i]`
- `RecoTrackPrimaryParticleLArFiducialStart[i]`, `RecoTrackPrimaryParticleLArFiducialTouch[i]`, `RecoTrackPrimaryParticleLArFiducialEnd[i]`

---

## 🧬 Other Particles in the Interaction

| Branch         | Description |
|----------------|-------------|
| `nTrueParticles`   | Total number of GENIE truth particles |
| `PDG`              | PDG code (13 = μ⁻, -13 = μ⁺, etc.) |
| `TrackId`          | Track ID |
| `VertexID`         | Vertex this particle originates from |
| `Parent`           | Parent particle index (-1 = primary) |
| `TrueVisibleEnergy`| Visible energy deposited in TMS |
| `BirthMomentum`, `DeathMomentum` | True birth/death 4-momentum (death may be unreliable) |
| `BirthPosition`    | Creation position (or death, depending) |
| `TrueVisibleEnergy[i]` | Energy deposited in the TMS |
| `TrueVisibleEnergyInSlice[i]` | Energy deposited in the selected slice |
| `TruePathLength[i]`, `TruePathLengthIgnoreY[i]` | Track length in space and projected |
| `TruePathLengthInTMS[i]`, `TruePathLengthInTMSIgnoreY[i]` | Same, but only in TMS volume |

---

## 📌 Key Position & Momentum Points

For detector geometry analysis and matching, these branches store particle position and momentum at specific detector boundaries:

| Region       | Position Branch      | Momentum Branch      |
|--------------|----------------------|----------------------|
| LAr Start    | `PositionLArStart`   | `MomentumLArStart`   |
| LAr End      | `PositionLArEnd`     | `MomentumLArEnd`     |
| TMS Start    | `PositionTMSStart`   | `MomentumTMSStart`   |
| TMS End      | `PositionTMSEnd`     | `MomentumTMSEnd`     |

Additional special regions include:
- Thin section of TMS
- First two TMS planes
- Z-crossings at LAr-TMS boundaries

📎 Related references:
- [Detector diagram – Slide 4](https://indico.fnal.gov/event/64284/contributions/289036/attachments/176723/240279/Kleykamp_2024-04-12.pdf)
- [Definition in code](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp#L306C1-L311C105)

---

## ⚖️ Interaction Energy Fractions (Time Slice Tuning)

These are used to tune the time-slicer: maximize energy from one vertex, minimize from others (pileup).

| Branch | Description |
|--------|-------------|
| `VertexIdOfMostEnergyInEvent` | Vertex depositing most energy in slice |
| `TotalVisibleEnergyFromVertex` | Total energy from dominant vertex |
| `VisibleEnergyFromVVerticesInSlice`, `VisibleEnergyFromUVerticesInSlice` | Combined visible energy from all contributing vertices |
| `VertexVisibleEnergyFractionInSlice` | Fraction of primary vertex's energy inside slice |
| `PrimaryVertexVisibleEnergyFraction` | Energy of primary vertex relative to total |

---

## 📘 PDG Code Reference

Use this [PDG table](https://pdg.lbl.gov/2007/reviews/montecarlorpp.pdf) to interpret `PDG` values.  
Examples:
- Muon: `13`
- Anti-muon: `-13`
- Proton: `2212`
- Neutron: `2112`

---

## 🔬 Truth Hits (Advanced Use)

The tree includes detailed truth info for every hit:
- Hit positions, energies, PE counts, timing
- Associated true particles, bar/plane/view IDs

Useful for validation, overlay studies, and time-slicing tuning.

📎 See `TrueHit*` and `TrueNonTMSHit*` branches in the full tree.

---
