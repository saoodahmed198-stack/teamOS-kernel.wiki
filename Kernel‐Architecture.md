.3 # Low-Level Kernel Design

teamOS operates as a flat-binary monolithic hobbyist kernel. The boot architecture follows a strict hardware sequence:

1. **The Entry Point (`kernel.asm`)**: Written in NASM Assembly. It handles initial execution, clears registers, sets up the initial stack bounds, and jumps directly to high-level logic execution.
2. **The Logic Layer (C Execution)**: Manages keyboard input string comparison scans, active VGA screen updates, and character matrix parsing.
3. **VGA Text Space Mapping**: Instead of calling complex graphics layers, teamOS writes directly to physical memory address `0xB8000`. Text cells are parsed as standard 2-byte combos: 1 byte for the character code, 1 byte for the color visual style.
4. **Encoding Standard**: Uses custom 1251 memory tables to natively allow proper, non-broken character font glyph layouts for Cyrillic scripts.
