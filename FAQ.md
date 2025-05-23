## General
### **How do I report an issue?**
If you encounter an issue, please reach out on DUNE Slack:
- For coding-related issues: [#nd_muon_spectrometer_code](https://dunescience.slack.com/archives/C041ZU59LLV)
- For general issues: [#nd_muon_spectrometer](https://dunescience.slack.com/archives/C0183BT3W1W)

You can also create an issue on our [issue tracker](https://github.com/DUNE/dune-tms/issues). Providing logs, code snippets, and other relevant information will help us address your issue more efficiently.

### **Where should my code go?**
Most user scripts related to `dune-tms` should go into a subdirectory within the [scripts directory](https://github.com/DUNE/dune-tms/tree/main/scripts). We recommend creating a new branch for your changes and pushing frequently. When you're ready, create a Pull Request (PR).

- Detector simulation and reconstruction codes are in the [src directory](https://github.com/DUNE/dune-tms/tree/main/src).
- The `ConvertToTMSTree.cpp` code resides in the [app directory](https://github.com/DUNE/dune-tms/tree/main/app).
- Config files are located in the [config directory](https://github.com/DUNE/dune-tms/tree/main/config).

Geometry-related codes live in a [separate repository](https://github.com/DUNE/dunendggd/wiki), see also the [#nd_geometry slack page](https://dunescience.slack.com/archives/C0500L3MXCP). For fermigrid and NERSC production, please refer to their respective [wiki pages](https://github.com/DUNE/ND_Production/wiki). Usually, you don't run production directly; instead, make requests through ND_reco/sim convenors ([slack channel](https://dunescience.slack.com/archives/CKXSC8EG3)) who make requests to nd production ([slack channel](https://dunescience.slack.com/archives/C024XLYKCDP)).

### **What's the procedure for committing/updating code?**
Anyone with dune git access rights can create their own branch. To commit code to `develop`:
1. Clean up and validate your changes.
2. Create a Pull Request (PR) from your branch.
3. Explain what the PR does in the description.
4. Tag liam (`@LiamOS`) as a reviewer.

## Datasets
### **Where are datasets located?**
See our [datasets](datasets) page for more information.

### **What versions of dune-tms, genie, and edep-sim were used to create datasets?**
Check the [datasets](datasets) page. If the information is not there, please add it or reach out to someone who might know.

### **How can I visualize geometry?**
Visit the [online visualizer](https://dune.github.io/dunendggd/) for interactive geometry visualization. Also, see the [geometry wiki](https://github.com/DUNE/dunendggd/wiki) and [geometry Slack channel](https://dunescience.slack.com/archives/C0500L3MXCP).

### **What is the fiducial volume of the TMS/LAr?**
The current simulation geometries are described [here](Geometries-for-simulation-for-datasets). The fiducial volume for TMS and LAr is defined in the [reco config](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Default_Config.toml#L106), but note that these are currently set up for geometry v3 (as of 2024-08-12). For TMS including steel, see [TMS_Start/End_Exact in TMS_Constants.h](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Constants.h#L64-L67).

## Coding
### **Should I write scripts in Python or C++?**
Both languages are suitable for different tasks. Choose the one you're most comfortable with, but be prepared to switch if needed.

### **My Python code is slow.**
Rewrite your Python script in C++. You can find an example in the [Validation directory](https://github.com/DUNE/dune-tms/blob/main/scripts/Validation/Reco_Tracks.cpp).

### **I'm having issues reading branches.**
Branches like `TrackHitPosU` are 3D arrays of track number, hit number, and orientation. You can find all branch definitions in [TMS_TreeWriter.cpp](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp). Here's an example:

```cpp
TrackHitPosU[10][200][2]
```

In Python, you read ROOT branches using a single-dimensional array. Look at existing Python code for examples on how to handle this.