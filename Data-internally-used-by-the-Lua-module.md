### Table TrainTab

In addition to the components **`name`**, **`signal`** and **`allowed`** we see following components in this table:

**`block`**  
Current block where the train is (or nil)

**`path`**  
Current remaining path on which the train is traveling (or nil). When a train gets a new path, it’s copied into this component. Whenever a train reaches a next block on its current path this block gets removed. 

**`targetSpeed, speed`**  
The target speed gets copied from the trains table provided by the user. The current speed, a negative or positive number, is stored whenever the train enters a block. Both values are used together to calculate the new target speed for trains which reverse their direction at a block signal. 

**`visits`**  This field counts the blocks which a train has visited. It has a statistical purpose only.

### Table `pathTab`

This table contains the expanded paths which are available for routing.

**`visits`**  
This field counts the trains which have used this path. It has a statistical purpose only.

### Table `routeTab`

This table contains the turnout settings for the path between two adjacent blocks.

**`visits`**  
This field counts the trains which have used this route. It has a statistical purpose only.

### Table `BlockTab`

In addition to the components **`signal`** and **`twoWayBlock`** we see following components in this table:

**`reserved`**  
This component holds nil if a block is free. If a block is reserved, it holds the train that reserves it. These blocks are not available for new routes.   
If a train reserves a route, it not only reserves the via blocks (if there are any) and the destination block, it also reserves the turnouts between the blocks to prevent other trains from using them. When a train arrives at the next block of its route, the block and the turnouts behind the train that were reserved for this route are released.

**`occupied / occupiedOld`**  
These components are used to catch events for arriving trains in blocks.

**`request`**  
When a train is ready to start a new route it is registered here.

**`stoptimer`**  
Stop times, per train per block, are specified in the allowed table. Upon arrival stoptimer is initialized with 5x the defined stop time (because Lua cycles 5x per second) and the stop timers are decremented each cycle. When stoptimer reaches 0, the stop time for this train in this block has run out and the train becomes available for a new route.

**`visits`**  
This field counts the trains which have visited the block. It has a statistical purpose only.

### Table `availablePath`

This table is cleared every Lua cycle and then built up again. It holds the 'available routes for all the trains that requested new routes. Lua randomly selects one route from the list.  
That train will be the only one allowed to start a new route during this Lua cycle. Lua will now reserve the via blocks (if there are any) and the destination block and the turnouts of this route. This could mean that other routes that were available this same cycle may now not be available anymore, which is why the table is cleared and recalculated every Lua cycle.
