As a first step in the build process you'll need to order your PCBs. Both the UI and Core boards of each module have a `production` folder which contains the necessary files for ordering PCBs from JLCPCB. If you want to order your boards from another manufacturer you'll need to prepare the Gerber files, BOMs and position files specific to the manufacturer.

<br>

# UI boards

UI boards only have through hole (THT) components so the ordering process is pretty easy. The `production` folder in each module contains a zip file which has all the Gerber files that are needed for you to order the board from JLCPCB. [Here's a short video](https://youtu.be/DByv_oIAUYg) that shows how to order the THT-only UI boards.

<br>

# Core boards

Core boards have through-hole and surface mount components, which makes the ordering process a bit more complicated. Just like for UI boards, you can find all the files for ordering the PCB's with assembly service from JLCPCB in the production folder of each module:

```
Gerber files: [module-name].zip
BOM: bom.csv
CPL/positions file: positions.csv
```

To order core boards, follow the steps in [this video](https://youtu.be/69Sdn50Fk9Y).

### ⚠️ WATCH OUT

> BOM files for core boards may contain both SMD and THT components. THT components don't have to be placed by JLCPCB. 

> Part numbers in the BOMs might be outdated so make sure that all SMD components are actually on stock and if not, you selected a substitute component.

> Make sure to doublecheck the polarity of the electrolytic caps, diodes and ICs during the ordering process. You can use SPACE to rotate components on the JLCPCB interface.

<br>

# Through-hole components

Both Core and UI boards have through-hole components that you'll need to obtain. We tried to design the Moduleur using only common components that are easy to get or substitute if they go out of stock. 

For the through-hole components you'll find a `[module-name]-full-bom.csv` file in the individual board folders (e.g. the VCF UI board's full BOM file is [here](https://github.com/shmoergh/moduleur/blob/main/modules/04-vcf/electronics/ui/vcf-ui-full-bom.csv)) — this file contains a vendor and a product number + URL for each component. The vendor is usually Mouser but of course you can get your components from other vendors like Digikey or Tayda.

### ⚠️ WATCH OUT

> The full BOM files contain both the SMD _and_ the through-hole components. If you use JLCPCB to assemble the SMD components, obviously you need to only order through-hole components.

## Pots

We mostly use 25mm tall Bournes `PTV09-A` type of pots on the Moduleur, but anything else with the same footprint will work. Also, you can use 20mm tall pots, we just went with the 25mm because they look better 😎 

## Pot caps

We use [Thonk Tall Trimmer Tops](https://www.thonk.co.uk/shop/tall-trimmer-toppers/) for most pots. They work on flat/D-shaft and knurled pots as well.