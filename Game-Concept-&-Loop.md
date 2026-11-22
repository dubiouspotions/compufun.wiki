## Concept

The player runs a small retro computer repair shop named CompuFun: customers bring in broken PCs, the player figures out what is wrong, fixes the hardware or the software, and calls the customer back to pick it up.

The game is played from a fixed point of view inside the shop. The player turns between a few static views (storage, counter, work computer) and zooms into close-up views to work on a machine or use its screen. 

- **Setting:** a single repair shop, Windows 95-era hardware and software. 
- **Core fantasy:** being the person who understands the machine and can make it work again. 

**TODO: ADD INFO / CONCEPT ABOUT THINGS GETTING DARKER / CONFUSING**

## Shop views (rooms)

The shop is three side-by-side views the player turns between, plus three close-up views reached by clicking objects in them.

| View | Type | What the player sees | What the player does | How to get there |
| --- | --- | --- | --- | --- |
| **Main View** | Hub | The counter where customers stand and leave their computers | Talks to customers; clicks a computer box on the counter to start working on it | Start view; turn back from the left or right view |
| **Left View (Storage)** | Side view | Storage shelves and an old computer with keyboard | Clicks the storage door to pick new parts from the shelves ([[Hardware Repair]]) | Turn left from the Main View |
| **Right View (Work Computer)** | Side view | Desk with the shop's own work computer ("if this, then" on screen) | Opens CompuFunDB | Turn right from the Main View |
| **Storage View** | Close-up | The storage shelves, one box per part | Takes a new part from a box | Click the storage door in the Left View |
| **Workview** | Close-up | The customer's computer case on the bench, with a post-it note | Removes the side panel and swaps the parts: motherboard, CPU, fan, GPU and hard drive ([[Hardware Repair]]) | Click the computer box on the counter |
| **Screen View** | Close-up | A Windows 95-style desktop on a monitor | Boots the customer's computer and fixes software issues in Windows | Click the monitor to zoom in ("click to zoom") |
| **CompuFunDB** | Screen / reference | A DOS database in the style of dBase, in the CompuFun colours, in three columns: the customers, what to check, what to fix | On opening it, the character types up each new customer's report (with keystroke sounds); then the player marks what is wrong among every symptom in the database (some are hidden), and ticks off the fixes as they are done | Click the screen of the work computer in the Right View |

The **post-it note** on the computer acts as the repair ticket: it shows the basic issue (e.g. "Sound not working") and shows a green check by itself once the job is done: fixed, and tested by booting it to the desktop (#91).

## Customer dialogue overlay

When a customer is at the counter, a dialogue overlay is laid over the Main View.

- The customer character stands to the right, facing the player.
- A large text box shows what the customer says.
- Below it, the player picks from a small set of reply options (two in the sketch).
- The dialogue is how the player learns the issue. What the customer describes is the first clue to the diagnosis.

## Basic game loop

Each customer is one loop: listen, diagnose with the database, fix the hardware or the software, then call the customer to pick up.

&#91;embedded content: basic game loop · 5 steps, 1 branch\]

The database lookup is the core decision. It tells the player which fix to do, and the fix type decides which close-up view they work in.

1. **Customer enters** (Main View). A dialogue helps the player understand the issue.
2. **Customer puts the computer on the counter.** The basic issue is written on a post-it stuck to the computer.
3. **Player checks CompuFunDB** (Right View). The first time each day, the work computer boots and its modem dials up CompuFun HQ. As the player opens it, the character types up each new customer's name and what they reported, key by key. CompuFunDB lists every symptom it knows, so the report alone does not say what to check: the player checks the computer and marks what is wrong. Marking the wrong symptoms leads to the wrong fix. A certain combination of what is wrong points to a specific fix, and CompuFunDB lists its steps. The player ticks each step once done.
4. **Player fixes the computer**, either:
   - **Hardware** (Workview): open the chassi and exchange a part.
   - **Software** (Screen View): connect the computer to the screen, boot it and fix it in Windows.
   - When it is fixed, the player tests it: connect the monitor cable and boot it to the Windows desktop. Then the post-it shows a green check by itself (#91).
5. **Call the customer on the phone.** The phone calls the customer of the oldest done (fixed and tested) computer, and the player tells them to come. The customer comes back and picks up the computer, and the next customer can come in. While the counter is empty and nobody is in the shop, the next customer comes within 4 s (Mascolls, #202).
