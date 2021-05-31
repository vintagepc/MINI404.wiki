Welcome to the MINI404 wiki! This is where I will try to keep documentation for the intricacies of using the simulator. If something seems out of date or is not working, please feel free to open an issue and I'll do my best to address it for you. 

Be sure to check out [Getting Started](/vintagepc/MINI404/wiki/Getting-Started) if you are looking for info on how to compile or contribute. 

## Known odd behaviour quirks:
- Debug builds may trigger watchdog resets during fast filament loads. 
- Hot-plugging USB causes a freeze-up 

## This is a list of features and functionality present in MINI404. 

Note that "works" means the part is functional for the current needs of the simulation, not that it is fully implemented in all aspects or behaviours. 

### Hardware Simulation Features
Name|Description|Status 
----|-----------|------
Bootloader/.bbf| Used to load stock images | :heavy_check_mark: Works
CDC (USB) | Serial USB control | :heavy_multiplication_x: :memo:  Not working/in progress (#29). Use a workaround to re-route serial to UART 1 and then use the serial VC. 
EEPROM/flash | persistent storage|  :heavy_check_mark: Works (`-pflash`, `-mtdblock`, see [Flash Storage Persistence](/vintagepc/MINI404/wiki/Flash-Storage-Persistence))
Ethernet | LAN connectivity | :heavy_check_mark: Appears to work, see [Ethernet](/vintagepc/MINI404/wiki/Ethernet)
Fan| Simulated fan component |:heavy_check_mark: Works - with tachometer feedback
Heater| Simulated heater cartridge | :heavy_check_mark: Works, feeds back temperature to thermistors.
IRSensor| IR-based MKxS sensor | :heavy_check_mark: Works.
MINDA| Z-endstop sensor |:warning: Not implemented - currently using Z min "stallguard" as MINDA input.
Print[er] Visualization |Viewing motion/print| :heavy_check_mark: Works - see [Advanced Visuals](/vintagepc/MINI404/wiki/Advanced-Visuals)
RotaryEncoder| Input knob | :heavy_check_mark: Works
st25dv64k| I2C EEPROM chip | :heavy_check_mark: Works 
st7789v | SPI Display driver | :heavy_check_mark: Works 
Thermistor| Assorted temperature inputs | :heavy_check_mark: Works 
TMC2209| Stepper driver | :heavy_check_mark: Works :warning: Not all registers/features implemented, many are transparent to the simulator.
w25q64jv| SPI flash chip | :heavy_check_mark: Works 
USB | Flash drive for gcode input | :heavy_check_mark: Works 

### Selected screenshots

![image](https://user-images.githubusercontent.com/53943260/99891906-f2513400-2c3c-11eb-91ea-07c4215e6581.png)

![image](https://user-images.githubusercontent.com/53943260/104327435-c58d0080-54b8-11eb-98fb-31ec1858682b.png)![image](https://user-images.githubusercontent.com/53943260/99891849-5fb09500-2c3c-11eb-833a-6b0b3b5e7545.png)![image](https://user-images.githubusercontent.com/53943260/99891866-7b1ba000-2c3c-11eb-804b-427196de95df.png)![image](https://user-images.githubusercontent.com/53943260/99891868-8242ae00-2c3c-11eb-91fd-7bab7657e3ee.png)![image](https://user-images.githubusercontent.com/53943260/101267602-70770580-3728-11eb-97f5-f6258eec8e11.png)![image](https://user-images.githubusercontent.com/53943260/101993374-12967080-3c88-11eb-915a-82a25005cbed.png)![image](https://user-images.githubusercontent.com/53943260/104094225-76975f00-525d-11eb-8bba-1d2388fc085d.png)

**Line extrusion mode**

![image](https://raw.githubusercontent.com/wiki/vintagepc/MINI404/images/Line.png)

**Quad extrusion mode**

![image](https://raw.githubusercontent.com/wiki/vintagepc/MINI404/images/Quad.png)

**2D Dashboard**

![image](https://raw.githubusercontent.com/wiki/vintagepc/MINI404/images/Dashboard.png)

**Full 3D mode**

![image](https://raw.githubusercontent.com/wiki/vintagepc/MINI404/images/3D_model.png)
