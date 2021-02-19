Much like MK404, Mini404 has a scripting interface for automating certain tasks and interacting with the hardware. 

Action support is currently limited, but will expand in the future as more capability is added. 

To view scripting options, add `-append scripthelp` to the QEMU commandline, e.g. 

`./qemu-system-buddy -machine prusabuddy -kernel mini_debug_noboot.bin -append scripthelp`

To run a script you've written, use `script=[file]` instead, for example:

`./qemu-system-buddy -machine prusabuddy -kernel mini_debug_noboot.bin -append script=myscript.txt`

# Current scripting options:
### ScriptHost::
 - `Log(string)                   ` - `Print the std::string to stdout`
 - `SetQuitOnTimeout(bool)        ` - `If 1, quits when a timeout occurs. Exit code will be non-zero.`
 - `SetTimeoutMs(int)             ` - `Sets a timeout for actions that wait for an event`
 - `WaitMs(int)                   ` - `Wait the specified number of milliseconds. (10 ms resolution)`
### buddy-input::
 - `Push()                        ` - `Presses the encoder`
 - `Reset()                       ` - `Resets the printer`
 - `Twist(int)                    ` - `Twists the encoder up(1)/down(-1)`
### fan::
 - `Resume()                      ` - `Resumes a stalled fan.`
 - `Stall()                       ` - `Stalls the fan tachometer`
### fan1::
 - `Resume()                      ` - `Resumes a stalled fan.`
 - `Stall()                       ` - `Stalls the fan tachometer`
### heater::
 - `Open()                        ` - `Sets heater as open-circuit`
 - `Restore()                     ` - `Restores normal (non-open or runaway) state`
 - `Runaway()                     ` - `Sets heater as if in thermal runaway`
 - `SetTemp(float)                ` - `Sets the current temperature the heater uses to update the thermistor`
### heater1::
 - `Open()                        ` - `Sets heater as open-circuit`
 - `Restore()                     ` - `Restores normal (non-open or runaway) state`
 - `Runaway()                     ` - `Sets heater as if in thermal runaway`
 - `SetTemp(float)                ` - `Sets the current temperature the heater uses to update the thermistor`
### st7789v::
 - `Screenshot(string)            ` - `Takes a screenshot to the specified file.`
### thermistor::
 - `Disconnect()                  ` - `Disconnects the thermistor`
 - `Restore()                     ` - `Restores the thermistor to normal (unshorted, heater-operated) state`
 - `Set(float)                    ` - `Sets the temperature to a given value.`
 - `Short()                       ` - `Shorts the thermistor`
### thermistor1::
 - `Disconnect()                  ` - `Disconnects the thermistor`
 - `Restore()                     ` - `Restores the thermistor to normal (unshorted, heater-operated) state`
 - `Set(float)                    ` - `Sets the temperature to a given value.`
 - `Short()                       ` - `Shorts the thermistor`
### thermistor2::
 - `Disconnect()                  ` - `Disconnects the thermistor`
 - `Restore()                     ` - `Restores the thermistor to normal (unshorted, heater-operated) state`
 - `Set(float)                    ` - `Sets the temperature to a given value.`
 - `Short()                       ` - `Shorts the thermistor`
### thermistor3::
 - `Disconnect()                  ` - `Disconnects the thermistor`
 - `Restore()                     ` - `Restores the thermistor to normal (unshorted, heater-operated) state`
 - `Set(float)                    ` - `Sets the temperature to a given value.`
 - `Short()                       ` - `Shorts the thermistor`
### thermistor4::
 - `Disconnect()                  ` - `Disconnects the thermistor`
 - `Restore()                     ` - `Restores the thermistor to normal (unshorted, heater-operated) state`
 - `Set(float)                    ` - `Sets the temperature to a given value.`
 - `Short()                       ` - `Shorts the thermistor`