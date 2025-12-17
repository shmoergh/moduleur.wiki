## 🚧 The WIKI is under construction.

---

# About the Shmøergh Moduleur

The Shmøergh Moduleur is fully analog, DIY-friendly modular synthesizer system based on the circuit blocks of the original [Shmøergh Hog](https://www.shmoergh.com/hog/). The instrument is built from discrete modules — oscillators, filters, VCAs, utilities, and a digital “Brain” module — that can be used in a pre-patched configuration or integrated into any Eurorack system.

The project is designed for builders who want a hackable analog instrument. All circuits, PCBs, firmware, and mechanical designs are published in this repository, including schematics, Gerbers, BOMs, and panel files.

The synth consists of 6 distinct modules (8 modules altogether):

- VCO with triangle, saw, square, sub and noise (2x)
- A mixer with sidechain compressor
- A diode-ladder filter
- A combined ADSR envelope generator and VCA (2x)
- Utils module containing an analog bit crusher, an LFO with square and triangle output and an output interface module with overdrive and headphones output
- An universal digital module called Brain based on a Raspberry Pi Pico or Pico 2

The Moduleur follows standard Eurorack power and signal conventions (±12 V rails with reverse polarity protection, 10-pin power, 1 V/oct VCO tracking). Wherever possible, the designs prioritize robustness, availability of components, and clarity of signal flow over novelty. Simulation files and test notes are included for understanding or extending the circuits.

**👉 Note that the system is under active development, and module designs may change between revisions.**

# Build sequence

Each module is isolated and documented separately so it can be assembled, modified, or reused independently. There are however common build steps throughout the build which we explain and detail in this build guide. So we highly recommend the following build sequence:

1. **Read this guide thoroughly** to understand the high level design choices and the common build steps for all modules
2. Build and test each module individually. Each module has a dedicated README file. Make sure to read it so you'll know all the specific instructions for the given module.
3. Build the enclosure or use the modules in your Eurorack setup

# Issues, contribution & disclaimer

Please read the main repo README for contribution guidelines, license info and disclaimer.