How to plan who comes on which day, and write what they say, in the **Story Lab** inside the running game. You don't need git or the Godot editor. The design behind it is on [[Architecture]].

## Before you start

1. Double-click `Play HumanError` (macOS) or `Play HumanError.bat` (Windows). It gets the latest version and starts the game.
2. Press **F4** (Cmd+4 on a Mac). The Story Lab opens over the game, and the game pauses. F4 or Esc closes it.

## Words you will meet

| Word | What it means |
| --- | --- |
| **Errand** | One visit: a customer comes in on a day, usually with a computer that has a problem. |
| **Brief** | What a visit or a conversation is for, in plain words. Write it before the lines. |
| **Conversation** | What is said at one moment of the visit: the **drop-off**, the **pick-up**, or when you **phone** them. |
| **Choice** | Something the player can say. It shows as a button under the customer's line. |
| **Mood** | How the customer says a line: it picks their photo and their voice. |
| **Flag** | A fact of the story that the game remembers, such as `skater_cambion`. |
| **Draft** | Your change. It stays on your computer, and the game plays it, until you send it. |

## The week

To read the week without the game, open [[The Week]]: the same week as one page, rebuilt from the game on every change.

Each column is a day: its weather, how far Cambion has warped the shop, and its errands in order. Each card shows the customer, the problem and two dots: the brief, and the drop-off conversation. A red number lists what is still missing; hover it to read it.

- **Click a card** to open the errand below.
- **Drag a card** to another day or place. Drop it on another card to make the two alternatives: the first whose condition fits comes (day 7 evening).
- **+ Errand** adds a visit at the end of a day.
- **Click a day's header** to set its weather, warp, notes and the corruption signs that start at closing.

## An errand

On the left: **What this visit is for** (the brief), the **problem** (with its post-it text and repair steps), whether the customer **leaves** their computer, brings **none**, or only **shows** it, and **Comes when** (empty means always).

On the right, a tab per conversation. **+** adds a drop-off, pick-up or phone conversation.

### The graph

The customer's lines are white boxes, the player's choices teal boxes, as in Figma.

- **Double-click** a text to edit it. Enter or a click outside keeps it; Esc throws it away.
- The face next to a line is its mood: click it to pick another, and press **▶** to hear the line.
- **+ line** adds a line to that box. **+ choice** adds a player choice under it. **+ answer** gives a choice another answer that plays only when a flag is set. **+ go on below** adds what is said after a list of choices, where the branches meet again.
- The mark on a choice says what happens after its answer: **-** goes on below the list, **+** shows the same list again (for questions the player can ask in any order), **end** ends the conversation.
- Chips show conditions ("only if: ...") and the flags a line sets ("sets: ..."). Click one to change it.
- The trash icon deletes a line or a box.

### The text

**Text** shows the same conversation as a script. It is quicker for typing a lot at once. The format is in the repo, `docs/dialogue.md`. Mistakes are marked in red on their line, and nothing breaks: the game keeps the last version that worked.

### Play

**Play** jumps the game to this errand and plays the conversation in the real dialogue box, with the voices. Esc or F4 brings you back to the Lab.

## Problems

**Problems** at the top lists every computer problem. "Not built yet" means a developer still has to make the repair work in the game. Open one to edit its **post-it** (what the customer says is wrong), its **symptoms** (every complaint this cause can bring, worded as other problems word it, which the player searches CompuFunDB for), its **cause** (what CompuFunDB calls it, such as "Clogged CPU fan", on its list of causes and on the fix it prints), its **checks** (what a working computer does, such as "Boots from C:", and how each fails in the game; the player ticks those that pass, which rules out the causes that need them to fail), the **hardware** and **software steps**, and **notes**. **+ Problem** starts a new one; a developer builds it from what you write.

In an errand, pick its problem from the list, and **Edit problem** opens it here.

## Send your work

Your changes are drafts on your computer; **Drafts** lists them, and you can throw one away there. When you're happy, press **Send**, write a line about what you changed, and send. It becomes a GitHub issue, like F9, and someone on the team puts it into the game. Your drafts disappear by themselves once the game has them.

If someone changed the same errand in the meantime, the Lab shows both versions and asks which to keep.

## The bible

**Bible** at the top holds the story's prose that the game doesn't read: the lore, the cast, the end. Edit it like the rest; it is sent with your drafts.
