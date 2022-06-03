## Defining allowed blocks

* You can define fractions of seconds.
* You can use the values 'nil' and 'false' for not allowed blocks.
* You can use the 'true' for allowed drive-trought blocks (valid as of version 2.2.0).

These are valid definitions:

```
local cargo = {
    [1] = 0,        -- Block is not allowed
    [2] = 1,        -- Block is allowed, the train will stay at least for 1 second in the block
    [3] = 20,       -- Block is allowed, the train will stay at least for 20 seconds in the block

    [4] = false,    -- Block is not allowed
    [5] = nil,      -- Block is not allowed, this is identical to not defining a value for this block

    [6] = true,     -- Drive-throught block (valid as of version 2.2.0)
    [7] = .1,       -- Drive-throught block
    [8] = 15.5,     -- Stay for at least 15.5 seconds in block
} 
```

