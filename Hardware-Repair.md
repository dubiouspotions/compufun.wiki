This page says how the player repairs hardware: open the computer, take parts out, put parts in. The loop is on [[Game Concept & Loop]], the problems are on [[Computer Problems]], and the code is on [[Architecture]].

A part is in a computer, in the hand, on the mat in front of the open computer, in the trash or back in its storage tray. The mat was gone for a while (Mascolls, #195); it came back for Hardware Puzzle, where the player needs somewhere to set a part down while clearing its place (Nevyn, 2026-11-23).

Decided with Pierre on 2026-11-21: five parts, the real order, old parts go in the trash, one part in the hand, and two screws on the side panel; the parts inside come out freely.

## The parts

Every computer has seven places. Each takes one part; the two RAM slots both take RAM:

| Part | Where it sits | Comes out only after |
| --- | --- | --- |
| Motherboard | on the side wall of the case | the CPU, the fan, the RAM and the GPU |
| CPU | on the motherboard | the fan |
| Fan | on the CPU | – |
| RAM (two modules) | in the two RAM slots of the motherboard | – |
| GPU (graphics card) | in a slot of the motherboard | – |
| Hard drive | in a drive bay | – |

A part goes in only when the part that it sits on is in: the motherboard first, then the CPU, then the fan. The Hardware Puzzle keeps it too: the fan won't go in over its empty CPU socket; the hand rattles and a see-through ghost CPU shows in the socket for a moment (#384, which replaced the `any_order` exception of #312 and #314).

## A repair, step by step

1. Click the computer on the counter to focus it. The Workview looks at it. There, Left and Right move to the computer beside it on the counter; an arrow shows only when there is one on that side (Mascolls, #205).
2. In the Workview the computer stands, with a screwdriver on the counter beside it. Click the screwdriver: the computer switches off and tips onto its side, the side panel up, and a dashed outline of the screwdriver stays where it lay. The computer stays lying in every view until you click that outline, which works once the side panel is on with both screws in (#69, #76); then a click on empty space beside the computer stands it up too (Mascolls, #203). Its post-it stays on the front (#68). Click the panel's two screws: the screwdriver turns each one out. Then click the panel to lift it off; it leans against the back of the case (#79). A computer that is on does not open.
3. Click a part: it comes out, into your hand. You hold one part at a time: with a part in the hand, a click on another part shakes the held part, and the hand must be emptied first (Mascolls, #294); you see it held low on the right of the view, with its name, and BROKEN when it is broken (#67). A broken part shows how it is broken on its model: the dusty fan carries dust, and the overheating GPU a scorched heatsink, in the computer and in the hand (#90). Every broken part also looks darker and dirty, wherever it shows (Mascolls, #194).
4. With a part in your hand, you can click a place, or drag the part from your hand onto it (#74):
   - click its empty place: the part goes in;
   - click the mat in front of the computer, left or right of the screwdriver's outline: the part goes on top of the lower of the mat's two piles, turned with its long side from front to back so that it stays within the computer's own slot on the counter. A click on a pile takes its top part back into the hand;
   - click the trash can beside the work desk: the part goes in the trash (see "The trash can").
5. Get a new part from the storage room: turn left, click the storage door, and click the tray of that part on the parts desk. The trays never run out. With an unused part in your hand (one from storage that has not been in a computer), click its tray, or drag the part onto it, to put it back (#95). A part that was in a computer can't go back; it goes in the trash.
6. Put the new part in. Click the side panel behind the case to put it back on, screw its two screws in, click the screwdriver's outline to stand the computer up, and switch it on.

What the player can use now has a thin pulsing outline that follows its shape (a part, a screw, the side panel), and where the part in the hand can go shows a see-through ghost of it in its empty place. While the case is open, every other empty place shows a faint white ghost of the part that belongs there, through any part on top (#312). The one under the mouse turns light blue. Over a screw the screwdriver fades in and hovers until the click. A screw that can turn beats a yellow ring; an empty screw hole shows dark, beats the same ring and shows a ghost screw (Mascolls, #196). Only the computer that the player works on lies down; an open computer that they leave stands until they come back, so two computers never lie over each other.

## When the hardware is fixed

The problem names the broken part (Dust Overheat: the fan). The hardware is fixed when every place holds a part, none of them is broken, nothing is in the way or misplaced, and the side panel is on with its two screws in. The exception is an empty case (NO PARTS, the hat guy on day 6, #238): it runs with no parts at all, and opening it and closing it again, with the panel back on and its screws in, fixes it while it stays empty. Then the player tests it: connect the monitor cable and boot it to the Windows desktop. Once the desktop stays up, the post-it shows its check (#91). Until then, a fixed computer's post-it shows a dark orange exclamation mark and "Needs testing" in orange (Mascolls, #197, #198).

A computer switches on once its motherboard is in, and a missing part shows as it would on a real PC (Nevyn, 2026-11-23):

| Missing | What happens |
| --- | --- |
| Motherboard | Nothing: it doesn't switch on |
| CPU | The fans run; the monitor shows NO SIGNAL |
| Both RAM modules | The PC speaker beeps long beeps over and over; NO SIGNAL |
| Graphics card | The PC speaker beeps one long and three short; NO SIGNAL |
| Fan | It boots; after 5 s an alarm beeps, and at 8 s it switches itself off |
| Hard drive | The BIOS lists no disk and halts on DISK BOOT FAILURE |

One RAM module is enough: the BIOS then counts half the memory. The activist guy's computer is the exception: with one module, its BIOS passes, but Windows stops with "Not enough memory to start Windows 95." until it is switched off (Nevyn, #182). A computer's `Hardware.windows_needs_kb` sets the memory that its Windows needs.

A lying computer can be switched on again with its red button, even open (decided 2026-11-21), so the player can test a part, such as a RAM module, without screwing the panel on or standing it up. Nothing comes out or goes in while it runs, so the power button of an open computer that runs has the pulsing outline of what the player can use.

## Something in the way

A problem can leave something in the computer that doesn't belong there (`Problem.blocker`): the Nice lady's child's hamster lies on the fan. It lies on the part that it sits on, and that part doesn't come out until it is out. Click it: it comes into the hand, and goes in the trash; it never goes back in. The hardware is fixed only once nothing is in the way; the part under it is fine, so swapping it changes nothing.

## Tampered hardware

A problem can say that the customer tampered with the hardware (Hardware Puzzle, Hat Guy, day 5):

- **Misplaced pieces** (`Problem.misplaced`): a part lies askew on a place that doesn't take it. Its own place starts empty. The place under it still takes its own part, which goes in underneath, and a misplaced part goes straight from where it lies to its own place, so no part blocks another (Mascolls, #312). A part never goes into a place of another kind.
- **A missing part** (`Problem.missing_part`): one place that takes it starts empty, and no piece of it is anywhere; the player takes a new one from the storage. Hat Guy took his CPU (Mascolls may change which).

A computer with misplaced pieces rattles as it tips over or stands up, so the player hears that something is loose before opening it. When the side panel comes off, the misplaced pieces drop a few centimetres onto the case and the board, clunk, and lie still after about a second; only then can they be taken.

## The storage room

- A desk in the storage room holds one plastic sorting tray per part, with several of the part in it and a label with the part's name (#97).
- From the Left View, a click on the storage door goes to the **Storage View**, a close-up of the parts desk. Back returns to the Left View.
- The bottom-right blue bin on the wall above the desk is decoration: it doesn't take parts (Mascolls, #111).

## The trash can

Decided 2026-11-22: the trash keeps what the player throws away, so a misclick can be undone, and a broken part can be fished out again by mistake.

- A part thrown in the trash can lies in it, on top of the parts thrown before. The trash is never emptied, also not overnight.
- With an empty hand, a click on the trash can goes to the **Trash View**, a close-up that looks down into it. There, a click with a part or a printout in the hand throws it in. Nothing comes back out of the trash, and the can shows no highlight in this close-up (Mascolls, #301). Back returns to the Right View. While a click would throw something away (a part in the hand or a carried printout), the can's outline pulses like the Open sign (Mascolls, #296).
- While a printout is raised, a click on the can throws the printout away at once; the paper does not stay in the can, and a part in the hand stays there (Nevyn, #183).

## In the data and the code

- **`Part`**: a resource, one file per part in `Godot/parts/`: the name, the part that it sits on, and the 3D model. A place is a `Part` too (`Part.IDS`); a place whose `takes` names another part holds that part's pieces, as `ram_1` and `ram_2` hold `ram`. The computer mouse (`mouse.tres`) is a part too, but no computer has a place for it: the ceiling mouse drops it ([[Architecture]]).
- **`Problem`**: `broken_part`, the part that is broken. It is empty for a software problem. When several places take that part, as the RAM slots do, one of them, at random, holds the broken piece. `missing_part` and `misplaced` (place to part) say what the customer took out or put in the wrong places (see "Tampered hardware").
- **`Piece`**: one real part, which part it is, whether it is broken, and whether it is unused: from storage and never in a computer.
- **`Game`** keeps the piece in the player's hand. Each job keeps the parts in its places, its misplaced pieces by the place that each lies on, the parts on its mat, the side panel and its two screws. `Job.post_fault()` names the first missing part that stops the BIOS before a picture. `Job.hardware_fixed` follows from these, so it is never a second copy.
