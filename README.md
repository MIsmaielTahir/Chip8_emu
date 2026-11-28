# CHIP-8 Emulator (Python)
A CHIP-8 interpreter written in Python using Pygame. Built as a first solo systems project to understand fetch-decode-execute CPU cycles, bitwise instruction decoding, and low-level hardware quirks.

To run, download the two python files and have the ROMS folder in the same directory.

Run in Windows Command Prompt (cmd) in the same directory as the two main python files with the following command:

```
python3 Chip_8_Main.py <FILE>
```
Where `<FILE>` is the game you wish to run, stored in the ROMS folder. You can find most of the original Chip8 games online, and there are some already within the ROMS folder.
See [here](https://johnearnest.github.io/chip8Archive/) for more custom ROMS.

## Testing & Verification
Verified against **[Timendus's CHIP-8 Test Suite]([https://github.com](https://github.com/Timendus/chip8-test-suite))**:
* **`1-chip8-logo` & `2-ibm-logo`:** Passed
* **`3-corax+`:** Passed (all standard opcodes)
* **`4-flags`:** Passed (`VF` carry, borrow, shift, and register-clobbering edge cases)
* **`5-quirks`:** Tested against Chip-8 behavior (`I` unchanged on `FX55`/`FX65`, `VX` shifted in place on `8XY6`/`8XYE`, sprite clipping enabled)
* **`6-keypad`:** Passed (non-blocking `EX9E`/`EXA1` and press-and-release `FX0A`)

## What I Learned & Debugging Notes
Building this has taught me about cross-referencing specs and about test ROMS (which I initially had no idea existed). In particular, my original idea was to test against game roms and make sure they play the same as example programs (such as [Alastair Robertson's Chip-8 Emulator](https://ajor.co.uk/chip8/)). The following are some bugs I encountered and the fixes.

* **Cowgod's `8XY5` / `8XY7` Typo (`>=` vs `>`):** I initially implemented these OP-Codes as in Cowgod's [CHIP-8 Technical Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM), which states `VF = 1` when `VX > VY` and `VX < VY`. In *Syzygy*, this causes an immediate game over when eating hoops because coordinate equality checks (`VX == VY`) set `VF = 0` instead of `1`. Cross-referencing [Tobias V. Langhoff's CHIP-8 Guide](https://tobiasvl.github.io/blog/write-a-chip-8-emulator/) and running `4-flags.ch8` confirmed that `VF` represents **no borrow** (`VX >= VY` for `8XY5`, `VY >= VX` for `8XY7`, rather than being strict inequalities). To be entirely honest, this was the most difficult error for me to find until I cross referenced- a good lesson for the future!
* **`VF` Write Ordering:** On math and shift instructions (`8XY4`–`8XYE`), `VF` must be written **after** updating `VX` so flag bits aren't overwritten when `X == 0xF`. 
* **Sprite Wrapping vs. Clipping (`DXYN`):** Starting coordinates wrap around the 64×32 display (`VX % 64`, `VY % 32`), while sprite pixels extending past screen boundaries clip rather than wrap. Originally, I made the error of thinking that the **entire** sprite loops around, causing a number of bugs, including in games like *Blitz* and *Syzygy*, where it would cause instant game overs.
* **Key-Release Handling (`FX0A`):** Implemented a two-stage wait state (`waiting_key`) so blocking input instructions wait for a key to be both pressed and released before advancing `PC`, preventing a single keypress from triggering consecutive `FX0A` prompts. This error was found using the keypad test above- my original implementation only waited for a key press, as opposed to waiting for the release too- causing each cycle where the key remains pressed to be counted as a new instance of the key being pressed.
* **Deterministic 60 FPS Timing:** Replaced an early multi-threaded timer setup with a single-threaded `pygame.time.Clock().tick(60)` loop, polling input before CPU cycles and decrementing timers once per frame. This helped with fixing the flow of the program itself (prevents inconsistency since `time.sleep()` is scheduled by the OS rather than the program itself, so timing depends on the OS as opposed to running deterministically and without input from the OS and time isn't wasted waiting for locks), reducing overhead (stops fights over locks/unclocking) and preventing race conditions between threads. 

While difficult, this has been an important lesson for me in cross-referencing specifications, and making sure I know *how* to test a program.

## Acknowledgements & References
* Inspired by:
  - [chiefartificier's Chip 8 Emulator](https://github.com/chiefartificer/chip8/tree/master) - Used as a general guide and reference- mainly used for structuring OPcodes and figuring out how to draw sprites.
  - [misa j's Chip 8 Emulator](https://github.com/misa-j/chip8-emulator) - Used as general reference and as a guide to figuring out how to have timings with threads (later refactored to a single-threaded 60 FPS loop).
* [Cowgod's CHIP-8 Technical Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM) - Initial opcode specification.
* [How to write an emulator (multigesture.net)](https://multigesture.net/articles/how-to-write-an-emulator-chip-8-interpreter/) - Initial and general guide
* [Tobias V. Langhoff's Guide to Making a CHIP-8 Emulator](https://tobiasvl.github.io/blog/write-a-chip-8-emulator/) - Used to resolve specification discrepancies and interpreter quirks.
* [Timendus's CHIP-8 Test Suite](https://github.com/Timendus/chip8-test-suite) - Used to validate opcode and flag accuracy.
* [Alastair Robertson's Chip-8 Emulator](https://ajor.co.uk/chip8/) - Used for verifying game correctness in actual usage.






