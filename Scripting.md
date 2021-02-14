Much like MK404, Mini404 has a scripting interface for automating certain tasks and interacting with the hardware. 

Action support is currently limited, but will expand in the future as more capability is added. 

To view scripting options, add `-append scripthelp` to the QEMU commandline, e.g. 

`./qemu-system-buddy -machine prusabuddy -kernel mini_debug_noboot.bin -append scripthelp`

To run a script you've written, `use script=[file]` instead, for example:

`./qemu-system-buddy -machine prusabuddy -kernel mini_debug_noboot.bin -append script=myscript.txt`

# Current scripting options:
### ScriptHost::
 - `Log(string)                   ` - `Print the std::string to stdout`
 - `SetQuitOnTimeout(bool)        ` - `If 1, quits when a timeout occurs. Exit code will be non-zero.`
 - `SetTimeoutMs(int)             ` - `Sets a timeout for actions that wait for an event`
 - `WaitMs(int)                   ` - `Wait the specified number of milliseconds. (10 ms resolution)`
### buddy-input::
 - `Push()                        ` - `Presses the encoder`
 - `Twist(int)                    ` - `Twists the encoder up(1)/down(-1)`
### st7789v::
 - `Screenshot(string)            ` - `Takes a screenshot to the specified file.`