# GPD Pocket Linux kernel

## This is the kernel I use on my gpd pocket

I used a pocket that shipped as an Ubuntu pocket - GPD claim the firmware is different between with linux and windows pockets. YMMV.

It's based on Hans de Goede's pocket kernel at https://github.com/jwrdegoede/linux-sunxi

It supports suspend/hibernate, fast charging form USB-C to USB-A cables as well as native USB-C, and temperature controlled fan speeds. (And all the things Hans has already fixed like bluetooth, special keys, backlights and the baroque power management, &c.)

It contains some gross hacks.

The current patches ontop of Hans' kernel do:

1. patch config - Made a config with most of the core drivers monolithic as 700Mb
ramdisks are miserably slow to load, and introduce all sorts of dependency issues if the modules load in the wrong order becuase the ramdisk generator was lazy.
1. patch fix-interrupt-idiocy - The regmap irq interrupts aren't plumbed in properly, which breaks hotplugging cpus, which in turn breaks hibernate/S4.
1. patch fan-driver - GPD's always on when the system's on fan driver.
1. patch fan-with-coretemp - replace fan driver with one that modulates the speed based on the SoC temperature sensors
1. patch undo-dwusb-gadget - remove the USB slave support, as it breaks USB host support on my hardware
1. patch type-c-normal-port - support all the USB-C configurations the hardware can (haven't tried the two video modes yet), and allow fast charging from both A->C cables and native C cables.

needless to say this code may set fire to your goldfish, and cause your computer to die or burn down your house, so use with caution. 