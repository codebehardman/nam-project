# NAM Project

Make my own guitar tones as Neural Amp Modeler (`.nam`) files. Design the circuits in LTspice, train a neural network on them, and play the result in NAM Universal through my audio interface.

## How it works

1. LTspice runs a test signal (`input.wav`) through a circuit and writes `output.wav`.
2. A neural network (a WaveNet) learns to turn `input.wav` into `output.wav`.
3. The trained network is saved as a `.nam` file.
4. NAM Universal loads the `.nam` file and runs my live guitar through it.

One `.nam` file copies one circuit at one fixed set of knob settings. To change a knob, train a new file.

## Tools

| Tool | Use | Status |
|---|---|---|
| LTspice | Simulate circuits, render WAV files | Installed |
| NAM Universal | Play `.nam` files live | Installed |
| Audio interface | Record a dry guitar track (DI) and play through NAM Universal | Have |
| Python 3.12 | Train models. Do not use 3.14, PyTorch may not support it. | To do |
| PyTorch, `neural-amp-modeler` | Training | To do |

## Folder layout (planned)

```
circuits/   LTspice schematics (.asc)
data/       input.wav, DI recordings, LTspice output (not in git)
train/      my own training code
models/     trained .nam files (not in git)
notes/      results and listening notes
```

## Setup

```bash
cd "/Users/amirsaadati/Music stuff/Nam Project"
python3.12 -m venv .venv
source .venv/bin/activate
pip install torch torchaudio neural-amp-modeler
```

Get the standard `input.wav` from the NAM repository (github.com/sdatkinson/neural-amp-modeler) and put it in `data/`.

## Phase 1: first `.nam` file from a simple circuit

Goal: train one model of a diode clipper and play it in NAM Universal.

- [ ] Set up Python 3.12 and the virtual environment (see Setup).
- [ ] Download `input.wav` into `data/`.
- [ ] Draw a diode clipper in LTspice. Save it as `circuits/diode_clipper.asc`.
- [ ] Set the source to `wavefile="input.wav"`. Scale it to a pickup level of 100 to 500 mV peak.
- [ ] Add `.wave output.wav 24 48000 V(out)` and a `.tran` as long as the input. Run it.
- [ ] Check that `output.wav` is 48 kHz, mono, and the same length as `input.wav`.
- [ ] Train with the official trainer (`nam` command) or tone3000.com.
- [ ] Check the validation ESR (error-to-signal ratio). A clean simulation should give less than 0.01.
- [ ] Copy the `.nam` file into `~/Wavemind/NAM Universal/Pedals/` and play it. That folder belongs to root, so use `sudo`.
- [ ] Write the result in `notes/`.

## Phase 2: a full tone in one file

Goal: design a complete tone by ear, then train one `.nam` file on it.

- [ ] Record 5 to 10 seconds of dry guitar (DI) as `data/di.wav`.
- [ ] Build a chain in LTspice: drive pedal, 2 or 3 triode stages, tone stack, power stage.
- [ ] Put the values I change most in `.param` lines. Use `.step param` to compare versions.
- [ ] Render `di.wav` through the chain. Listen with a cab IR. Change values until it sounds right.
- [ ] Render `input.wav` through the final chain and train one `.nam` file.
- [ ] Keep the cab out of the model. Use an IR in NAM Universal.
- [ ] Add delay, reverb, or modulation as separate effects. NAM cannot learn them.

## Phase 3: my own neural network

Goal: write my own WaveNet training code in PyTorch.

- [ ] Write a small WaveNet: dilated causal convolutions, tanh, residual and skip connections.
- [ ] Train it with an ESR loss on the Phase 1 data. Compare the result with the official trainer.
- [ ] Add a validation split, latency alignment, and an ESR plot.
- [ ] Make files that NAM Universal can load. Use NAM's own model class and exporter, or match its layer structure and weight order exactly.
- [ ] Try knob conditioning: give the model the gain value as an extra input. This needs my own player, because standard `.nam` files have no knobs.

## Later

- Separate `.nam` files for single pedals and amp settings, chained together.
- My own real-time player or DAW in C++.

## Where I stopped

Update this section at the end of each session.

- 2026-12-18: Planned the project and made the repo. Next step: Phase 1, Setup.

## Unverified

These details came from memory. Check them before I depend on them:

- LTspice `wavefile=` and `.wave` syntax.
- NAM default model settings, ESR limits, and training times.
- Python 3.14 support in PyTorch.
