# Taranis Bootloaders

Users are often confused by the various ways the Taranis radio can connect to computers via USB port. The terminology is also confusing since we are talking about two different bootloaders. This page is an attempt to clear things up.

## The OpenTX firmware 

The OpenTX radio firmware is usually down-loadable by the OpenTX Companion program and is distributed in a file form with a `.bin` extension. This file is made of two parts:
* The first part (32kB) is the OpenTX Bootloader.
* The second part is the OpenTX main radio firmware, which is placed right behind the first part. 

Which part of the radio firmware is invoked depends on the way the Taranis radio is powered on:
* Both horizontal trim switches held inwards while the radio is switched on - the OpenTX Bootloader is run.
* Any other switch/trim combination - the OpenTX main firmware is started, this is the normal mode.




The Taranis radio has three ways of connecting to computer by USB port, each gives different end result:

## 1. The factory installed STM32 DFU Bootloader

This mode is built in into the STM32 CPU that is in the radio. It is a part of the "silicon firmware" and can not be erased or damaged in any way. This is a good thing and means that Taranis radio can not be "bricked". This mode should always work regardless of what the user has done/flashed to the radio.

In this mode, with appropriate software, one can have a full control over the whole FLASH area of the Taranis radio. The FLASH is the non-volattile storage space where OpenTX firmware gets written. 

The OpenTX Companion (with appropriate driver) can use this mode and can read and write OpenTX firmware to the radio. In this mode the whole 

To get into this mode, **turn the Taranis radio off**. In some cases (bad previous firmware) the radio can not be powered of. It may appear powered of, but in fact it might still be on, because the power is ultimately controlled by the CPU inside the radio and not the mechanical switch. In such cases remove the battery from the radio. This insures that the radio is trully off.

Now, with the **radio powered off, plug in the USB cable** and connect it to the computer. The USB is providing all the power to the radio in this case. 

The radio should respond to computer and identify itself as:
```
Vendor ID =  "0x0483"
Product ID = "0xdf11" 
Description: "STM32  BOOTLOADER" 
```

How to use this mode depends on the operating system used on the computer:

### Windows

The device manager will recognize the new device and will try to install a new driver for it. The correct driver for this mode is **Zadig**. More details http://open-txu.org/home/undergraduate-courses/fund-of-opentx/using-zadig/

### Linux and MAC

The kernel should recognize the device by itself. You will see this in `dmesg`:
```
Aug 16 16:22:35 mambo kernel: [80267.747202] usb 2-1.8: New USB device found, idVendor=0483, idProduct=df11
Aug 16 16:22:35 mambo kernel: [80267.747206] usb 2-1.8: New USB device strings: Mfr=1, Product=2, SerialNumber=3
Aug 16 16:22:35 mambo kernel: [80267.747209] usb 2-1.8: Product: STM32  BOOTLOADER
Aug 16 16:22:35 mambo kernel: [80267.747211] usb 2-1.8: Manufacturer: STMicroelectronics
```

If you have your _udev_ rules set right (they should be if Companion is installed) the user will be able to access this new device with the program called **dfu-util**. 


## 2. The OpenTX Bootloader 

This is the Bootloader written by OpenTX team and is a part of OpenTX firmware. It lies at the begging of each firmware file and is only invoked by the special radio power on method. The name is perhaps too similar to the bootloader from case 1. and this often leads to user confusion.



