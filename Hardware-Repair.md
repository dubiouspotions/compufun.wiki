This page says how the player repairs hardware: open the computer, take parts out, put parts in. The loop is on [[Game Concept & Loop]], the problems are on [[Computer Problems]], and the code is on [[Architecture]].

Decided with Pierre on 2026-11-21: five parts, the real order, old parts go in the trash, one part in the hand, and screws on the side panel and the parts.

## The parts

Every computer has five parts, one in each place:

| Part | Where it sits | Comes out only after | Screws |
| --- | --- | --- | --- |
| Motherboard | on the side wall of the case | the CPU, the fan and the GPU | 4 |
| CPU | on the motherboard | the fan | – (clips in) |
| Fan | on the CPU | – | – (clips in) |
| GPU (graphics card) | in a slot of the motherboard | – | 1 |
| Hard drive | in a drive bay | – | 2 |

A part goes in only when the part that it sits on is in: the motherboard first, then the CPU, then the fan.

## A repair, step by step

1. Click the computer on the counter to focus it. The Workview looks at it.
2. In the Workview the computer lies on its side, the side panel up. Switch it off with its red button. Click the panel's two screws: a screwdriver turns each one out. Then click the panel to lift it off. A computer that is on does not open.
3. Unscrew a part's screws, then click the part: it comes out, into your hand. You hold one part at a time; a label at the bottom of the screen says which.
4. With a part in your hand, you can:
   - click its empty place: the part goes in;
   - click the mat beside the computer: the part lies there until you take it again;
   - click the trash can under the work desk: the part is gone.
5. Get a new part from the storage room: turn left, click the storage door, and click the box of that part on the parts desk. The boxes never run out.
6. Put the new part in and screw it in. Press **Put the side panel on** in the Workview panel, screw the panel's two screws in, and switch the computer on.

What the player can use now has a yellow outline (a part, an empty place, a screw, the side panel, the mat), and the one under the mouse turns light blue. Over a screw the screwdriver fades in and hovers until the click. Only the computer that the player works on lies down; an open computer that they leave stands until they come back, so two computers never lie over each other.

## When the hardware is fixed

The problem names the broken part (Dust Overheat: the fan). The hardware is fixed when every place holds a part, none of them is broken, every screw is in, and the side panel is on. Then the player ticks the post-it, as before.

A computer with an empty place does not switch on.

## The storage room

- A desk in the storage room holds one box per part. Each box shows its part on top, so it needs no label.
- From the Left View, a click on the storage door goes to the **Storage View**, a close-up of the parts desk. Back returns to the Left View.

## In the data and the code

- **`Part`**: a resource, one file per part in `Godot/parts/`: the name, the part that it sits on, where its screws are (`screw_points`) and the 3D model.
- **`Problem`**: `broken_part`, the part that is broken. It is empty for a software problem.
- **`Piece`**: one real part, which part it is and whether it is broken.
- **`Game`** keeps the piece in the player's hand. Each job keeps the parts in its places, their screws, the side panel and its two screws, and the parts on its mat. `Job.hardware_fixed` follows from these, so it is never a second copy.
