


README · MD
# cx16os
 
A preemptive multitasking, terminal-based operating system for the Commander X16, with a Unix-style shell and userland.
 
> **cx16os requires a 65C816 CPU**, which is not the X16's stock processor. Earlier versions ran on the 65C02, but the 65C816's 16-bit features make both the kernal and programs faster and easier to write assembly for.
 
![The cx16os shell running neofetch in the Commander X16 emulator](preview.png)
 
## Features
 
- **Preemptive multitasking**: run several programs at once
- **Shell** with I/O redirection
- **\*nix-style userland**: familiar command-line programs ([full list](programs/))
- **Built for the X16**: designed to take advantage of the machine's hardware
 
## Quick start (emulator)
 
1. Download `cx16os.img` from the [latest release](https://github.com/cnelson20/cx16os/releases).
2. Start the emulator from the folder that holds the image:
 
```sh
x16emu -c816 -ram 2048k -cart roam.crt -sdcard cx16os.img -rtc -noemucmdkeys
```
 
3. [Boot cx16os](#booting).
 
## Installing on real hardware
 
1. Make sure the 65C816 is installed (run `HELP` in BASIC).
2. *(Optional)* Install a ROAM or equivalent cartridge. Some C programs need it.
3. Download `cx16os.zip` from the [latest release](https://github.com/cnelson20/cx16os/releases) and extract it.
4. Copy the **entire** `OS/` folder to the root of your SD card. Copying only `OS.PRG` won't work, because the shell and other programs live alongside it.
 
## Booting
 
From BASIC:
 
```
@CD:OS
BOOT
```
 
You should get a `shell` prompt. If you get a `READY` prompt on a black screen in the ISO character set instead, something went wrong; see the [install guide](install_guide.md).

## Docs

[Programs documentation](programs/)

[Build/Install Guide](install_guide.md)

[Internals Writeup](internals.md)

## Programmer's reference guides

[I/O, Processes, Other Routines Table](routines.md)

[extmem routines](extmem.md)

[system hooks](system_hooks.md)

[display](display.md)

[program considerations](program_considerations.md)
