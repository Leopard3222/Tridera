<img src="docs/logo.png" width="96" alt="Tridera logo">

# Tridera

**Disassemble. Debug. Decompile.** By Joltenheim.

Tridera opens a program without starting it and shows you what it does. It is a disassembler, decompiler, debugger and malware triage tool for Windows.

![Tridera shows a function as readable code](docs/pseudocode.png)

## What you can do with it

- **Read programs as code.** Windows, Linux and Intel Mac programs for x86, x64, ARM64 and 32-bit ARM, and Linux programs for MIPS and RISC-V (routers, cameras, small devices), become readable C. .NET programs become C#.
- **See what a file is up to.** Triage says whether a file looks harmful, looks harmless or needs a person, with the reasons for and against. It can check whole folders. The Story page tells step by step what the program does, and Settings lists the servers, keys and file names built into it.
- **Watch it without risk.** The emulator plays functions and whole programs inside Tridera. Nothing starts on your computer. It also unpacks packed programs and finds hidden text.
- **Get behind protectors.** Tridera can take apart the kind of virtual machine that protectors hide functions in, and show the function again.
- **Debug, patch, compare.** Breakpoints and stepping for Windows, Linux and .NET programs, patches saved as a copy, and a plain-English list of what changed between two versions.
- **Ask an AI.** The AI panel works with your Claude subscription or an API key. Its claims are checked against the code, and each checked claim links to the line that proves it.

![A function that a virtual machine was hiding](docs/virtual-machine.png)

## Download

This is a **free test version** for 64-bit Windows. It works until **January 28, 2027**.

1. Open **Releases** on the right side of this page and download the zip file.
2. Unzip it into a new folder.
3. Start `Tridera.exe`, drag a program onto the window, then press **F5** on a function.

**Windows may warn you**, because Tridera isn't signed yet. If you downloaded it from this page, click **More info**, then **Run anyway**. If your antivirus blocks it, leave it blocked and tell us.

**Close Tridera before you play games with an anti-cheat**, such as Fortnite or Valorant. They don't allow debuggers next to the game.

Found a problem? Send a report from inside Tridera. Don't attach malware or private files.

Without a window: `tridera-cli triage file.exe`, `tridera-cli check FOLDER`, `tridera-cli decompile file.exe main`, `tridera-cli --help`.

| Key | |
|---|---|
| F5 | Pseudocode of the function |
| Space | Flowchart or listing |
| N, ; | Rename, comment |
| X | Who uses this? |
| Ctrl+Shift+T | Malware triage |
| Ctrl+Alt+M | Check many files |
| Ctrl+Shift+P | Find any command |

## Stay safe

Tridera never runs a file just because you open it. Only the debugger starts programs, and it asks first. Real malware still belongs in a virtual machine without internet, because every program that reads hostile files can have mistakes.

## Limits

- The protector feature was tested with protectors made for the test, not yet with real VMProtect or Themida files.
- MIPS and RISC-V programs can be read as C code, but not started, emulated or changed with typed instructions. MIPS16, microMIPS and MIPS release 6 aren't supported.
- PowerPC is shown as assembly only.
- C++ exceptions and templates of the standard library are shown as plain functions.
- No Android apps.

## License

Copyright Joltenheim. All rights reserved. You may use the test version for free until it ends. You may not sell it, change it or share it as your own. The source code isn't public.
The libraries inside Tridera have their own licenses, listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
