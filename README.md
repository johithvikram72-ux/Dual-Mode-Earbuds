# Dual-Mode Earbuds

Can a pair of wireless earbuds keep playing when the batteries run out? This project models a passive 3.5 mm audio path that lets the phone drive both speakers while the Bluetooth electronics are off.

**Project status** — All four switching states were tested in Falstad. A physical earbud prototype has yet to be built and tested.

[Open the circuit file](simulation/Earbud-Switching-Falstad.txt) · [Read the illustrated test guide (PDF)](docs/Earbud-Circuit-Guide.pdf)

## How it works

The model uses two test tones so the selected source is easy to identify on the oscilloscope. A 500 Hz signal represents the Bluetooth amplifier output. A 1 kHz signal represents the phone's headphone output.

- **S1 (battery)** selects either the simulated Bluetooth output or 0 V to represent a depleted battery.
- **S2 (cable)** routes each speaker to the wireless path when unplugged and to the phone when plugged in. The wired path bypasses S1, so it works with the battery off.

The left and right switches move together. The green lines below show the wired path with the battery off.

![Wired-mode circuit showing the phone driving the left and right speakers through the cable switch](docs/Earbud-Circuit.png)

## Run the simulation

1. Open [the Falstad circuit file](simulation/Earbud-Switching-Falstad.txt) and download the raw file.
2. In [Falstad Circuit Simulator](https://www.falstad.com/circuit/circuitjs.html), select **File → Open File** and choose the downloaded text file.
3. Start with the battery **On** and the cable **Out**. Click either switch under **Battery** to simulate depletion. Both output traces should go flat.
4. Click either switch under **Cable** to select **In**. Both traces should return at 1 kHz while the battery is still off.
5. Turn the battery back on, then unplug the simulated cable to restore the 500 Hz signal.

## Simulation results

| Battery | Cable | Selected path | Observed on both channels | Result |
| --- | --- | --- | --- | --- |
| On | Out | Wireless | 500 Hz, 94.1 mV peak | Pass |
| Off | Out | Inactive wireless output | 0 V | Pass |
| Off | In | Wired | 1 kHz, 94.1 mV peak | Pass |
| On | In | Wired | 1 kHz, 94.1 mV peak | Pass |

Each source has a peak voltage of 100 mV. The 2 Ω series resistance and 32 Ω speaker model form a voltage divider. The expected peak voltage across each speaker is `100 mV × 32 / (32 + 2) ≈ 94.1 mV`, consistent with the simulation.

## From circuit to prototype

The proposed cable has a 3.5 mm stereo plug at each end. The tip carries left audio, the ring carries right audio and the sleeve is the shared return. A socket and a wired split would be needed to reach both separate earbuds.

The simulation tests source selection with ideal switches and resistive loads. It does not model Bluetooth transmission, battery discharge, sound quality or connector fit. Before building hardware, verify the amplifier output type and design a switch that disconnects one source before connecting the other. A bridged amplifier requires isolation of both speaker leads. Its active outputs must stay separate from the cable ground.

## References

- [Analog Devices UG-1134, Figure 64 — stereo plug connections](https://www.analog.com/media/en/technical-documentation/user-guides/eval-adau1467z-ug-1134.pdf#page=23)
- [Same Sky — Understanding Audio Jack Switches and Schematics](https://www.sameskydevices.com/blog/understanding-audio-jack-switches-and-schematics)
- [Texas Instruments TPA0223 — bridge-tied speaker outputs](https://www.ti.com/lit/ds/symlink/tpa0223.pdf#page=14)
