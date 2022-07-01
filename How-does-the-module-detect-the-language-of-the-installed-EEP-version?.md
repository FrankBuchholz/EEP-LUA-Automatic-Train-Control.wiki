The module shows status messages in the event window either in German, English or French according to the language with which EEP is installed.

As of EEP 17 it is easy to detect the installed language by simply inspecting variable `EEPLng` (see https://www.eepforum.de/forum/thread/35082-9-1-system-variablen/ ).

In older versions you could read file `eep.lng` and interpret one of the entries in that file to detect the language. Here is an example how to use the entry `IDC_BUT_CLOSE` near the beginning of the file (you find deactivated code to interpret the sections and all entries as well):

```
local language = "ENG"

if EEPLng then       -- Variable EEPLng showing the installed language version of EEP is available as of EEP 17 only

  language = EEPLng

else

  -- Read file eep.lng to identify the installed language
  local filename = "eep.lng"
  local file = io.open(filename, "r") 
  if file then
    --local section
    for line in io.lines(filename) do
      -- Read section
      --local s = line:match("^%[([^%]]+)%]")
      --if s then section = s end
      
      -- Read Entry
      --local key, value = line:match("^(%w+)%s-=%s-(.+)")
      
      -- Read specific entry
      --local value = line:match("^IDC_BUTTON_EXIT%s-=%s-\"(.+)\"")   -- Ende    Exit  Quitter (at the end of the file)
      local value = line:match("^IDC_BUT_CLOSE%s-=%s-\"(.+)\"")       -- Beenden Close Fermer  (at the beginning of the file)
      if value then
        if     value == "Beenden" then language = "GER"
        elseif value == "Close"   then language = "ENG"
        elseif value == "Fermer"  then language = "FRA"
        end
        break
      end
    end
    file:close()
  end
  
end
```