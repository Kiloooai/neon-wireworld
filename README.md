# ⚡ Neon Wireworld

*Wireworld is a cellular automaton that simulates electronic circuits. Draw wires, place electron heads and tails, watch signals propagate. Build logic gates, oscillators, even computers. Interactive circuit creation with neon glow.*

---

## What is this?

Wireworld is a cellular automaton introduced by Brian Silverman. Each cell can be:
- **Empty** (black)
- **Wire** (dark gray conductor)
- **Electron head** (bright cyan glow)
- **Electron tail** (magenta, fading)

The rules are simple:
1. Electron head becomes electron tail
2. Electron tail becomes wire
3. Wire becomes electron head if exactly 1 or 2 of its 8 neighbors are electron heads

Despite the simplicity, Wireworld is Turing-complete — you can build AND/OR/NOT gates, memory cells, clocks, and full computers. This interactive version lets you draw circuits freehand and run the simulation in real time with neon aesthetics.

---

## Features

- **4-state cellular automaton** on a toroidal grid (wrap-around edges)
- **Interactive drawing** — select tool: wire, electron head, electron tail, erase; draw with click/drag
- **Adjustable brush size** (1–5 cells) for thicker wires
- **Simulation speed** control (1–60 steps per frame)
- **Step** button — advance one generation manually
- **Run/Pause** toggle
- **Clear** — wipe the grid
- **Random** — populate grid randomly with wires and occasional electrons
- **Neon glow** rendering: electron heads glow cyan with shadow; tails magenta; wires dim gray
- **Stats:** generation counter, FPS
- **Single HTML file** — no dependencies

---

## How to Use

1. Open `index.html`
2. The grid starts empty. Select a tool from the top-left palette:
   - **Wire** — draw conductive paths (dark gray)
   - **Electron Head** — place a signal source (bright cyan)
   - **Electron Tail** — place the trailing state (magenta)
   - **Erase** — clear cells
3. **Click or drag** on the canvas to paint. Use a larger brush for thicker wires.
4. Press **Step** to advance one generation, or **Run** to start continuous simulation. Adjust speed slider to control steps per frame.
5. Build circuits: create a closed loop of wire with a head somewhere; the head will move around the loop, leaving tails behind, creating an oscillator. Cross two wires to create an intersection; use the rules to construct logic gates.
6. **Clear** wipes everything; **Random** scatters wires and electrons (fun to watch chaotic evolution)
7. Watch the generation counter climb.

---

## Technical Details

- **Grid:** 2D array of `Uint8Array` with toroidal wrapping (edges connect). Cell size 8 px (adjustable by scaling factor in code).
- **Update function:** For each cell, count electron head neighbors in 8-connected Moore neighborhood. Apply Wireworld transition rules. No extra memory; uses double buffering via copying to new array each step.
- **Rendering:** Canvas 2D. Each cell drawn as a rectangle:
  - Wire: `#444` (no glow)
  - Head: `#0ff` with `shadowBlur` for neon
  - Tail: `#f0f` with glow
- **Performance:** For a grid ~200×150 cells, each step processes 30k cells. With 60 steps/frame max, it's okay on modern browsers. Lower speed for larger grids.

---

## The Real Story

Wireworld is one of those elegant cellular automata that bridges simple rules and profound complexity. It's literally a digital electronics simulator at the cellular level. You can build a full computational system from these four states. People have constructed entire CPUs, game of life simulators, and even self-replicating patterns. The neon glow gives it a cyberpunk lab feel — like watching data pulse through a living circuit board. Start with a simple loop and a head, then watch the signal travel. Then try crossing two wires and see what happens (the head can jump to an adjacent wire if exactly 1–2 neighbors are heads). From there, logic gates emerge naturally.

---

*Made with ⚡ and cellular automata.*

**Repo:** https://github.com/Kiloooai/neon-wireworld
