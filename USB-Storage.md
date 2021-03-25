Using a USB drive with Mini404 currently requires a raw image of the drive to be taken. You can use `dd` or any other tool as you wish, or create an empty FAT32 image with MK404 and copy files to it using `mcopy`. If cloning a drive to an image, be sure to image only the partition (e.g. `/dev/sdcX` and not the full drive `/dev/sdc`)

To attach the drive to the system, pass the following command line arguments to `qemu-system-buddy`:
- `-drive if=none,id=usbstick,format=raw,file=[filename.img]` to tell QEMU you wish to use a file as a virtual disk
- `-device usb-storage,drive=usbstick` to instruct it to attach the named drive (`usbstick`) as a USB Mass Storage Controller.

:warning: QEMU does support passing through host USB devices, but this has NOT been tested/verfied with the Mini404 USB controller at this time - do not attempt it with a drive containing data you care about! :warning: 

:warning: There is a known bug that the boot will hang if you have a USB drive connected at startup and are using a bootloader/.bbf combo to run the firmware. I cannot fix this without access to the bootloader source code to debug what it is trying to do. 
- Workaround: Use a compiled mini_debug_noboot.bin instead to run without the bootloader.

:x: Do not attach devices other than USB storage, including virtual hubs. The Mini firmware does not like that, and we've had to prevent QEMU automatically adding a hub as part of the mainline chainges for this project!

If you get this error:
`qemu-system-buddy: -device usb-storage,drive=usbstick: 'usb-storage' is not a valid device model name`
it just means you need to rerun the `configure` build tool with the `--enable-libusb` argument. 