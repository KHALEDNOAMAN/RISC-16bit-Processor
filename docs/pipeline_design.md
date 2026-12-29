# Pipelined RISC Processor Design

> Design notes for a planned extension. This is not implemented in `src/` yet: the current processor is single-cycle.

## 5-Stage Pipeline
1. **IF** - Instruction Fetch
2. **ID** - Instruction Decode
3. **EX** - Execute
4. **MEM** - Memory Access
5. **WB** - Write Back

## Hazards
- **Data Hazard**: Forwarding/stalling
- **Control Hazard**: Branch prediction
- **Structural Hazard**: Resource conflicts