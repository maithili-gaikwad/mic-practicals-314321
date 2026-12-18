# Practical 2: Assembly Language Programming (ALP) Tools and Directives

## 1. Assembly Language Programming Tools

| Tool | Examples | Function |
| :--- | :--- | :--- |
| Editor | DOS-Edit, Notepad | Create and edit `.asm` source code files |
| Assembler | TASM, MASM | Translate `.asm` source code into `.obj` machine code object files |
| Linker | TLINK, LINK | Link `.obj` files and resolve addresses to create `.exe` executables |
| Debugger | TD (Turbo Debugger), DEBUG | Execute programs step-by-step and inspect registers, flags, and memory |

### Build & Run Workflow (TASM / MASM)
```bat
tasm practical_02.asm
tlink practical_02.obj
td practical_02.exe
```

## 2. Common 8086 Assembler Directives

| Directive | Purpose | Example |
| :--- | :--- | :--- |
| `.MODEL` | Selects memory model (`TINY`, `SMALL`, `MEDIUM`, `LARGE`) | `.MODEL SMALL` |
| `.STACK` | Defines stack segment size | `.STACK 100H` |
| `.DATA` | Starts the data segment | `.DATA` |
| `.CODE` | Starts the code segment | `.CODE` |
| `DB` | Define Byte (8-bit variable) | `NUM1 DB 25H` |
| `DW` | Define Word (16-bit variable) | `NUM2 DW 1234H` |
| `DD` | Define Doubleword (32-bit variable) | `BIGVAL DD 12345678H` |
| `DUP` | Duplicate storage allocation | `ARR DB 5 DUP(0)` |
| `EQU` | Assign constant symbol value | `COUNT EQU 05H` |
| `OFFSET` | Returns 16-bit offset address of a variable | `MOV SI, OFFSET ARR` |
| `PROC` / `ENDP` | Define start and end of a procedure | `MAIN PROC` / `MAIN ENDP` |
| `MACRO` / `ENDM` | Define start and end of a macro | `ADD_TWO MACRO A, B` |
| `END` | Marks end of assembly program | `END MAIN` |
