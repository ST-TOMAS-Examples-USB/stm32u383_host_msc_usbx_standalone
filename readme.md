# U383 nucleo exmple of USBX host msc class


Device need to have 48MHz clock not present on nucleo. 

Is needed tonnect two jumpers on JP3
STLK and USB_USER 
STLK is there to power the board.
USB_USER is there to power the host port because on board is no dedicated usb LDO. 

Add missing file
`ux_host_class_storage_media_lock.c`