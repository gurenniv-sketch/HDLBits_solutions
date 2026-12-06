# HDLBits Verilog Solutions

A collection of **80 Verilog solutions** to [HDLBits](https://hdlbits.01xz.net/) practice problems, organized by topic from basic logic gates and Verilog language fundamentals to combinational circuits.

## Repository Structure

```text
HDLBits_solutions/
├── Getting Started/                              # 2 solutions
├── Verilog Language/                             # 41 solutions
│   ├── Basics/                                   # 8 solutions
│   ├── Vectors/                                  # 9 solutions
│   ├── Modules Hierarchy/                        # 9 solutions
│   ├── procedures/                               # 8 solutions
│   └── More verilog features/                    # 7 solutions
└── circuits/                                     # 37 solutions
    └── Combinational logics/
        ├── Basic gates/                          # 17 solutions
        ├── Multiplexers/                         # 5 solutions
        ├── Arithmetic Circuits/                  # 7 solutions
        └── Karnaugh Map to Circuit/              # 8 solutions
```

## Topics Covered

### 1. Getting Started (`Getting Started/`)
- `Getting Started.v` — Output `1` (`Step One`)
- `output zero.v` — Output `0` (`Zero`)

### 2. Verilog Language (`Verilog Language/`)
- **Basics** (`Basics/`): Simple wire, four wires, inverter, AND/NOR/XNOR gates, wire declarations, and 7458 chip.
- **Vectors** (`Vectors/`): Vector slicing and part select, bitwise vs. logical operators, four-input gates, concatenation, replication, and vector reversal.
- **Modules: Hierarchy** (`Modules Hierarchy/`): Positional and named port connections, module chaining, vector shift registers, ripple-carry adders (`Adder1`, `Adder2`), carry-select adder, and adder-subtractor.
- **Procedures** (`procedures/`): Combinational and clocked `always` blocks, `if` statements and latch avoidance, `case` statements, and priority encoders (`casez`).
- **More Verilog Features** (`More verilog features/`): Conditional ternary operator, reduction operators, `for` loops (vector reversal, 255-bit population count), and `generate` blocks (100-bit binary adder, 100-digit BCD adder).

### 3. Circuits — Combinational Logic (`circuits/Combinational logics/`)
- **Basic Gates** (`Basic gates/`): Wire, GND, NOR, two gates, truth table, two-bit equality, simple circuits A & B, combine circuits A and B, ring or vibrate, thermostat, 3-bit population count, 7420 chip, gates and vectors, and even longer vectors.
- **Multiplexers** (`Multiplexers/`): 2-to-1, 2-to-1 bus, 9-to-1, 256-to-1, and 256-to-1 4-bit multiplexers.
- **Arithmetic Circuits** (`Arithmetic Circuits/`): Half adder, full adder, 3-bit binary adder, adder, signed addition overflow, 100-bit binary adder, and 4-digit BCD adder.
- **Karnaugh Map to Circuit** (`Karnaugh Map to Circuit/`): 3-variable and 4-variable K-maps, minimum SOP & POS, and K-maps implemented with multiplexers.

## Usage

Each solution defines a `top_module` matching the corresponding HDLBits problem specification. Files are saved as `.v` or `.txt` Verilog snippets and can be pasted directly into the [HDLBits online editor](https://hdlbits.01xz.net/wiki/Main_Page) or simulated with any standard Verilog simulator (e.g., Icarus Verilog, Verilator, ModelSim/Questa).
