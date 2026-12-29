# Hazard Detection Unit

> Design notes for a planned extension. This is not implemented in `src/` yet: the current processor is single-cycle.

## Data Forwarding
- EX/MEM to EX
- MEM/WB to EX

## Load-Use Hazard
- Stall 1 cycle, insert NOP

## Branch Hazard
- Predict not taken
- Flush on misprediction