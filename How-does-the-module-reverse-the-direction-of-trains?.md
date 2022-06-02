You can easily reverse the direction of trains using train contacts, however, there does not exist a similar function in Lua. The only option to change the speed of a train is using the function `EEPSetSpeed`, which requires that you have to calculate the value as well as the sign of the new target speed.

You can work with function `EEPGetSpeed`, but you will run into issues:
* This function retrieves the current speed but not the target speed (which would be the speed which you set in the interactive dialog in EEP).
* The current speed is usually smaller than the target speed, therefore trains would slow down after a couple of reverse operations.
* When the train stops at a signal the current speed is zero which does not give you any useful information for reversing the speed.  

The solution is to extend the trains table which now contains an absolute value of the target speed like `speed=40`. That's the easy part.

But which sign has to be used to set the new speed, +40 or -40 in this example?

To calculate the sign we can try to use the function `EEPGetSpeed`: If we retrieve, e.g. the value -19.5 we know that the train is currently running backwards and that we have to set the new speed to +40 to reverse the direction.

When you set a new speed using the function EEPSetSpeed the train will start moving at once. The train is no longer held by a signal. Therefore, you only should do this when you change the signal to "green".  You cannot set the new speed in advance.

However, if the train stops at a signal, the function shows 0, which does not give any clue about the current direction.

Therefore, the module calls the function `EEPGetSpeed` earlier when the train runs over the `enterBlock` contact. At that time we'll get a non-zero speed and the sign of that speed indicates the current direction. The module keeps that information until it is used when reversing the speed. 

Now, there is the next catch: what if you reload Lua or close EEP right after that event or later when the train stops at the signal? In this case all internal variables get lost and we have to store the information about the current direction either in an [EEP slot](https://www.eepforum.de/forum/thread/35086-9-5-speicher-funktionen/) or in a [tag text](https://www.eepforum.de/forum/thread/35099-9-18-tag-text-funktionen/).

We do not want to use slots as the user has to reserve the slot numbers by adding it to the trains table which is more complicated for the user and might interfere with other Lua code which already uses slots.  
_In the EEP versions 11-14 there is only the possibility to store data in slots. This is then also done in these EEP versions._

Unfortunately there does not exist tag texts for signals or trains. Tag texts exist only for structures (and there are none on our pure demo layouts) and rolling stocks.

Let's store the information about the speed when entering a block in the tag text of a rolling stock. But which one? A train has an engine and none or multiple wagons. Sometimes the engine is at the front, sometime at the end and rarely it's somewhere in the middle.

Luckily we can iterate over all rolling stocks of a train and identify the engine:

```
-- Get the wagon name of the engine of a train
local function getEngine( trainName )
  -- identify the first engine
  local count = EEPGetRollingstockItemsCount( trainName )
  for i = 0, count-1, 1 do
    local wagonName = EEPGetRollingstockItemName( trainName, i )
    local ok, gears = EEPRollingstockGetMotor( wagonName )
    if ok and gears > 0 then -- Is there an engine?
      return wagonName
    end
  end
  -- fallback
  local wagonName = EEPGetRollingstockItemName( trainName, 1 )
  return wagonName
end
```

(If a train has multiple engines we run into an issue: Which of these engines should carry the tag text? This is not implemented yet, but it would be easy to extend the code by choosing the engine which already carries a tax text.)

Now we have successfully identified a rolling stock where the module can store some data, but which data?
Should we store just the current direction (-1 / +1) or the current speed (a negative or positive number) or should we store a data record which allows us to store more data later (like `{ block=27, speed=-21.5 }`? Any of these options would work and we decided to go for the data record option to make later changes easier. For that we invented the functions `serialize` and `deserialize` which convert a Lua table into a string and vice versa.

Finally, the module can set the new speed:

```
local newSpeed = Train.targetSpeed * (Train.speed >= 0 and -1 or 1)
local ok = EEPSetTrainSpeed( Train.name, newSpeed )
```