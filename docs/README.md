


README · MD
# cx16os
 
A preemptive multitasking, terminal-based operating system for the Commander X16, with a Unix-style shell and userland.
 
> **cx16os requires a 65C816 CPU**, which is not the X16's stock processor. Earlier versions ran on the 65C02, but the 65C816's 16-bit features make both the kernal and programs faster and easier to write assembly for.
 
<!-- TODO: add a screenshot or GIF of the shell running a few programs -->
 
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
 
   | Flag | Why |
   |------|-----|
   | `-c816` | Emulates the required 65C816 CPU |
   | `-cart roam.crt` | ROAM cartridge, needed by some C programs |
   | `-rtc` | Real-time clock, used by programs like `date` |
   | `-noemucmdkeys` | Lets <kbd>Ctrl</kbd>+<kbd>D</kbd> close a program's stdin instead of detaching the SD card |
   | `-ram 2048k` | Optional; it makes little difference |
 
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
 
## Building from source
 
You'll need `git`, `make`, and `x16emu`.
 
```sh
git clone https://github.com/cnelson20/cx16os.git
cd cx16os/src
make        # builds the OS into mnt/
make sd     # also builds cx16os.img (needs sudo on Linux; qemu + an admin shell on Windows)
```
 
Rename the generated `mnt/` folder to `OS/` before copying it to an SD card. See the [build and install guide](install_guide.md) for details.

Linked [here](https://youtube.com/playlist?list=PL6Qw6zQd_TAgCfqDzm2todHUmw-plGori&si=5HZ_-fU7lQB0XV-m) is a series of videos exploring parts of cx16os.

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
