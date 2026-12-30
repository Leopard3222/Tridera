<p align="center">
  <img src="logo.png" width="200" alt="Tridera logo">
</p>

<h1 align="center">Tridera</h1>

<p align="center">
  <b>Disassemble. Debug. Decompile.</b><br>
  By Joltenheim
</p>

<p align="center">
  <a href="https://github.com/Leopard3222/Tridera/releases/latest"><b>Download the newest version</b></a>
</p>

Someone gives you a program, but not its source code. What does it really do? Tridera opens it **without starting it** and shows you: as readable C code, as a flowchart, and as a plain answer to "does this look harmful?".

Tridera is a free reverse engineering tool for Windows. It is made for people who are learning, for security teams that check suspicious files, and for anyone who finds the big tools hard to get into.

![Tridera shows a function as readable code](pseudocode.png)

## What people use it for

- **Check a suspicious file** before anyone opens it.
- **Learn reverse engineering:** see the machine code and the C code next to each other.
- **Understand a program** whose source code is lost.
- **Solve crackmes and CTF challenges.**
- **Look into the software of routers, cameras and small devices.**

## Features

### Read programs as code

- **Decompiler (F5):** turns machine code into C, with loops, `switch`, structures, types and names for variables.
- **.NET programs as C#**, with scrambled names and text cleaned up where possible.
- **C++ classes:** finds names, parents, constructors and virtual functions.
- **Side by side:** click a line of C and see the instructions that belong to it.
- **Marks for guesses:** Tridera shows where it is sure and where it is guessing.
- **Scrambled code:** puts shuffled code back in order, simplifies complicated math and removes fake conditions.

![C code and instructions next to each other](side.png)

### Find your way around

- Listing, flowchart, hex, strings, imports, exports, and "who uses this?" for everything.
- Rename, comment, bookmark and take notes. Everything can be undone and is saved in a project.
- Several programs open in tabs, and a search for every command (Ctrl+Shift+P).

![A function as a flowchart](listing.png)

### Is this file harmful?

- **Triage** gives 0 to 100 points and one of three answers: *looks harmless*, *a person should look*, or *looks harmful*. It always shows the reasons for and against, with links to the code.
- It recognizes about 50 kinds of suspicious behavior, more than 30 packers, common encryption, hidden text, web addresses and registry keys. You can add your own YARA rules.
- **Check many files** goes through a whole folder.
- **Story** tells step by step what the program does.
- **Settings** lists the servers, keys and file names built into it.

![The triage of a harmless test file that pretends to be suspicious](triage.png)

It is a well-founded guess, not a proof. New malware that no virus scanner knows yet is often missed.

### Watch it without starting it

- **Emulator:** plays one function or a whole program inside Tridera, with a pretended Windows or Linux. You can step forwards and backwards.
- **Unpacker:** unpacks many packed programs and opens the result.
- **Hidden text:** runs the functions that decode scrambled text and shows what they hide.
- **Protected functions:** takes apart the kind of virtual machine that protectors hide functions in.

![A function that a virtual machine was hiding](virtual-machine.png)

### Debug, change, compare

- **Debugger** for Windows, Linux and .NET programs: breakpoints, stepping, registers, memory, and values you can change.
- **Patching:** type new instructions and save a changed copy. The original file stays as it is.
- **Compare two versions** and read in plain English what changed.

### Work with AI, if you want to

- Ask about the open program. The AI can decompile, follow references and read strings by itself.
- Its claims are checked against the code and link to the line that proves them.
- It can only suggest names and comments. You decide what is used.
- Works with your Claude subscription, an API key, or a local model, so nothing has to leave your computer. Tridera asks before it sends code anywhere.

### For scripts and pros

- `tridera-cli` works without a window: `triage`, `check`, `decompile`, `compare` and `report`, also as JSON.
- A Python console, plugins, and an MCP server for AI apps.

## Which programs can it open?

| Program | Read as code | Emulate | Debug |
|---|:---:|:---:|:---:|
| Windows and Linux, x86 and x64 | yes | yes | yes |
| ARM64 | yes | yes | no |
| 32-bit ARM, also Cortex-M devices | yes | yes | no |
| .NET | yes, as C# | no | yes |
| Linux on MIPS and RISC-V | yes | no | no |
| Mac, Intel only | yes | no | no |

## Start

1. Download the zip file from **[Releases](https://github.com/Leopard3222/Tridera/releases/latest)** and unzip it into a new folder.
2. Start `Tridera.exe`. You need 64-bit Windows, and nothing else has to be installed.
3. Drag a program onto the window. `C:\Windows\System32\notepad.exe` is a good first one.
4. Click a function and press **F5**.

**Windows may warn you**, because Tridera isn't signed yet. If you downloaded it from this page, click **More info**, then **Run anyway**. If your antivirus blocks it, leave it blocked and tell us.

**Close Tridera before you play games with an anti-cheat**, such as Fortnite or Valorant. They don't allow debuggers next to the game.

| Key | |
|---|---|
| F5 | C code of the function |
| Space | Flowchart or listing |
| N, ; | Rename, comment |
| X | Who uses this? |
| Ctrl+Alt+S | C code and instructions side by side |
| Ctrl+Shift+T | Malware triage |
| Ctrl+Alt+M | Check many files |
| Ctrl+Shift+P | Find any command |

## How good is the decompiler?

We compared the C code with the real source code on 45,123 functions from 94 open-source projects. The flow of the code matched **exactly** in 56.7 % of them. The free decompiler Kuna 1.0 reached 53.8 % on the same functions. On the public DecBench test, by our own scoring, Kuna is ahead: 118 of 250 against 105.

So always check important places in the machine code, as with every decompiler.

## Stay safe

Tridera never runs a file just because you open it. Only the debugger starts programs, and it asks first. Real malware still belongs in a virtual machine without internet, because every program that reads hostile files can have mistakes. Only examine programs that you are allowed to examine. Please read the [disclaimer](DISCLAIMER.md) before you use Tridera.

## Limits

- The protector feature was tested with protectors made for the test, not yet with real VMProtect or Themida files.
- PowerPC is shown as assembly only. MIPS16, microMIPS and MIPS release 6 aren't supported.
- C++ exceptions and templates of the standard library are shown as plain functions.
- Triage says that some Windows programs aren't signed, although Microsoft signed them in a separate list.
- No Android apps.

## Found a problem?

Use **Help > Report a problem** in Tridera. You see everything that is sent before you send it. Don't attach malware or private files.

## License

Copyright Joltenheim. All rights reserved. Tridera is free to use under the [license](LICENSE.md): you may not sell it, publish changed versions or offer it as your own. The source code isn't public.

**You use Tridera at your own risk.** It comes without any warranty, and to the fullest extent the law allows, Joltenheim is not liable for any damage. See the [disclaimer](DISCLAIMER.md).

Joltenheim built Tridera with AI tools (Claude and Codex). The libraries inside it have their own licenses, listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).


**Built by Joltenheim with the help of Claude**
