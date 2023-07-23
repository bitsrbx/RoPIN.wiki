You can use RoPIN's API to add client identity verification to your experience.

To get started, create a Server Script that will handle requests from RoPIN:

```lua
local replicatedStorage = game:GetService("ReplicatedStorage")
local roPIN = require(replicatedStorage:WaitForChild("RoPIN"))

local createEvent, verifyEvent = roPIN.init()

createEvent.OnServerInvoke = function(player, pin)
    return roPIN.create(player, pin, function()
	print("PIN successfully created! This is a callback function.")
    end)
end

verifyEvent.OnServerInvoke = function(player, pin)
    return roPIN.verify(player, pin, function()
	print("PIN was verified. This is a callback function.")
    end)
end
```

First, require the RoPIN module. Then, get the create and verify events by using `RoPIN.init()`. Then you can connect these events to the respective handlers. We can include callback functions which will be asynchronously called if creation or verification is successful.

For our client, we can create a verification GUI quite easily. Simply use TextBoxes to allow users to input PIN codes. When you're ready to connect your client integration to the server, invoke the events like this:

```lua
local eventsFolder = game.ReplicatedStorage:WaitForChild("RoPINEvents")
local verifyEvent = eventsFolder:WaitForChild("Verify")
local createEvent = eventsFolder:WaitForChild("Create")

local success, err = createEvent:InvokeServer(PIN)
```