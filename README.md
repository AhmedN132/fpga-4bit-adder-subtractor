# 4-bit ripple-carry adder/subtractor

Four full adders with XOR-controlled subtraction and carry/borrow output.

## Platform
- Quartus Prime Lite 18.1
- DE10-Lite / MAX 10 `10M50DAF484C7G`
- Original schematic-based design (BDF)

## Schematic
![Quartus schematic](schematic.png)

## Build and run
1. Install Quartus Prime Lite with MAX 10 device support.
2. Open `addsub.qpf` and confirm `addsub` is the top-level entity.
3. Run Processing > Start Compilation.
4. Use Quartus Programmer and USB-Blaster to load the generated SOF on the DE10-Lite.
5. Apply the inputs and compare with the reference cases.

Original compilation evidence: [build summary](build-summary.txt). No new Quartus compilation was performed during packaging.

## Project files
- `addsub.bdf`
- `addsub.qpf`
- `addsub.qsf`
- `fa1bit.bdf`
- `fa1bit.bsf`

## FPGA pin assignments
| Signal | Pin |
|---|---|
| `Cout` | `PIN_C13` |
| `Cin` | `PIN_F15` |
| `e0` | `PIN_A12` |
| `e1` | `PIN_B12` |
| `e2` | `PIN_A13` |
| `e3` | `PIN_A14` |
| `f0` | `PIN_C10` |
| `f1` | `PIN_C11` |
| `f2` | `PIN_D12` |
| `f3` | `PIN_C12` |
| `y0` | `PIN_A8` |
| `y1` | `PIN_A9` |
| `y2` | `PIN_A10` |
| `y3` | `PIN_B10` |

## Verification
Lab 2, Table 3. Reported measured entries are preserved; the narrative does not consistently confirm hardware measurements.

The author confirms the designs were tested on paper and worked. Original handwritten records were not supplied; newly calculated vectors are reference cases, not independently observed measurements.

- [Test cases (PDF)](test-cases.pdf)
- [Test cases (CSV)](test-cases.csv)

## Credits
University of Calgary ENEL 353 coursework. Ahmed Nasr and Faisal Al-Taie (joint lab work).

Publish only with course and collaborator permission. Original vendor notices are retained.
