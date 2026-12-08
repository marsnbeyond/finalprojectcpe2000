# Text-Based RPG on the STM32L476RG

CPE 2200 milestone project. A two-character escape-the-room mystery (Avery = easy, Aryu = hard) played over a serial terminal. Written in C with ARM assembly helper routines.

**Version:** v1.0 (branch: `main`)

## Features
- Main menu, character builder, character select (two difficulty levels)
- Three puzzles (lock pick, passcode, timing click) plus final questions, and optional Blackjack
- ASCII art screens, map, inventory and clue log, win screen

## Hardware and software
- NUCLEO-L476RG (USART2 over the ST-Link virtual COM port, 115200 8N1)
- System Workbench for STM32 (Windows) and PuTTY

## Controls
Type a number and press ENTER. At any prompt: `map`, `recall`, `inv`, `help`. `cheat` reveals all clues (demo shortcut).

## Layout
- `src/`, `inc/` game source (`asm_utils.s` is the assembly)
- `docs/` report, slides, recording guide

## Credits
ASCII art from ascii.co.uk.
