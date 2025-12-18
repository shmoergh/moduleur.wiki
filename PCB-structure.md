Here's the high level PCB structure of the Moduleur:

- Each module is built up of two PCBs: a Core and a UI board that connect through pin headers and sockets
- There's a power supply unit (PSU) board that supplies +/-12V to the modules
- There's an optional passive board called "Default patch", which pre-patches modules inside the synth — essentially making the Moduleur semi-modular

<br>

# Power

There are two PSU (power supply unit) PCB designs available in the design files. Both boards use the same base design, the difference is in the number of connector and the pi

### [PSU for the Moduleur enclosure](https://github.com/shmoergh/moduleur/tree/main/modules/01-psu/electronics/moduleur-enclosure)

A special PSU board with 4 power connectors, designed for the Moduleur enclosure. Uses right angle 16 pin headers that welcomes Eurorack cables. To power the 8 modules of the Moduleur you'll need Eurorack cables with an extra floating pin socket on each cable. You can easily make these cables, [here's how](https://github.com/shmoergh/moduleur/wiki/Powering-modules).

<img src="https://github.com/user-attachments/assets/80331aac-a125-4886-a221-7db87a854dea" />

<img src="https://github.com/user-attachments/assets/7833cc7a-7746-43af-9754-bb1a5e535b79" />


### [Eurorack PSU board](https://github.com/shmoergh/moduleur/tree/main/modules/01-psu/electronics/eurorack-8-out)

Use this if you plan to use the modules in your own case.

<img src="https://github.com/user-attachments/assets/ac6f63bd-7556-4eb8-8a26-76de8519ffaf" />

<br><br>

# Modules

Each module are split into two physical PCBs:

1. A Core PCB
2. And a UI PCB

## Core PCB
The Core PCB contains the core functions of a module:
- audio path
- control voltages
- digital logic (if applicable)
- power conditioning and protection

The Core PCB defines how the module works electrically.

## UI PCB
The UI PCB contains the user interface components:
- potentiometers
- buttons
- LEDs
- jacks

The UI PCB connects to the Core PCB and translates user interaction into electrical control signals.

This separation:
- keeps complex circuits compact and clean
- simplifies mechanical layout and panel design
- allows UI changes without redesigning the core circuit

The two boards connect to each other through pin headers and sockets, and using spacers and screws.

<img src="https://github.com/user-attachments/assets/ac5b8f98-b945-49f7-9a24-d2fe2f9e5d63" />

![526785602-45fe7d65-75ba-4da5-8974-eae64c340a32-2](https://github.com/user-attachments/assets/e647bd37-4a76-4fab-a4d0-9a95ab173c67)

Some simpler modules only use a Core PCB, while others use both a Core and a UI PCB.

<br>

# Default patch

In addition to the individual modules, the Moduleur includes a **default patch PCB**.

The default patch PCB internally connects selected module inputs and outputs to form a usable signal path without any patch cables. This allows the Moduleur to function as a **pre-patched, semi-modular synthesizer** out of the box.

The default patch:
- provides a sensible starting configuration
- does not prevent external patching
- can be overridden or ignored entirely

## Default patch signal flow

<img src="https://github.com/user-attachments/assets/f17212bf-a2a2-42c0-a767-3337ec9d6ac0" />

<img src="https://github.com/user-attachments/assets/055741c4-10dd-4201-844a-cecb6a2728db" />


## Breaking the default connections

Inserting a patch cable in any of the jacks breaks the default connection which makes the system behave like a fully modular synthesizer. Without them, it behaves like a pre-wired instrument.

<br>

# Complete PCB stack

Here's the physical board stack setup:

<img src="https://github.com/user-attachments/assets/ea78cb59-b2bc-46df-b434-d8d516304d8c" />

- The **UI board** is mechanically connected to the Moduleur frontplate or a Eurorack panel via **M3x10mm threaded spacers and M3 screws**
- The **Core board** is electrically connected to the **UI board** via pin headers and sockets. It doesn't matter if you use headers on the Core board and sockets on the UI board or vice-versa.
- The **Core board** is mechanically connected to the **UI board** via **M3x12mm threaded spacers and M3 screws**
- The **Default patch** board is electrically connected to the **UI board** through **long pin headers** (on the default patch board) and regular pin sockets (on the UI board).

The default patch PCB can be omitted or ignored if the module is used in a fully modular configuration.

Make sure to mix and match male/male and female/male spacers.

Electrical connections between the boards are made exclusively through the pin header/socket interfaces shown in the diagram.