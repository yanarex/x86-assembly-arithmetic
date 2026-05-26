# x86 Assembly Arithmetic Programs

A collection of x86 assembly programs written in MASM (Microsoft Macro Assembler) demonstrating basic integer arithmetic in both 32-bit and 64-bit modes.

## Programs

| File | Architecture | Description |
|------|-------------|-------------|
| `AddTwo.asm` | 32-bit | Adds two immediate integers (5 + 6) using eax |
| `AddSub2.asm` | 32-bit | Adds and subtracts three hex values, stores result, dumps registers |
| `AddTwoSum_64.asm` | 64-bit | Adds two integers using the 64-bit rax register and stores sum in memory |

## Requirements

- Windows with Visual Studio 2019 or 2022 (MASM is included)
- Irvine32 library for AddSub2.asm — available at kipirvine.com/asm

## Build in Visual Studio

1. Open Visual Studio and create a new Empty Project
2. Add the `.asm` file to the project
3. Enable MASM: Project > Build Customizations > check masm
4. Set platform to x86 (32-bit) or x64 (64-bit) as appropriate
5. Build and run with Ctrl+F5

## Program Details

**AddTwo.asm** — Loads 5 into `eax`, adds 6, then exits. A minimal starting point for MASM.

**AddSub2.asm** — Computes `val1 + val2 - val3` using hex values and calls `DumpRegs` from the Irvine32 library to display all register values.

**AddTwoSum_64.asm** — Loads 5 into `rax`, adds 6, stores the result (11) in a `qword` variable, then exits.

## Listing Files

`Project32.lst` and `Project64.lst` are MASM-generated listing files showing assembled machine code alongside the source.

## Author

Tony Arrington — 2024
