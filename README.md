# Open Battery Conductance Tester

Vehicle service centers and mechanic shops often use battery testers that
measure conductance to calculate cold cranking amps (CCAs) which they use
to estimate the health of your vehicle's battery - and often recommend
replacements from that number. They do not, however, directly measure CCAs.

This project explores how well a ~1 kHz conductance reading can actually
predict cold cranking amps in 12 V lead-acid batteries, and under what
conditions that measurement breaks down.

**Status:** In Progress

## Block Diagram
![Block diagram: STM32 dev board, MOSFET current sink, Kelvin sensing, lock-in](media/block-diagram-screenshot.png)

## Problem
Commercial testers use opaque proprietary calculations and do not report
uncertainty to the user. This project is an open design that does.

## Results
| Measure | Result | Evidence |
| --- | --- | --- |
| Shunt accuracy  | not yet measured | docs/test-reports/ |
| CCA model error |	not yet measured | analysis/ |
| Agreement with commercial tester | not yet measured | analysis/ |


## Repository map
- hardware/ Altium project, exports, simulations
- firmware/ STM32 lock-in
- analysis/ calibration scripts
- data/ raw (never edited) and processed
- docs/ requirements, decisions, test reports, dev log

## Safety
Lead-acid batteries can deliver very high current. Fuse the leads.

## License
Code: MIT. Hardware: CERN-OHL-P-2.0. Docs and data: CC BY 4.0.