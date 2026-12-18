<img width="3981" height="1423" alt="image" src="https://github.com/user-attachments/assets/f8eb5af2-6760-4cdb-8aa2-1e15f5bb0c63" />

# Handwiring a TKL Keyboard to replace my old one!
Ive decided to upgrade my keyboard from an old membrane one to a full mechanical keyboard! Ive been looking for a tenkeyless (without number pad) keyboard and a small display that shows status e.g. if capslock is on. After not finding a cheap option on the market, I decided to build my own fully hand-wired with as much stuff I have already as possible. 
see project on macondo here   
(https://macondo.hackclub.com/projects/15845)

# Build demo
https://www.youtube.com/watch?v=LiMJzrDDUHU

# Features
Full ISO TKL Layout  
1 Rotary Encoders    
128x32 OLED Display  
No PCB needed!  

# How to use
3D print bottom plate, risers, and top plate, or case and top plate
Handwire all switches and microcontroller according to design
Install circuitpython and KMK on microcontroller by dragging .uf2 file when in boot mode   
Install the software (ball.bmp, boid.py, and main.py all in the root directory)

# Firmware Installation Instructions
Assuming you are using the CPico RP2040 as in the build, download this file  
https://circuitpython.org/board/raspberry_pi_pico/   
Then, drag the .uf2 into the microcontroller when it is in boot mode. After that install KMK from here  
https://github.com/KMKfw/kmk_firmware/archive/refs/heads/main.zip    
finally, drag in ball.bmp, boid.py, and main.py into the root directory of the microcontroller.        
See the KMK getting started guide here https://github.com/KMKfw/kmk_firmware/blob/main/docs/en/Getting_Started.md

# Firmware Build Instructions
Since this runs on KMK, there is no need to compile or build the firmware.    
Setup the device as per the README and it will work correctly 

# CAD files
This contains multiple CAD files
- 3D printed plate
<img width="1131" height="455" alt="image" src="https://github.com/user-attachments/assets/e1f4a529-25ad-452d-b5fa-7ffc1635cc43" />
- 3D printed case
<img width="1151" height="496" alt="image" src="https://github.com/user-attachments/assets/f5e56a0c-3a4f-48c7-945f-ec74512b98a1" />
- 3D printed keycaps
<img width="911" height="587" alt="image" src="https://github.com/user-attachments/assets/3fc43e3b-7065-4bca-a4b6-b3657e121c7f" />
- Milled aluminium case
<img width="1042" height="378" alt="image" src="https://github.com/user-attachments/assets/f7e5a087-a03c-495b-b086-75964b616e3f" />

# Pictures
Layout
<img width="1056" height="369" alt="image" src="https://github.com/user-attachments/assets/bcc3c162-742f-4156-b39f-75d61e9f7165" />
Wiring
<img width="1692" height="637" alt="image" src="https://github.com/user-attachments/assets/a19b30cd-15c1-456f-af40-1c6b465439a0" />
<img width="1195" height="763" alt="image" src="https://github.com/user-attachments/assets/2f6b740c-90a2-40d0-9fe6-739c4136f4c1" />
<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/877fa5eb-3456-4cfb-921b-36ab071c1e6c" />
<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/65e9f227-1b5a-4201-8c06-8c0cbe720c25" />
<img width="1132" height="569" alt="image" src="https://github.com/user-attachments/assets/247a890d-58ec-46a4-9e51-3ca8de007971" />
<img width="4000" height="1710" alt="image" src="https://github.com/user-attachments/assets/741156af-c8b6-41f4-aa72-70e499f08825" />
<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/9d3b998e-9be1-4774-8344-8141146dfded" />




# Bill of Materials
| Component | Quantity | Total Price (£) | Total Price (USD$) | Link |
|-----------|----------|-----------------|--------------------|------|
| CPico RP2040 | 1 | 6.50 | 8.46 | https://thepihut.com/products/cpico-rp2040?variant=54040618369409 |
| Gazzew Black Boba U4 | 9 | 58.50 | 76.13 | https://www.mechmods.co.uk/collections/keyboard-switches/products/gazzew-black-boba-u4?variant=43956181401823 |
| Durock V3 Stabilisers | 1 set | 15.00 | 19.52 | https://www.mechmods.co.uk/collections/keyboard-stabilisers/products/durock-screw-in-stabilisers-v3?variant=45984793821407 |
| 20-pin 0.1" Female Header (White, 5-pack) | 1 | 2.20 | 2.86 | https://thepihut.com/products/20-pin-0-1-female-header-white-5-pack?variant=19932895346750 |
| Short Plug Headers for Raspberry Pi Pico (2 × 20 Pin Male) | 1 | 1.00 | 1.30 | https://thepihut.com/products/short-plug-headers-for-raspberry-pi-pico-2-x-20-pin-male |
| TH Diode 1N4148TR | 85 | 2.55 | 3.32 | https://mechboards.co.uk/products/kit-components-and-parts?variant=55527711277436 |
| 128×32 I2C OLED Graphic Display | 1 | 4.00 | 5.21 | https://mechboards.co.uk/products/oled-screen?_pos=3&_sid=27145306e&_ss=r |
| 8mm M2 Screws | 24 | 0.72 | 0.94 | https://mechboards.co.uk/products/kit-components-and-parts?variant=55527712784764 |
| 12mm M2 Brass Standoff | 12 | 0.36 | 0.47 | https://mechboards.co.uk/products/kit-components-and-parts?variant=55527713014140 |
| PEC11-4215F-S24 Rotary Encoder | 1 | 4.40 | 5.73 | https://thepihut.com/products/rotary-encoder-extras |
| Solid Core Wire | 1 | 3.95 | 5.05 | https://www.ebay.co.uk/itm/195659526954?var=495530589026&_ul=GB&toolid=10001&customid=eb%3Ag%3Avms%3Aeb%3Ap%3A195659526954-495530589026%3B |
| Solder | 1 | 5.99 | 7.66 | https://www.halfords.com/motoring/tools/garage-equipment/fuses-electricals-fixings/halfords-cored-solder-15swg-lead-free-elec132-724726.html?cm_mmc=Google+PLA-_-Motoring%3ETools%3EGarage+Equipment%3EFuses+Electricals+Fixings-_-Motoring%3ETools%3EGarage+Equipment%3EFuses+Electricals+Fixings-_-724726 |
| 3D Printed Plate, Keycaps, Case | 120g | 1.7 | 2.17 | https://ramperipheralsltd.co.uk/product/filamentive-pla-1-75mm?variant=44020527104180&country=GB&currency=GBP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic | 
| Milled Aluminium Case* | 1 | - | - | - |
| TOTAL | - | 106.84 | 136.59 | - |




