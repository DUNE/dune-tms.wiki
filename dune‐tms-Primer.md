# Code organization

Most of the code is in [src](https://github.com/DUNE/dune-tms/tree/main/src) but the actual executable is in [app/ConvertToTMSTree.cpp](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp). It runs both the detector simulation and the reconstruction, though in the future this will be split into two distinct steps. There are also config files that can change how the code operates in [config](https://github.com/DUNE/dune-tms/tree/main/config), but most of the time default values can be used. [TMS_Readout_Default_Config.toml](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Readout_Default_Config.toml) changes the detector simulation while [TMS_Default_Config.toml](https://github.com/DUNE/dune-tms/blob/main/config/TMS_Default_Config.toml) changes the reconstruction.

Most users will likely want to add the branches to the `tmsreco.root` output files. This is all done in [TMS_TreeWriter.cpp](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.cpp) and [TMS_TreeWriter.h](https://github.com/DUNE/dune-tms/blob/main/src/TMS_TreeWriter.h).

# Steps in processing an event

The edep sim (geant4) input files are processed into directly by [TMS_Event](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.cpp#L19). This will convert true hits into reconstructed hits by placing the hits in the center of each scinillator bar. Then all hits in the same bar that are close in time are merged into a single reconstructed hit. Also the hits are subjected to detector reconstruction effects such as noise and time delay from the fiber lengths. The detector simulation is all contained within [ApplyReconstructionEffects](https://github.com/DUNE/dune-tms/blob/main/src/TMS_Event.cpp#L736).

After this, [app/ConvertToTMSTree.cpp](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp) will optionally [run the time slicer](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp#L128) (see [this talk for time slicer info](https://indico.fnal.gov/event/53965/contributions/258132/attachments/163184/215898/Kleykamp_2023-01-24_timing.pdf)), save some truth info per slice, and finally [run the track finder](https://github.com/DUNE/dune-tms/blob/main/app/ConvertToTMSTree.cpp#L191). Then it optionally draws each event and writes out the event.

