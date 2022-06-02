The block control program is implemented as a module having a specific interface and not spoiling any global name spaces (except for generated Lua functions which you enter into track contacts on the layout). The module does not use any data slots ot tag texts.
 
The module contains following parts:
* Initialization (once)
    * Consistency checks
    * Copy user data into internal tables
* Set runtime parameters (at any time)
* Find mode for trains (once)
* Automatic mode (called in EEPMain)
* Show status (at any time)

