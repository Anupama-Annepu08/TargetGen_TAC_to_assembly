# TargetGen - TAC to Target Code Generator

TargetGen is a compiler design project for **PS-08: Code Generation with Register Allocation**. It takes three-address code (TAC) as input and generates target assembly for a simple **3-register machine** using registers `R1`, `R2`, and `R3`.

The project also includes basic block formation, liveness and next-use analysis, greedy register allocation, spilling, peephole optimization, absolute object code, relocatable object code, relocation table generation, and graph-coloring register allocation for comparison.

---

## Features

- Parses three-address code written in standard TAC format
- Splits TAC into basic blocks using the leader algorithm
- Computes liveness and next-use information for each basic block
- Generates target assembly for a 3-register machine
- Implements an Aho-Ullman style `getReg()` greedy register allocator
- Handles register descriptors and address descriptors
- Performs spilling when all registers are occupied
- Applies peephole optimization on generated assembly
- Removes unreachable instructions after unconditional jumps
- Generates absolute object code
- Generates relocatable object code
- Builds symbol table and label table
- Creates relocation table for memory and label references
- Implements graph-coloring register allocation using Chaitin's algorithm
- Provides a Flask web dashboard to visualize every compiler phase

---

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, Flask
- **Compiler Concepts:** TAC parsing, basic blocks, liveness analysis, register allocation, peephole optimization, object code generation

---

## Project Structure

```text
ps08/
├── app.py                  # Flask backend and API routing
├── tac_parser.py           # Parses TAC into structured instructions
├── blocks.py               # Basic block formation and liveness analysis
├── codegen.py              # Greedy register allocation and target code generation
├── peephole.py             # Peephole optimization rules
├── objcode.py              # Absolute and relocatable object code generation
├── graphcoloring.py        # Graph-coloring register allocator
├── requirements.txt        # Python dependencies
├── templates/
│   └── index.html          # Web dashboard UI
├── static/                 # Static assets folder
└── ps06_reference/         # Reference PS-06 compiler files
```

---

## How to Run the Project

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Start the Flask server

```bash
python app.py
```

or

```bash
python3 app.py
```

### 3. Open the dashboard

Open the following URL in your browser:

```text
http://localhost:5000
```

A sample TAC program is already loaded in the input box. Click **Compile** to run the complete pipeline.

---

## Sample TAC Input

```text
t1 = a + b
t2 = c + d
t3 = t1 * t2
x = t3 - e
if x > 10 goto L1
goto L2
L1:
y = x + 1
z[t1] = y
goto L3
L2:
y = x - 1
L3:
t4 = y * 2
result = t4
```

---

## Supported TAC Formats

The parser supports the following TAC instruction formats:

```text
L1:                         # label
x = y                       # copy assignment
x = y + z                   # binary operation
x = -y                      # unary operation
if x > y goto L1            # conditional jump
goto L2                     # unconditional jump
a[i] = x                    # array store
x = a[i]                    # array load
x = call foo(a, b)          # function call
param x                     # parameter instruction
```

Supported operators include:

```text
+  -  *  /  %  >  <  >=  <=  ==  !=  &&  ||
```

---

## Compiler Pipeline

The project follows this pipeline:

```text
TAC Input
   ↓
TAC Parsing
   ↓
Basic Block Formation
   ↓
Liveness and Next-Use Analysis
   ↓
Greedy Register Allocation
   ↓
Target Assembly Generation
   ↓
Peephole Optimization
   ↓
Absolute Object Code Generation
   ↓
Relocatable Object Code Generation
   ↓
Graph-Coloring Allocation Comparison
```

---

## Target Machine

The generated assembly uses a simple 3-register target machine.

Registers:

```text
R1, R2, R3
```

Main instructions:

