# crumbs...

**Build logic, leave a trail.**

A breadboard simulator that looks like a breadboard. Wire logic gates, 74-series chips, and whole modules on a virtual bench — then watch it run.

**[Try it live](https://jpidge.github.io/crumbs/)**

## What it is

crumbs... is a browser-based digital logic sandbox styled after a real solderless breadboard: tie points in strips of five, power rails, a centre channel, and jumper wires you route yourself. It simulates logic — 0, 1, X (conflict/unknown), and Z (tri-state) — and nothing else. There are no voltages here. Power is binary: a board is powered, or it's dark.

Two ways to build:

- **Bench mode** — bench-true. Boards sit side by side on a virtual bench; add more boards, move and rotate them, and connect them with jumper wires hole to hole. Power is honest: the charger feeds the first board, and the next board stays dark until you run rail-to-rail wires yourself. One wire per tie point, no wires draped over components.
- **Sandbox mode** — logical building on an infinite tie-point grid, with wire splicing (junction dots mark joins; crossings join nothing) and tunnels (same name, same net).

## Features

- **Parts:** switches, push buttons, tie-cap constants, clocks, Light-Emitting Diodes (LEDs), 7-segment and hex displays, Dual In-line Package (DIP) switch banks, bus merger/splitters, and power sources you place and wire yourself.
- **Gates:** AND, OR, NOT, NAND, NOR, XOR, XNOR — input count is an option on the gate, not a separate part. Basic gates are sealed primitives with truth tables; your own subcircuits stay open and editable.
- **74-series chips** with true pinouts: 74LS00/02/04/08/11/32/74/86, 74LS161 counter, 74LS173 register, 74LS189 Random Access Memory (RAM), 74LS245 bus transceiver, 74LS283 adder, 74LS47/48 decoders, and a 28C16 Electrically Erasable Programmable Read-Only Memory (EEPROM) with a hex editor. Tri-state outputs and bus fights are simulated and flagged.
- **Subcircuits:** define your own from a truth table (don't-cares included) or from a circuit; place them as chips or lay them out as boards. Circuit recognition names what you built — adders, multiplexers, latches — and calls out one-row-off near misses.
- **Templates:** from lighting an LED to a full 8-bit Arithmetic Logic Unit (ALU) and a complete Simple As Possible 1 (SAP-1) computer — 27 chips, running LDA/ADD/OUT/HLT to 042, steppable beat by beat.
- **Lessons:** guided builds with live checks and predict-then-step questions.
- **Origins:** short stories from the bench — Eccles–Jordan, Shannon, Zuse, Turing — each with a buildable board.
- **Challenges:** best-build races scored on chips, wires, and time, with a three-initials leaderboard. BEN holds par.
- **Expert mode:** a finite parts bin, points, a shop, and parts that fry for real — reversed power, a dollar-store 9V feeding 74-series chips, outputs shorted to a rail. Cruelties optional.
- **Saving and sharing:** autosave in the browser, share links that carry the whole bench in the URL, and JSON export/import.

## Design rules

- Never hide wires. What you see is what you'd wire on the bench.
- Bench truth governs: floating Transistor-Transistor Logic (TTL) inputs read high, clears float active, tri-state means disconnected.
- Honest footnotes: where the model differs from hardware, the About page says so.

## Running it

It's one static page. Open `index.html` in a browser, or serve the folder with any static host. No build step, no dependencies to install.

## Status

Actively developed. The simulator core is free; lessons, library, and cloud features are the planned premium layer.
