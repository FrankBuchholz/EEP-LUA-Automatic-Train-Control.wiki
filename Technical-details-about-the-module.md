The block control program is implemented as a module having a specific interface and not spoiling any global name spaces (except for generated Lua functions which you enter into track contacts on the layout).
 
The module contains following parts:
* Initialization (once)
    * Consistency checks
    * Copy user data into internal tables
* Set runtime parameters (at any time)
* Find mode for trains (once)
* Run mode (called in EEPMain)
* Show status (at any time)

## Initialization (once)

The initialization of the module is implemented in function `init`.
This function runs some consistency checks on the user data, copies the user data into the internal tables, and activates the _“find mode for trains”_.

### Consistency checks

It’s optional to provide data for parameter `blockSignals` (which is an unordered array of block signal numbers describing which signals are under control of the module). If you provide this parameter, then you get additional consistency checks as part of the init call:
* Do all blocks used in parameters `allowed`, `twoWayBlocks`, `routes` and `paths` exist?
* Do all blocks in `blockSignals` have a starting and ending block in `routes`?

### Copy user parameter into internal tables

The user data is not used in its original form but transformed and copied into internal tables. This additional transformation decouples the format of the user input from the internal representation and prepares for performance optimizations.
Example: a complex path like  
	`{ {1,2}, 3, {4,5} }`  
in parameter paths which is a compact notation and still easy to understand for users is converted into a set of four simple paths like  
	`{ {1,3 4}, {1,3,5}, {2,3,4}, {2,3,5} }`  
which allows optimized access for the program.   

## Set runtime parameters (at any time)

**`logLevel`**: The module uses two auxiliary functions to print messages in the EEP log window.
Function `printLog` checks the current log level as defined with parameter `logLevel` and calls the original `print` function passing all other parameters to this function..
Function `check` does not use option `logLevel` but uses a similar approach to check a condition and prints the message if the condition is not met. This is similar to Lua function `assert` but without stopping the program flow.

**`showTippText`**: The function showSignalStatus is called in every cycle of function EEPMain. The boolean value of option showTippText is directly used to activate/deactivate the tipp texts. 

Some of the following format codes are used in the tipp texts: `<j>` left-aligned, `<c>` centered, `<r>` right-aligned, `<br>` line break, `<b>` bold `</b>`, `<i>` italic `</i>`, `<fgrgb=0,0,0>` font color, `<bgrgb=0,0,0>` background color, for details see [Tipp-Texte für Objekte und Kontaktpunkte](https://www.eepforum.de/forum/thread/34860-7-6-3-tipp-texte-f%C3%BCr-objekte-und-kontaktpunkte/)

**`start`**: You can use this option to start (true) or stop (false) the main signal (instead of calling `EEPSetSignal` by yourself). During _”find mode for trains”_, the start is delayed until all trains are identified and assigned to a block. Therefore you can set this option even during _“find mode for trains”_ without disturbing the program.

**`startTrains`**: Use this option to activate or deactivate all train signals (instead of calling `EEPSetSignal` for all train signals by yourself).

## Find mode for trains (once)

The purpose of the _”find mode for trains”_ is to find all trains running on the layout and identify the blocks where these trains are located. Because of this mode no data slots are required to keep track of the internal status of EEP between closing and reopening a track layout. You can save and load the layout at any time!  
The _”find mode for trains”_ first sets the main signal and all block signals to “red”. Trains are either already within the reach of a block signal or are traveling towards the next block. In any case these trains get identified and will stop at the block signal.  
The tipp texts on signals are activated and show the status of the blocks. (In addition you will see the signal position as well to verify if all signals show “red”).  
To end the ”find mode for trains” you have two options:
1. manually: simply check the layout if all trains came to a stop at a block signal. Then activate the main signal.
1. automatic: if you provide a complete table `trains` containing all trains then you can request automatic start via runtime parameter `start = true` which you can set using the function `set`. As soon as the _”find mode for trains”_ has identified all trains it will start run mode.
   
## Run mode (called in EEPMain)

The sensors (contacts) inform the module about trains entering a block by calling a generated function per block.  
Function `run` is the core of the module. The function 
* Identifies trains which have left blocks and releases these blocks (optional, using additional contacts),
* identifies trains which have entered blocks and initializes the wait time for these trains,
* decrements the wait time for all trains,
* searches for available routes/paths as soon as the wait time is over,
* chooses one of the available paths by random,
* releases blocks and turnouts behind the trains, 
* locks blocks and turnouts on the path of the trains,
* reverses the directions of trains if required,
* and finally sets the block signals to let the trains travel.

# Show status (at any time)

With a call to the function blockControl.printStatus() you can display the current status of trains, blocks and routes in the EEP event window. The call can be made via the Lua function of a contact or via any other function. If you insert the call directly or indirectly in EEPMain, then you can specify an additional parameter with which the repetition rate in seconds is determined. In this example, the status is displayed every 60 seconds:

```
function EEPMain()
  blockControl.run()
  blockControl.printStatus(60)
  return 1
end
```

Result:

![image](https://user-images.githubusercontent.com/46897145/171675677-2b4099f3-f1f2-473d-8d1d-e85726a4959f.png)