```text
LOAD  Rn, var        # Load memory value into register
STORE var, Rn        # Store register value into memory
MOV   Rn, Rm         # Register-to-register move
ADD   Rn, Rn, op     # Addition
SUB   Rn, Rn, op     # Subtraction
MUL   Rn, Rn, op     # Multiplication
DIV   Rn, Rn, op     # Division
CMP   Rn, op         # Comparison
JMP   label          # Unconditional jump
JGT/JLT/JGE/JLE      # Conditional jumps
CALL  function       # Function call
PUSH  arg            # Push function argument
```

---

## Dashboard Tabs

The web dashboard displays the complete output in separate tabs.

### 1. Descriptor Trace

Shows the step-by-step state of:

- Register descriptor
- Address descriptor
- Contents of `R1`, `R2`, and `R3`
- Action performed for each TAC instruction

### 2. Basic Blocks

Displays the basic blocks generated from the TAC input.

### 3. Assembly

Shows:

- Assembly before peephole optimization
- Assembly after peephole optimization
- Peephole optimization log

### 4. Object Code

Shows:

- Symbol table
- Label table
- Absolute object code
- Relocatable object code
- Relocation table

### 5. Graph Coloring

Displays:

- Interference graph nodes
- Interference graph edges
- Register colors assigned to variables
- Spill variables, if any
- Step-by-step graph-coloring process

### 6. Metrics

Shows useful statistics such as:

- Number of loads
- Number of stores
- Number of arithmetic operations
- Number of spills
- Instruction count before peephole optimization
- Instruction count after peephole optimization

---

## Peephole Optimizations

The peephole optimizer applies local improvements such as:

- Removing repeated redundant loads
- Removing useless register-to-register self moves
- Removing unnecessary store followed by immediate reload
- Removing dead stores when overwritten before use
- Removing unreachable instructions after unconditional `JMP`

---

## Register Allocation

### Greedy Register Allocation

The main code generator uses a greedy Aho-Ullman style `getReg()` algorithm.

It tries to:

1. Reuse a register if the operand is dead after the current instruction
2. Use an empty register if available
3. Spill a register if no register is free

### Graph-Coloring Register Allocation

The project also implements graph-coloring allocation using Chaitin's algorithm.

Steps:

1. Build live sets
2. Create an interference graph
3. Simplify the graph
4. Select colors/registers
5. Mark variables as spilled if no register is available

This allows comparison between greedy allocation and graph-coloring allocation.

---

## API Endpoint

The backend exposes one main API endpoint.

### `POST /api/compile`

Request body:

```json
{
  "tac": "t1 = a + b\nx = t1"
}
```

Response contains:

```text
parsed_instructions
blocks
assembly_before_peephole
assembly_after_peephole
peephole_log
descriptor_trace
metrics
symbol_table
label_table
absolute_object_code
relocatable_object_code
relocation_table
graph_coloring
```

---

## Example Output

For TAC like:

```text
t1 = a + b
x = t1
```

The generated assembly may look like:

```text
LOAD R1, a
ADD R1, R1, b
STORE x, R1
```

The exact output can vary depending on register reuse, liveness, and spilling decisions.

---

## Important Notes

- The greedy allocator works block by block.
- Temporary variables such as `t1`, `t2`, and `t3` are treated as local temporaries.
- User variables are conservatively written back to memory at the end of a block.
- Function calls are handled structurally, but a full real-world calling convention is not implemented.
- The project is designed for compiler design demonstration and academic evaluation.

---

## Viva / Demo Points

Important points to explain during viva:

- TAC is first converted into structured instruction objects.
- Basic blocks are formed using the leader algorithm.
- Liveness and next-use information help decide register reuse.
- Register descriptor tells which variables are currently in each register.
- Address descriptor tells where each variable currently exists.
- Spilling happens when all registers are occupied.
- Peephole optimization removes unnecessary or unreachable assembly instructions.
- Absolute object code uses fixed addresses.
- Relocatable object code uses offsets and relocation entries.
- Graph coloring builds an interference graph and assigns registers as colors.

---

## Requirements

```text
Flask>=3.0
```

---

## Author

Developed as part of a Compiler Design PS-08 project.

---

## License

This project is created for academic and learning purposes.
