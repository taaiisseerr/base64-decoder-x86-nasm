# Base64 Decoder (x86 NASM)

This project decodes Base64 text into its original ASCII output using x86 (32-bit) NASM assembly.

## How to run (SASM on Windows)
1. Open the `.asm` file in SASM.
2. Select **NASM** and **x86 (32-bit)**.
3. Run the program.

## Notes
- The program maps Base64 characters to values (0–63), then converts each 4 Base64 bytes into 3 ASCII bytes.
