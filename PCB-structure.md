# PCB structure

## Core and UI PCBs

Most modules are split into two physical PCBs:

### Core PCB
The Core PCB contains the actual circuit:
- audio path
- control voltages
- digital logic (if applicable)
- power conditioning and protection

The Core PCB defines how the module works electrically.

### UI PCB
The UI PCB contains the user interface components:
- potentiometers
- switches
- LEDs
- jacks

The UI PCB connects to the Core PCB and translates user interaction into electrical control signals.

This separation:
- keeps complex circuits compact and clean
- simplifies mechanical layout and panel design
- allows UI changes without redesigning the core circuit

Some simpler modules only use a Core PCB, while others use both a Core and a UI PCB.

## Default patch PCB

In addition to the individual modules, the Moduleur includes a **default patch PCB**.

The default patch PCB internally connects selected module inputs and outputs to form a usable signal path without any patch cables. This allows the Moduleur to function as a **pre-patched, semi-modular synthesizer** out of the box.

The default patch:
- provides a sensible starting configuration
- does not prevent external patching
- can be overridden or ignored entirely

With patch cables inserted, the system behaves like a fully modular synthesizer. Without them, it behaves like a pre-wired instrument.

## Board stack

Moduleur modules are built as a **stack of PCBs** mounted behind the front panel.

<img alt="CleanShot 2025-12-17 at 23 03 28@2x" src="https://github.com/user-attachments/assets/01536534-3e15-4987-9ca1-c3ee7dd50cfb" />

### UI PCB

Directly behind the front panel or the Eurorack panel sits the **UI PCB**.

- Holds all user-facing components (pots, buttons, LEDs, jacks)
- Is mechanically fixed to the front panel using spacers
- Connects electrically to the Core PCB via pin headers / pin sockets

The UI PCB does not implement the actual circuit logic — it acts as an interface layer between the user and the core electronics.

### Core PCB

Behind the UI PCB is the **Core PCB**.

- Contains the full analog or digital circuit of the module
- Hosts active components, power conditioning, and signal routing
- Connects upward to the UI PCB and downward to the default patch PCB

The Core PCB defines the electrical behavior of the module.

---

### Default patch PCB

At the back of the stack is the **default patch PCB**.

- Connected to the Core PCB using **long pin headers**
- Provides internal, hard-wired connections between module inputs and outputs
- Enables a pre-patched, playable signal path without patch cables

The default patch PCB can be omitted or ignored if the module is used in a fully modular configuration.

---

### Spacers and connections

The boards are held together using a combination of:
- M3 screws
- female/female and female/male spacers
- pin headers and pin sockets between boards

Spacer lengths are chosen to:
- keep consistent spacing between boards
- avoid mechanical stress on connectors
- ensure enough clearance for components on all PCBs

Electrical connections between the boards are made exclusively through the pin header/socket interfaces shown in the diagram.