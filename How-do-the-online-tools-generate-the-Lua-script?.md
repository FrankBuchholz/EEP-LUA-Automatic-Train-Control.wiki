1. The [Gleisplan program](https://frankbuchholz.github.io/EEP_convert_anl3_file/EEP_Gleisplan.html)​ loads and parses the `anl3` file.
1. The program identifies active tracks, that are tracks which can be reached by trains located on the layout (→​ table `trains`).
1. The program ​identifies all approaching signals and main signals on these active tracks.
​This means that signals which are located on not-connected other tracks like the invisible tracks for the main switch and the train switches on our demo layouts are ignored​.
1. The optional input fields "Block signals​" (only these signals are used as block signals​) and "Other signals​" (these signals are not used as block signals​) of the [generation program](https://frankbuchholz.github.io/EEP_convert_anl3_file/EEP_blockControl.html)​ are used to decide about the final list of block signals (→ ​table `block_signals`).
1. The program starts for every block signal and follows tracks _forwards_ spawning at to find all next signals (→​ table `routes`).
1. The program starts for every block signal and follows tracks _backwards_ to find the next signal on the other side of the track (→​ table `two_way_blocks`).
1. The program reads the list of EEP routes and prepares an allowed table for each EEP route.
1. Finally the data is sent to the [generation program](https://frankbuchholz.github.io/EEP_convert_anl3_file/EEP_blockControl.html)​ which shows the Lua code and copies it into the clipboard.