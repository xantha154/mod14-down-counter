# Modulo-14 Binary Down Counter

A four-bit synchronous down counter designed as a digital circuit design
course project at Peter the Great St. Petersburg Polytechnic University.
The Micro-Cap 12 schematic combines MOS transistor next-state logic
with four instances of a reusable D flip-flop macro.

![Complete Micro-Cap counter schematic](images/schematics.PNG)

## Design

The counter is designed to cycle through 14 of the 16 possible four-bit
states, skipping `0100` and `1101`. I built the state-transition table
and used four Karnaugh maps to minimise the logic for `D1`–`D4`.

- [Expected state transitions](docs/state-transition-table.md)
- [Karnaugh maps](images/karnaugh-maps.png)

## Circuit files

- [Complete counter schematic](circuit/mod14_counter.cir)
- [D1](circuit/logic-blocks/D1.cir),
  [D2](circuit/logic-blocks/D2.cir),
  [D3](circuit/logic-blocks/D3.cir),
  and [D4](circuit/logic-blocks/D4.cir) standalone logic circuits
- The custom D flip-flop `.mac` file is in `circuit/` alongside
  the main schematic.

## Open in Micro-Cap 12

1. Download the entire repository, not just the main `.cir` file.
2. Open `circuit/mod14_counter.cir` in Micro-Cap 12.
3. If Micro-Cap cannot locate the macro, check that the supplied `.mac`
   filename is unchanged and add the downloaded `circuit/` folder
   to the library search path if needed.
4. To check the count, run Transient Analysis and plot the clock
   and outputs `Q4` through `Q1`. Compare the settled output word
   after each active clock edge with the expected state table.

## Standalone logic tests

Before integrating the counter, I tested the four next-state logic
networks (`D1`–`D4`) separately in Micro-Cap 12. Each standalone
schematic uses voltage sources to drive the current-state inputs and
any required complements, so the corresponding D output can be
checked independently of the flip-flops.

The expected output for each block is the corresponding bit in the
[expected state-transition table](docs/state-transition-table.md).
For example, at `Q4 Q3 Q2 Q1 = 1111`, the expected next state is
`1110`, so the `D1` test should produce a logic low.

- [D1 test circuit](circuit/logic-blocks/D1.cir)
- ![D1](images/logic-blocks/D1.PNG) 


- [D2 test circuit](circuit/logic-blocks/D2.cir)
- ![D2](images/logic-blocks/D2.PNG) 


- [D3 test circuit](circuit/logic-blocks/D3.cir)
- ![D3](images/logic-blocks/D3.PNG) 


- [D4 test circuit](circuit/logic-blocks/D4.cir)
- ![D4](images/logic-blocks/D4.PNG)


The standalone tests used basic Level 1 NMOS and PMOS models. The
integrated transient simulation used the same base parameters with
explicit junction and gate-overlap capacitance parameters added.
See [MOSFET models](docs/mosfet-models.md) for the exact definitions.

## Transient simulation

Micro-Cap 12 transient simulation confirmed one complete 14-state
counting cycle from initial state `0000`, including the wraparound
from `0000` to `1111`. The counter advances on the rising edge of
the clock and skips `0100` and `1101`, as specified in the
[expected state-transition table](docs/state-transition-table.md).

![Clock and four counter outputs over one complete counting cycle](images/waveforms.PNG)

- Initial output state (`Q4 Q3 Q2 Q1`): `0000`
- Clock period: approximately 100 ns (10 MHz)
- Active clock edge: rising
- Plotted time window: 0–1.6 µs

This run verifies the intended counting cycle from `0000`.
Recovery from the excluded states was not tested in this run.
