# Nand to Tetris Capstone: Make the Computer Draw a Box

**Name:** Aisha  **Roll no:** 2501410033  **K = 75**
**Box:** starts at row 40, 20 rows tall, 16 x ((30 mod 4)+1) = **8 pixels** wide (2 words) from the left edge.
**Assembler extra feature (K mod 3 = 1):** wrong lines print `Line N: invalid instruction ...` instead of crashing.

## Files
| File | Part | Purpose |
|---|---|---|
| `CPU.hdl`, `Memory.hdl`, `Computer.hdl` | A | The Hack computer (all official tests pass in the NAND2Tetris Web IDE) |
| `assembler.py` | B | Two-pass Hack assembler in Python |
| `Box.asm` / `Box.hack` | C | Box program and its machine code (made by `assembler.py`) |
| `verify_box.py` | extra | Mini Hack simulator that checks the box pixel by pixel |
| `tests/` | B | Add and Max with expected output |
| `screenshots/` | report | Test and emulator screenshots |


```
python assembler.py Box.asm            # makes Box.hack
python verify_box.py Box.hack 30      # optional self-check, prints PASS
```


