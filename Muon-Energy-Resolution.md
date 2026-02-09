The code lives in the EnergyResolution subdir in the [kleykamp_validation branch of dune_tms](https://github.com/DUNE/dune-tms/tree/kleykamp_validation/scripts/EnergyResolution). It takes in the validation plots, [described here](https://github.com/DUNE/dune-tms/wiki/Validation-Plots)


Then take the output file and call:

```bash
python fit_resolution.py /exp/dune/data/users/kleykamp/dune-tms/Validation/Tracking_Validation/2025-04-10_stereo.root
```

It will do a bunch of fits, and then output the linear fit function.

# Tech Note
Here's the [energy resolution tech note](https://docs.dunescience.org/cgi-bin/sso/ShowDocument?docid=32788)


# Location of plots
The code is [here](https://github.com/DUNE/dune-tms/blob/kleykamp_validation/scripts/Validation/EnergyResolution.cxx). It reco/true in slices of true energy, along with diagnostic plots.

Outputs to `<basedir>/energy_resolution`