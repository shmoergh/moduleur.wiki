As a first step in the build process you'll need to order your PCBs. Both the UI and Core boards of each module has a `production` folder which contains the necessary files for ordering PCBs from JLCPCB. If you want to order your boards from another manufacturer you'll need to prepare the Gerber files, BOMs and position files specific to the manufacturer.

# UI boards

UI boards only have through hole (THT) components so the ordering process is pretty easy. The `production` folder in each module contains a zip file which has all the Gerber files that are needed for you to order the board from JLCPCB. [Here's a short video](https://youtu.be/DByv_oIAUYg) that shows how to order the THT-only UI boards.

# Core boards

Core boards have through-hole and surface mount components, which makes the ordering process a bit more complicated. Just like for UI boards, you can find all the files for ordering the PCB's with assembly service from JLCPCB in the production folder of each module:

```
Gerber files: [module-name].zip
BOM: bom.csv
CPL/positions file: positions.csv
```

To order core boards, follow the steps in [this video](https://youtu.be/69Sdn50Fk9Y).

## ⚠️ Core board notes

- BOM files for core boards may contain both SMD and THT components. THT components don't have to be placed by JLCPCB. 
- Part numbers in the BOMs might be outdated so make sure that all SMD components are actually on stock and if not, you selected a substitute component.
- Make sure to doublecheck the polarity of the electrolytic caps, diodes and ICs during the ordering process. You can use SPACE to rotate components on the JLCPCB interface.

# Through-hole components

TK