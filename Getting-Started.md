![image](https://user-images.githubusercontent.com/53943260/99891906-f2513400-2c3c-11eb-91ea-07c4215e6581.png)

![image](https://user-images.githubusercontent.com/53943260/104327435-c58d0080-54b8-11eb-98fb-31ec1858682b.png)![image](https://user-images.githubusercontent.com/53943260/99891849-5fb09500-2c3c-11eb-833a-6b0b3b5e7545.png)![image](https://user-images.githubusercontent.com/53943260/99891866-7b1ba000-2c3c-11eb-804b-427196de95df.png)![image](https://user-images.githubusercontent.com/53943260/99891868-8242ae00-2c3c-11eb-91fd-7bab7657e3ee.png)![image](https://user-images.githubusercontent.com/53943260/101267602-70770580-3728-11eb-97f5-f6258eec8e11.png)![image](https://user-images.githubusercontent.com/53943260/101993374-12967080-3c88-11eb-915a-82a25005cbed.png)![image](https://user-images.githubusercontent.com/53943260/104094225-76975f00-525d-11eb-8bba-1d2388fc085d.png)



### Getting started:

Right. Now that you've probably picked your jaw up off the floor, let's get started:

0. Grab the reference documentation - it will be invaluable for debugging the simulated STM platform:
Datasheet - with F407 specifics:
[dm00037051.pdf](https://github.com/vintagepc/MINI404/files/5647292/dm00037051.pdf)
General Reference manual for the Stm32Fxxx family describing the various registers and peripherals:
https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf

1. Clone the repository and install whatever your system needs to build QEMU. (If you build it but do not get a graphical window, ensure your system has the required SDL2 development libraries installed, then re-run configure and rebuild)

then, 
`./configure --target-list=buddy-softmmu`
`./make -j[# of threads]`

Output will be found in `build/buddy-softmmu/qemu-system-buddy`

Note - You can run a .bin file built without the bootloader (`mini_debug_noboot.bin`) or a `.bbf` file. If using the latter, then a copy of the buddy board bootloader must be placed in the same directory and named `bootloader.bin`.
Attempting to run the raw ELF will not work as it is too large for the simulated memory. (We should fix this at some point so that debugging doesn't require you to keep track of pairs of ELF binaries and .bins)

Launch with `./qemu-system-buddy -machine prusabuddy -kernel [filename.[bin|bbf]]` 
For convenience:  [mini_debug_noboot.bin.zip](https://github.com/vintagepc/MINI404/files/5669193/mini_debug_noboot.bin.zip)

If using IPC mode and MK404, build the [pipe-frontend](https://github.com/vintagepc/MK404/tree/pipe-frontend) branch of MK404. Launch it with the `IPCPrinter` option. (`./MK404 IPCPrinter`)
~~It will create a `MK404.IPC` file in the same directory as the MK404 executable, and wait for QEMU to connect. 
Symlink this IPC file to the same directory as the QEMU binary (`qemu-system-buddy`), e.g. `ln -s /path/to/MK404.IPC /path/to/qemu/binary/dir/`~~
(Recent versions will use a shared memory queue instead of a named pipe, this symlink step is no longer required.)
Then launch the Qemu binary. It will detect the IPC link and use MK404 for simulation display of indicators and motor positions.

MK404 can continue running in the background across multiple quits and restarts of QEMU without issue, but if you close it or wish to stop using the IPC functionality, be sure to clean up the invalid symlink, as otherwise QEMU may hang during startup. 

## Useful options: 
`-d guest_errors` to print invalid accesses (e.g if you get "couldn't escalate to hard fault" errors)
`-d unimp` to print "unimplemented" logging. Very spammy but might reveal why something doesn't work right if you capture it and narrow down to the part you are interested in.

`-S -s` Starts the debugging listener for the guest OS and pauses execution so you can use GDB etc (`target remote :1234`) to debug the running firmware. (use `gdb [elf file]` to load the debug symbols.) If you have VS code with the "native debugging" extension, you can use this launch config with the Buddy firmware repository for debugging Mini firmware:
```
        {
            "type": "gdb",
            "request": "attach",
            "name": "Remote noboot QEMU",
            "executable": "${workspaceRoot}/build/products/mini_debug_noboot",
            "target": ":1234",
            "remote": true,
            "cwd": "${workspaceRoot}", 
            "gdbpath": "/usr/bin/gdb",
            "autorun": []
        },
```

Sources are in `hw/arm/prusa/` as a self contained folder for easy future migration of qemu versions. `

`CTRL+ALT+G` will release the keyboard/mouse from the Qemu window.
LMB and scroll wheel are the rotary encoder.

**NOTE: ** Do not hit breakpoints in QEMU with the cursor grabbed! You will be unable to release it as keypresses are not processed - and may need to kill your windowing system to regain use of the system.

Enter/keyboard up/down arrows will also move the encoder without grabbing the mouse

## Problems?
- If you do not see any graphical output whatsoever, make sure you have (at minimum) SDL development packages involved. This will net you a plain window as seen above. For a more advanced UI, also install GTK development packages. This will make it more convenient to manage some aspects of the virtual machine and consoles through menus and a tabbed interface. 
- If Mini404 starts, but you only get a black window instead of the mini firmware, double check the -kernel argument. Be sure you are using either the noboot variant, or a .bbf file (with bootloader.bin in the appropriate location)
- USB support requires libusb, make sure this is detected and enabled by the `./configure` step if you intend to use it to connect a drive image.
- librt is also required for the shared memory queue with MK404. I believe this is a standard development package, but you will get link errors if it is missing.
