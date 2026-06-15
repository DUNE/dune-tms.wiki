# TMS Detector Simulation

Last revised: 2026-06-15

This page describes the detector-simulation model used by `dune-tms`: how edep-sim energy deposits in scintillator bars are converted into reconstructed TMS hits.

For production sample locations, see [Datasets](Datasets). For the code-level processing flow, see [dune-tms Primer](dune-tms-Primer).

## High-level pipeline

The detector simulation starts from edep-sim energy deposits and applies a simplified model of the TMS scintillator/readout chain:

```text
edep-sim energy deposits
  -> scintillator light yield
  -> Birks suppression
  -> Poisson fluctuations
  -> WLS fiber path length and attenuation
  -> timing delays
  -> readout-window merging
  -> pedestal thresholding / calibration
  -> reconstructed TMS hits
```

Those reconstructed hits are then passed to the time slicer and track reconstruction.

## Code and configuration pointers

The main detector-simulation code is in:

- [`src/TMS_Event.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.cpp)
- [`src/TMS_Event.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.h)
- [`src/TMS_Readout_Manager.cpp`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Readout_Manager.cpp)
- [`src/TMS_Readout_Manager.h`](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Readout_Manager.h)

The main readout/detector-simulation configuration file is:

- [`config/TMS_Readout_Default_Config.toml`](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Readout_Default_Config.toml)

The executable that drives detector simulation and reconstruction is:

- [`app/ConvertToTMSTree.cpp`](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp)

## Detector model

The TMS uses scintillator bars. Each bar contains a wavelength-shifting fiber (WSF) connected to the SiPM readout on one end. The opposite end is assumed to be mirrored with 95% reflection efficiency.

edep-sim records the energy deposited in each scintillator bar. The detector simulation converts that energy deposit into photo-electrons (PE), applies optical/readout effects, merges hits within a readout window, and outputs reconstructed hits for later reconstruction.

The detector simulation mainly changes two things relative to the raw edep-sim energy deposit:

- **hit energy**: light yield, Birks suppression, attenuation, fluctuations, thresholds, calibration
- **hit time**: scintillation timing, WSF timing, photon statistics, fiber propagation delays

## Energy deposit to reconstructed hit

### 1. Light yield

The energy deposited in edep-sim is converted to a raw number of true photo-electrons:

```text
PE_true = E_dep * 50 PE / MeV
```

The expected light yield is about 50 PE/MeV for this scintillator.

### 2. Birks suppression

Birks suppression reduces light yield when a large amount of energy is deposited in a small region. This matters most for relatively high-`dE/dx` deposits, especially from protons.

The current model uses:

```text
PE_suppressed = PE_true / (1 + B * dE/dx)
```

with Birks parameter:

```text
B = 0.0905 mm / MeV
```

This value was taken from MINERvA, which uses similar scintillator.

### 3. Poisson fluctuations

Photon creation from scintillation is statistical. The simulation applies a Poisson throw using the suppressed PE as the mean.

### 4. Fiber path length and attenuation

The PE are split into two possible paths with a binomial throw:

- **short path**: light travels directly to the readout end
- **long path**: light travels to the mirrored end, reflects with 95% efficiency, then travels to the readout end

Attenuation is modeled with an exponential loss:

```text
A = exp(-1.8 * d / 4.160 m)
```

where:

- `d` is the fiber path length
- `4.160 m` is the attenuation length
- `1.8` is a geometric correction for the longer effective path as light bounces in the fiber

The long and short paths are calculated separately.

### 5. Timing delays

The hit time is delayed by several effects:

1. fast scintillation in the scintillator bar, with average time scale around 2--3 ns
2. WSF re-emission, with average time scale around 20 ns for single-PE hits
3. photon statistics: more photons make prompt light more likely; fewer photons increase the chance of delayed hits
4. fiber propagation delay, with light traveling through the fiber at roughly `c / (1.8 * 1.5)`

A low-PE hit far from the readout can therefore be delayed significantly.

### 6. Hit merging and readout window

All hits on a channel within a single readout window are merged to simulate readout. The start of the readout window is defined by the first photon reaching the readout.

The default readout window is 120 ns, with no deadtime. This is configurable in [`TMS_Readout_Default_Config.toml`](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Readout_Default_Config.toml).

### 7. Pedestal subtraction and calibration

A Gaussian random fluctuation with mean 0 and sigma 0.4 PE is added to simulate readout noise.

If the hit energy is not above the pedestal threshold, currently 3 PE, the hit is removed to simulate pedestal subtraction.

The remaining hit is converted into reconstructed hit energy using a rough calibration so that, on average:

```text
reco hit energy ~= true hit energy
```

## Current limitations and planned improvements

The detector simulation is intentionally simplified. Important limitations include:

- **Cherenkov light is not yet included.** Cherenkov light can be absorbed by the WSF and contribute to the total signal. It may contribute a significant fraction, roughly 20--50%, of the observed light.
- **Short-range attenuation is not yet simulated.** This would model extra light from energy deposits close to the readout end using an additional shorter attenuation length.
- **Deadtime code exists but is minimally validated.** The current readout is expected to have little or no deadtime.
- **Noise and crosstalk are not fully simulated.** The expected noise rate is low, roughly six noise hits per time slice based on a Mu2e-like readout estimate of 600 noise hits per spill and about 100 time slices per spill.

These limitations matter when comparing simulation to real detector behavior or when validating reconstruction performance near thresholds, in high-occupancy regions, or for timing-sensitive studies.

## Production context

Official production samples are produced through ND production workflows, not by manually running every GENIE/edep-sim/spill-building stage inside `dune-tms`.

At a high level, modern MicroProd/MiniProd samples typically involve:

1. GENIE generation for ND-LAr/ND complex interactions
2. rock-muon generation, often using a rockbox-style filtering technique
3. edep-sim detector propagation
4. spill building / overlay to create spill-like files
5. TMS reconstruction output, when produced

For current sample locations and examples of spill-like edep-sim files useful for local `dune-tms` testing, see [Datasets](Datasets). For authoritative production details, use the [ND Production Samples](https://github.com/DUNE/ND_Production/wiki/Production-Samples) page.

## References

- [Optical model slides](https://indico.fnal.gov/event/58097/contributions/276419/attachments/171346/231058/Kleykamp_2023-09-26%20%281%29.pdf)
- [Timing simulation slides](https://indico.fnal.gov/event/58155/contributions/259094/attachments/163526/216499/Kleykamp_2023-02-01_timing.pdf)
- [ND geometry repository/wiki](https://github.com/DUNE/dunendggd)
