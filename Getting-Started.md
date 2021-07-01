### Getting started:

0. If you plan to develop, grab the reference documentation - it will be invaluable for debugging the simulated STM platform:
Datasheet - with F407 specifics:
[dm00037051.pdf](https://github.com/vintagepc/MINI404/files/5647292/dm00037051.pdf)
General Reference manual for the Stm32Fxxx family describing the various registers and peripherals:
https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf

1. Clone the repository and install whatever your system needs to build QEMU. (If you build it but do not get a graphical window, ensure your system has the required GTK3/SDL2 development libraries installed, then re-run configure and rebuild)

**Note:** QEMU's build system will take care of its own submodules (you won't need all of them but you can `init` and  `update` them all if you wish). However, in some older branches the Prusa Mini subsection makes use of an additional repo that is not managed by meson/make. Ergo, it must be explicitly initialized before building. You'll know you missed this step if you get errors relating to `shmemq404`. In case you encounter problems, the module lives in `hw/arm/prusa/3rdParty/`. `git submodule update --init shmemq404` should do the trick.

then, 

`./configure --target-list=buddy-softmmu`

`make -j[# of threads]`

--> Do not run ninja directly. QEMU uses make to chain dependencies, so you will get build errors if you try.

Output will be found in `build/buddy-softmmu/qemu-system-buddy`

Note - You can run a .bin file built without the bootloader (`mini_debug_noboot.bin`) or a `.bbf` file. If using the latter, then a copy of the buddy board bootloader must be placed in the same directory and named `bootloader.bin`.
Attempting to run the raw ELF will not work as it is too large for the simulated memory. (We should fix this at some point so that debugging doesn't require you to keep track of pairs of ELF binaries and .bins)

Launch with `./qemu-system-buddy -machine prusabuddy -kernel [filename.[bin|bbf]]` 

- For convenience (v4.3.1):  [mini_release_noboot.bin.zip](https://help.prusa3d.com/wp-content/uploads/2021/03/mini_release_noboot.zip)

If using IPC mode and MK404, build the [pipe-frontend](https://github.com/vintagepc/MK404/tree/pipe-frontend) branch of MK404. Launch it with the `IPCPrinter` option. (`./MK404 IPCPrinter`)
~~It will create a `MK404.IPC` file in the same directory as the MK404 executable, and wait for QEMU to connect. 
Symlink this IPC file to the same directory as the QEMU binary (`qemu-system-buddy`), e.g. `ln -s /path/to/MK404.IPC /path/to/qemu/binary/dir/`~~
(Recent versions will use a shared memory queue instead of a named pipe, this symlink step is no longer required.)
Then launch the Qemu binary. It will detect the IPC link and use MK404 for simulation display of indicators and motor positions.

MK404 can continue running in the background across multiple quits and restarts of QEMU without issue, but if you close it or wish to stop using the IPC functionality, be sure to clean up the invalid symlink, as otherwise QEMU may hang during startup. 

## Useful options: 
`-d guest_errors` to print invalid accesses (e.g if you get "couldn't escalate to hard fault" errors)
`-d unimp` to print "unimplemented" logging. Very spammy but might reveal why something doesn't work right if you capture it and narrow down to the part you are interested in.

`-S -s` Starts the debugging listener for the guest OS and pauses execution so you can use a suitable (ARM) GDB etc (`target remote :1234`) to debug the running firmware. (use `[arm-gdb] [elf file]` to load the debug symbols.) If you have VS code with the "native debugging" extension, you can use this launch config with the Buddy firmware repository for debugging Mini firmware:
```
        {
            "type": "gdb",
            "request": "attach",
            "name": "Remote noboot QEMU",
            "executable": "${workspaceRoot}/build-vscode/firmware",
            "target": ":1234",
            "remote": true,
            "cwd": "${workspaceRoot}", 
            "gdbpath": "${workspaceRoot}/.dependencies/gcc-arm-none-eabi-7.3.1/bin/arm-none-eabi-gdb",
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
