The code lives in the EnergyResolution subdir in the [kleykamp_validation branch of dune_tms](https://github.com/DUNE/dune-tms/tree/kleykamp_validation/scripts/EnergyResolution). It takes in the validation plots, [described here](https://github.com/DUNE/dune-tms/wiki/Validation-Plots)


Then take the output file and call:

```bash
python fit_resolution.py /exp/dune/data/users/kleykamp/dune-tms/Validation/Tracking_Validation/2025-04-10_stereo.root
```

It will do a bunch of fits, and then output the linear fit function.

```bash
#{Chi}^2/dof: 5.688	ndf: 10	chi2/ndf: 0.5688	mean: -0.07 +/- 0.45	sigma: 0.03 +/- 1.11	0
Fit function:
#define length_to_energy(l) (1.75*l*1.0020 + -0.7820)*1e-3
```

Example output plots: `/exp/dune/app/users/kleykamp/tms_validation/dune-tms/scripts/EnergyResolution/2025-04-10_stereo`

This function then can be placed in the validation scripts as the correct function for this sample (changes per geometry and with reco changes). Add it to the [function](https://github.com/DUNE/dune-tms/blob/kleykamp_validation/scripts/Validation/Tracking_Validation.cpp#L78), and assign the right enum based on your naming scheme [here](https://github.com/DUNE/dune-tms/blob/kleykamp_validation/scripts/Validation/Tracking_Validation.cpp#L110)

# Tech Note
Here's the [energy resolution tech note](https://docs.dunescience.org/cgi-bin/sso/ShowDocument?docid=32788)


# Location of plots
The code is [here](https://github.com/DUNE/dune-tms/blob/kleykamp_validation/scripts/Validation/EnergyResolution.cxx). It reco/true in slices of true energy, along with diagnostic plots.

Outputs to `<basedir>/energy_resolution`