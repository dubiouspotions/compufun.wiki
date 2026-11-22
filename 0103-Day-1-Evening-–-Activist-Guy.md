The support errand on [[Storyline]], day 1, evening. Format: [[Computer Problems]].

## Shortname: Bad RAM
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

## Story
The visit itself (who comes, the brief, and what is said) is in the story file `Godot/story/errands/0104_activist_guy.errand`. Writers edit it in the Story Lab (Dev menu, F4, in the running game).
