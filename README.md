# FPGA AI Contest 2028

![FPGA AI Contest 2028](docs/FAContest.jpg)

**Build, innovate, share.** An open online contest where FPGAs and AI meet:
run AI on an FPGA, let AI build an FPGA design, or both.

> **Status: draft.** Rules, dates and prizes are being prepared and may change.
> Watch this repository for the official launch.

## Tracks

| Track | Task | Judged on |
|---|---|---|
| **A: AI on FPGA** | An AI model runs on the FPGA: keyword spotting, gesture recognition, small vision models, anomaly detection, ... | Accuracy, latency, energy per inference, FPGA resources used |
| **B: AI builds FPGA** | AI agents write the RTL, testbenches, firmware and constraints of a working FPGA design | Does it work on hardware, how much the AI did, design quality, the documented AI log |
| **Grand Prize** | Both at once: an AI-designed design that runs AI on the FPGA | Combined score and jury |

## Categories

Everyone can take part, alone or as a team.

- **Open**: anyone, professionals included
- **Student**: pupils and university students
- **Family / Youth**: teams with at least one member under 18, for example parent and child

Each category has its own prizes.

## Hardware

Any FPGA board can be used. Track A results are compared by resources and
energy, so a bigger FPGA does not win by size alone.

Reference platforms, both based on Lattice Certus-NX:

- **DIPSY-40NX**
- **CR00103**

A starter kit for the reference platforms (RISC-V SoC, CircuitPython,
examples) will be published here.

## Timeline (planned)

| When | Phase |
|---|---|
| Q4 2027 | Rules and starter kit published |
| March 2028 | Launch, registration opens |
| March to May 2028 | Registration and a one-page project proposal |
| June 2028 | Selected teams receive reference boards |
| June to October 2028 | Build phase |
| **31 October 2028** | Submission deadline |
| November 2028 | Testing and jury review |
| **15 December 2028** | Winners announced online |

## What you submit

- A public repository with an open-source licence, with build instructions
  that let the jury rebuild the design
- A demo video, at most 3 minutes
- Track A: measured results in the given format
- Track B: the AI log (prompts or session transcripts) and a short statement
  of what the AI did and what the humans did

Details: [draft rules](docs/RULES.md).

## Sponsors and partners

The contest is organised by MicroFPGA UG (haftungsbeschränkt). Partners from
FPGA vendors, FPGA module makers and AI companies are welcome; please get in
touch through a GitHub issue.

## Licence

The contest documents and the starter kit are under the [MIT License](LICENSE).
Each entry chooses its own open-source licence.
