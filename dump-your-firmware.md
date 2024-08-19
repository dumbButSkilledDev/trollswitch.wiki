# (VERY WIP, UNTESTED) (THIS DOSE NOT WORK, IT USES EXTERNAL FLASH =( )
# I AM NOT RESPONSABLE IF YOUR BREAK OR BRICK YOUR DEVICE WITH THIS METHOD! ONLY ATTEMPT THIS IF YOU GOT TWEESERS!
## FOR V1 SWITCH ONLY!
# migdumper instructions (huh, dumping the fw of a dumper)
## step 1
remove the shell of the migdumper
## step 2
ground gpio 0
## step 3
plug it in while your grounding it
## step 4 (the extreamly untested, uknown, dose it even work? idk, it should... if not ill change to usb-cdc method)
go into device manager, then unplug your device (lol) (KEEP GPIO 0 GROUNDED)!<br>
plug it back in (KEEP GPIO 0 GROUNDED), and take note of what serial device just connected. (lets say theres com3, when you unplug the dumper, it may not disapear. this means its not the migswitch, then you plug it in and note that something like com9 connected.), you may unground now. if nothing appears, open a github issue.
## step 5
download esptool.py<br>
run this: (ESPTOOL) flash_id<br>
if it dosent report a serial port, open a github issue.<br>
run this: (ESPTOOL) -p (PORT I TOLD YOU TO WRITE DOWN) -b 460800 read_flash 0 0x200000 fw-dump-migswitch-esp32.bin<br>
## step 6
PROFIT!!! (not actually, you dont make profit)<br>
# migswitch cart
## COMING SOON
