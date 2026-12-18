# Practical 1: Identification of Various Blocks in 8086 Microprocessor Architecture

## Functional Block Diagram of 8086

```mermaid
flowchart TB
    subgraph BIU["Bus Interface Unit (BIU)"]
        SEG["Segment Registers: CS, DS, SS, ES"]
        IP["Instruction Pointer (IP)"]
        ADDER["20-bit Physical Address Adder"]
        QUEUE["6-Byte Instruction Prefetch Queue"]
        BUS["External Bus Control Logic (20-bit Address, 16-bit Data)"]
        SEG --> ADDER
        IP --> ADDER
        ADDER --> BUS
        BUS --> QUEUE
    end

    subgraph EU["Execution Unit (EU)"]
        CTRL["Control System & Instruction Decoder"]
        GEN["General Purpose Registers: AX, BX, CX, DX"]
        PTR["Pointer & Index Registers: SP, BP, SI, DI"]
        ALU["16-bit ALU"]
        FLAGS["16-bit Flag Register"]
        CTRL --> ALU
        GEN --> ALU
        PTR --> ALU
        ALU --> FLAGS
    end

    QUEUE --> CTRL
```

## Major Functional Units

### 1. Bus Interface Unit (BIU)
- Fetches instructions from memory into the 6-byte instruction queue (pipelining).
- Generates 20-bit physical memory addresses using:
  `Physical Address = (Segment Register * 10H) + Offset`
- Manages all external data, address, and control bus transfers for memory and I/O.

### 2. Execution Unit (EU)
- Decodes and executes instructions fetched from the BIU instruction queue.
- Performs 8-bit and 16-bit arithmetic and logical operations using the 16-bit ALU.
- Updates status flags based on ALU operation results.

## Register Organization of 8086

| Category | Registers | Primary Function |
| :--- | :--- | :--- |
| General Purpose | `AX` (`AH`/`AL`), `BX` (`BH`/`BL`), `CX` (`CH`/`CL`), `DX` (`DH`/`DL`) | Accumulator, Base register, Count register, Data/I/O register |
| Segment Registers | `CS`, `DS`, `SS`, `ES` | Hold 16-bit base addresses of Code, Data, Stack, and Extra segments |
| Pointer Registers | `IP`, `SP`, `BP` | Instruction offset in `CS`, Stack top offset in `SS`, Base pointer in `SS` |
| Index Registers | `SI`, `DI` | Source and Destination index registers for string and array addressing |
| Flag Register | `CF`, `PF`, `AF`, `ZF`, `SF`, `OF`, `TF`, `IF`, `DF` | 6 Status Flags and 3 Control Flags |
