# Intended State Transitions

The current output word is ordered `Q4 Q3 Q2 Q1`. The expected
next-state word is ordered `D4 D3 D2 D1`.

| Current state | Expected next state |
|---|---|
| `1111` | `1110` |
| `1110` | `1100` |
| `1101` | Not specified |
| `1100` | `1011` |
| `1011` | `1010` |
| `1010` | `1001` |
| `1001` | `1000` |
| `1000` | `0111` |
| `0111` | `0110` |
| `0110` | `0101` |
| `0101` | `0011` |
| `0100` | Not specified |
| `0011` | `0010` |
| `0010` | `0001` |
| `0001` | `0000` |
| `0000` | `1111` |

The states `0100` and `1101` were treated as don't-cares during
logic minimisation. The table does not specify recovery from them.
These are expected transitions, not measured or simulated results.