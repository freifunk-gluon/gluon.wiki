# lua debugging via serial console
This is a very simple way to get a debug output of a lua-script on the serial console. You can use this for lua-scripts running shortly before device reboot. For example to debug things like the "Save & Reboot"-button in the config-modes wizard.

In this example the device of the serial-console was **/dev/ttyS0**.  
No additional packages are required. This should work out of the box.

```lua
-- open serial console to send messages
local wserial = io.open("/dev/ttyS0","w")

-- write messages (two dot for string concat)
wserial:write("DEBUG: this is my debug output"..aVariable.."\n")
-- send all queued messages (this is non-obligatory)
wserial:flush()

-- close serial connection
wserial:close()
```