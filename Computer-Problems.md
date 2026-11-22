Present computer problems as follows:
> ##Shortname: (Internal reference)

> ###Perceived issue: (How customer is affected)

> ###Symptom locations: (Hardware/software/Both/Corruption)

> ###Broken part: (Hardware only: Motherboard, CPU, Fan, RAM, GPU or Hard drive. See [[Hardware Repair]].)

> ###List of symptoms: (Combined list needs to be unique for specific repair solution. Each is a short line as CompuFunDB shows it, something the player can find on the computer or hear from the customer; under it, how it shows in the game. One exception on purpose: Hamster has the symptoms of Dust Overheat, and the player tells them apart by opening the computer.)

> ###Repair solution: (Step by step, mark hardware/software if/when applicable)

> Hardware
> 1.
> 2.
> 3.

> Sofware
> 1.
> 2.
> 3. 

***

## Shortname: Dust Overheat USED
### Perceived issue: Windows starts and turns off
### Symptom locations: Hardware
### Broken part: Fan
### List of symptoms: 
- Hangs and reboots at startup
  - How it shows: a second into the Windows startup sound, the computer stops answering and the sound sags, then it freezes in a buzz, and a few seconds later it reboots
- Fan clogged with dust
  - How it shows: the fan is full of dust in the Workview

### Repair solution: 
Hardware:
1. Remove computer chassi 
2. Remove fan, throw in trash
3. Get new fan from storage
4. install fan
5. Remount chassi

## Shortname: Bad RAM USED
### Perceived issue: Stops before Windows starts
### Symptom locations: Hardware
### Broken part: RAM, one of the two modules, in a random slot
### List of symptoms: 
- Memory test fails at startup
  - How it shows: the BIOS memory test counts up, stops at the same point whichever module is bad, and says "Memory Test Fail"
- Halts before Windows
  - How it shows: "System Halted", until the computer is switched off

Nothing on the modules shows which one is bad: the player finds it by swapping one and switching the computer on.

### Repair solution: 
Hardware:
1. Remove computer chassi
2. Swap one RAM module for a new one from storage
3. Switch it on, case open: if the memory test passes, the module that came out was bad
4. If the test still fails, put that module back and swap the other one
5. Throw the bad module in the trash
6. Remount chassi


## Shortname: NoSound USED
### Perceived issue: Can't hear sounds
### Symptom locations: Software
### List of symptoms: 
- Sound is muted
  - How it shows: the volume is muted in Windows

### Repair solution: 
Software:
1. Unmute

## Shortname: Defrag USED
### Perceived issue: Mouse glitches
### Symptom locations: Software
### List of symptoms: 
- Slow to boot
  - How it shows: Windows boots slower than a healthy computer
- Mouse pointer jumps
  - How it shows: the mouse skips when moved
- Folders open slowly
  - How it shows: a folder takes about 2 seconds to open

### Repair solution: 
Software:
1. Go to settings
2. Start defrag
3. Wait one day
4. OK defrag result

## Shortname: Bootfloppy USED
### Perceived issue: Computer doesn't start - just a bunch of text
### Symptom locations: Hardware
### List of symptoms: 
- Error message when booting "Non-System disk or disk error
Replace and press any key when ready"
- Diskette in Diskdrive

### Repair solution: 
Software:
1. Click eject button for diskette drive
2. Turn off and on computer without disk in A: drive

In the game, the drive's eject button sticks out and pulses while a diskette is in A:; a click ejects it (Mascolls, #204).

## Shortname: Noimages USED
### Perceived issue: Can't open images
### Symptom locations: Software
### List of symptoms: 
- Image program not found
  - How it shows: an error message when opening an image (can't find the .exe)
- Programs won't start
  - How it shows: every program in the Windows folder lost its ".exe" and won't run
- Customer changed something
  - How it shows: if asked, the customer says the problem appeared after something they did
- Start menu shortcut broken
  - How it shows: an error message, or a corrupted link, when following the Start menu link to the image program

### Repair solution: 
Software:
1. Open the Windows folder
2. Add ".exe" back to every program

## Shortname: DesktopPrank
### Perceived issue: Icons don't open
### Symptom locations: Software
### List of symptoms: 
- Desktop icons don't respond
  - How it shows: someone took a screenshot of the desktop and set it as the wallpaper, so every icon on it, My Computer and the Recycle Bin too, is only a picture
- Wallpaper is a picture of the desktop
  - How it shows: the picture has fewer colours than the screen, and Display Properties lists the wallpaper as "prank"
- Icons are in a folder in a corner
  - How it shows: a "New Folder" holds every icon; it is hidden mostly off the screen in the bottom right corner, its name behind the taskbar

### Repair solution: 
Software:
1. Open the folder in the corner
2. Drag every icon in it onto the desktop (or Cut and Paste them)
3. Change the wallpaper in Display Properties (right-click the desktop, Properties)

## Shortname: NoClippy USED
### Perceived issue: Clippy has dissapeared
### Symptom locations: Corruption
### List of symptoms: 
- when opening office programs, the frame (postit) where clippy normally resides is empty.
- Computer has been in shop earlier
- Not Cambion version of windows

### Repair solution: 
ERROR - No solution. Can call customer when tested and report no success. After this report clippy dissapears from all following submitted computers.