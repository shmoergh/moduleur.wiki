There are a few steps to build the enclosure (once all parts are collected):

## 1. Prepare all plastic elements by adding threaded inserts

Add two M4 threaded inserts to each side of both of the 3D printed top and bottom blocks and add two M3 threaded inserts to the back of both of the 3D printed top and bottom blocks:
<img width="600" alt="Screenshot 2026-01-20 at 19 46 37" src="https://github.com/user-attachments/assets/62e6f63f-8e27-4806-9223-5d7e42376ac1" />

## 2. Assemble the bottom part with the PSU and assemble the top part

Add two M3 square nuts to both of the bottom corner fixtures (recommended to glue them in)
<img width="600" alt="Screenshot 2026-01-20 at 19 50 04" src="https://github.com/user-attachments/assets/24f12f23-4b8e-4b58-9eb9-7a3593783f42" />

Screw corner fixtures to top and bottom blocks (M3 screws into the M3 inserts)
<img width="600" alt="Screenshot 2026-01-20 at 19 54 12" src="https://github.com/user-attachments/assets/ba61d4b6-e767-45c3-9589-1351be3f5db4" />

Screw PSU to corner fixtures of bottom block (M3 screws into the square nuts)
<img width="600" alt="Screenshot 2026-01-20 at 19 57 55" src="https://github.com/user-attachments/assets/fc2230f9-ba0c-4b87-aa64-d65a21831a74" />

## 3. Form a bracket with the top and bottom parts and the FR4 side plates
Screw on the side plates with M4 screws
<img width="600" alt="Screenshot 2026-01-20 at 20 05 40" src="https://github.com/user-attachments/assets/7d509340-79f2-4676-a769-417342a2f7ac" />

Add the middle fixtures on the side plates and screw them on with M4 screws and M4 hex nuts
<img width="600" alt="Screenshot 2026-01-20 at 20 11 30" src="https://github.com/user-attachments/assets/8d6066c6-d760-4127-b014-37d39d2324a5" />

Insert 40mm spacers in the corner fixtures and insert 10mm spacers in the middle fixtures
<img width="600" alt="Screenshot 2026-01-20 at 20 14 19" src="https://github.com/user-attachments/assets/8a08ba45-e014-4942-988f-4891f37ec839" />

## 4. Add the front plate
Screw the front plate on the corner and middle fixtures with M3 screws (optionally with plastic washers)
<img width="600" alt="Screenshot 2026-01-20 at 20 20 14" src="https://github.com/user-attachments/assets/bb4245e2-5cd4-41c6-b34a-3e64ce3ec661" />

Turn the enclosure over and add one 40mm spacer in the middle and screw it in through the front plate with an M3 screw. Make sure to use a copper or aluminum spacer here for proper enclosure shielding.
<img width="600" alt="Screenshot 2026-01-20 at 20 24 37" src="https://github.com/user-attachments/assets/369f021e-0157-4e7c-b08b-574a48eb3292" />

## 5. Add all modules and connect them to the PSU

Add the modules (start with the BRAIN) and screw them each on the front plate with four M3 screws

## 6. (OPTIONAL) Connect the default patch board

If you want to use the Moduleur as a semi-modular synth, this is the time to connect the default patch board.

## 7. Ground the front and backplate
The Mixer, VCA and VCF components use scaled down voltages in their circuitry which makes them pick up environmental noise easily. We added a full-size ground layer in both the front and the backplate, which have to be connected to the system's GND (COMM) to shield noise.

Connect GND to the frontplate with a short, ~20 SWG wire (ideally with a ring terminal lug) from the bottom right screw terminal of the PSU to the bottom right screw terminal of the Brain module. 

![psugnd-1](https://github.com/user-attachments/assets/c9cf568a-012f-4fbc-ab81-e495a4c0eb66)

The front and the backplate are connected electrically through the 40mm spacer in the middle. Make sure to use _copper or aluminum spacer_  and that there's a short between the PSU GND and the spacer. 

![psu-gnd-conn](https://github.com/user-attachments/assets/188526b1-81db-4d1b-89bf-55ce9060fc38)

## 8. Screw on the bottom plate and its legs

- Add the missing two 10mm spacers in the middle fixtures
- Screw the bottom plate on the middle fixtures and the spacer in the very middle of the enclosure with M3 screws. Make sure that the "DESIGNED IN THE KULIPINTYÓ OF HUNGARY" text is _outside_.
- Screw on the four legs with their M3 screws in the four corners

# VOILÁ (vee-oh-LET/vjɔ-lɛt) - you're done!

![IMG_3619](https://github.com/user-attachments/assets/8776d404-0ad3-4cac-95fa-724c93049a77)

