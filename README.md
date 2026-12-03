# flipsuit-NFC-lab
Investigating how to illuminate a Samsung Flipsuit LED Card independently using a Raspberry Pi and NFC technology.

## Stage 1 - Raspberry Pi Setup
finished stage 1 in 29/Nov/26 

successfully install the OS lite on raspstrawberry zero 2w

and create nomal user , established SSH connection ![Raspberry Pi Setup](IMG_4937.HEIC)

solder the male pin <img width="821" height="1084" alt="image" src="https://github.com/user-attachments/assets/2fae85bc-b175-43b0-8b39-551b3397d5e2" />

##stage 2 -- connect pn532

<img width="1076" height="827" alt="image" src="https://github.com/user-attachments/assets/13b3fae3-11cf-46e6-bf5d-189b2ff3e852" />

<img width="1447" height="1081" alt="image" src="https://github.com/user-attachments/assets/a59eefd7-3cd2-4444-ab05-4bd5480f5d53" />

## Warning ##

in pi's GPIO 8 (CE0 --chip enabled 0)and GPIO 7 (CE1 --chip enabled 1)

these two pins is two interface in SPI protocal which is used to SS(chip select) 
but in adafruit python lib , it mimic this two pins to GPIO5, discrbed  the General‑purpose I/O, the reason adafruit change the CE0 and CE1 is these two pins in linux kernal that cant program it , so you cant choose which time you can comminicate with the SPI device , so ada change it to make things flexiably

or more simply explain is "it wants to decide precisely when the PN532 is selected and deselected, rather than relying on Linux's automatic SPI chip selection"

communicate perfectly!!!<img width="279" height="39" alt="image" src="https://github.com/user-attachments/assets/125127c5-b35b-47bf-b57f-ef64aa633470" />



 Instance failure not represent all fail , it will illuminate some day
✅ Built a working NFC reader from scratch.



✅ Established SPI communication.



✅ Successfully read an NFC card wirelessly.



❌ Samsung Flipsuit Card illumination remains unsolved.

