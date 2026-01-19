## BOM

You can find all the parts for the Moduleur DIY enclosure in the [enclosure BOM](https://github.com/shmoergh/moduleur/blob/main/enclosure/enclosure-bom.csv).

## 1. Order FR4 panels

The front, back and side panels of the enclosure are basically empty PCBs with graphics on it, made of FR4 material. You need to order them from JLCPCB just like you would with any module's UI PCB — [here's how](https://github.com/shmoergh/moduleur/wiki/Ordering-PCBs#ui-boards). Make sure you order all sides:

- [Front panel](https://github.com/shmoergh/moduleur/tree/main/enclosure/fr4/01-front)
- [Back panel](https://github.com/shmoergh/moduleur/tree/main/enclosure/fr4/02-back)
- [Left side panel](https://github.com/shmoergh/moduleur/tree/main/enclosure/fr4/03-side-left)
- [Right side panel](https://github.com/shmoergh/moduleur/tree/main/enclosure/fr4/04-side-right)

### Using Bosch rails?

The enclosure has 10mm thick blocks at the top and the bottom sides. These blocks can either be 3D printed (see below), or alternatively you can use aluminum [Bosch rails](https://store.boschrexroth.com/en/hu/p/strut-profile-3842526817). Both allow you to attach accessories like handles or stands to the Moduleur, but using Bosch rails will give you more flexibility and it's also more sturdy. We realize that it's not that easy to get these rails so we designed a 3D printable version.

**👉 If you're using Bosch rails for the top and bottom blocks, make sure you order the Bosch compatible FR4 side panels from [this folder](https://github.com/shmoergh/moduleur/tree/main/enclosure/fr4/bosch-rail-sides) instead of regular ones.**

![IMG_3272](https://github.com/user-attachments/assets/ef5c9754-ab17-447a-a6f7-a1687663a4db)

## 2. Print 3D printed parts

The enclosure houses a few 3D printed parts which you need to either print yourself or get printed with a third party service. Here are the 3D printed parts:

<img src="https://github.com/user-attachments/assets/0f162a76-101b-40a3-899b-c2a554fdc86b" />

The top/bottom block is a single design with a Shmøergh logo on one side and holes for accessories on the other side. You can use either side on both the top or the bottom of the enclosure. **Print the top/bottom blocks only if you're _not_ using Bosch rails.**

<img src="https://github.com/user-attachments/assets/28602a20-f740-4f7f-a8f8-fcf0782d2fae" />

<img src="https://github.com/user-attachments/assets/fb90665e-02fa-4059-bdf1-b4f98d132d88" />

### Tips for 3D printing

- In your slicer software, orient the corner fixtures on your print bed as shown on the image above. The slanted side allows you to print the part using less support.
- For the top/bottom blocks, make sure to add 3-5mm brim and increase the print bed temperature to about 70°C to avoid warping

## 3. Order fasteners

The BOM contains the list of necessary fasteners and additional hardware you'll need to assemble the front and back plates and the sides. We tried to stick to very commonly available parts, probably the best is to get them from your local hardware store but you'll also find some links in the BOM for online ordering. 

**Note: if you plan to attach accessories to the top or bottom blocks, you'd need more M4 threaded inserts and M4 screws.**