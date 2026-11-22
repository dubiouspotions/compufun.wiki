How to plan who comes on which day, and write what they say, in the Godot editor. No code: everything here is clicking, typing and saving. The design behind it is on [[Architecture]].

## Before you start

1. Get the latest version of the game (pull in GitHub Desktop, or double-click `Play HumanError`).
2. Open `Godot/project.godot` in Godot 4.7.2.
3. Two tabs at the top of the editor are yours: **Dialogue** and **Week**. They sit next to 2D, 3D and Script.

## Words you will meet

| Word | What it means |
| --- | --- |
| **Errand** | One visit: a customer comes in on a day with a computer that has a problem. |
| **Conversation** | What a customer says at one moment: when they arrive, when they pick up their computer, or when you phone them. |
| **Choice** | Something the player can say. It shows as a button under the customer's line. |
| **Reply** | What the customer answers to a choice. A reply can offer new choices, and so the conversation grows into a tree. |
| **Flag** | A fact of the story that the game remembers, such as `skater_cambion` ("the skater told us about Cambion"). A flag is on or off. |
| **Condition** | When something may happen: on which days, which flags must be on ("Needs flags") and which must be off ("Not with flags"). Empty means always. |
| **Warp** | How far Cambion has changed the shop on a day, from 0 to 1. |

## The Week tab: who comes when

[[images/dialogue-guide/week_tab.png|alt=The Week tab]]

Each column is a day.

- **Warp:** how much the shop has changed that day.
- **Sets flags at start:** flags that switch on when that day begins, whatever the player does. Use it for things the calendar decides, such as a corruption sign: `sign_logo_blue` turns the logo blue from that day. The **+** button lists every flag and sign that the game already knows, so you can pick one instead of typing it.
- **Sets flags at closing:** flags that switch on when the player closes the shop that day, and stay on. Use it for a sign that lasts the rest of the week, such as `sign_logo_blue` at the closing of day 3.
- **The list** is the day's errands, in the order the customers come in: the customer, then the problem of their computer.
- **Drag** an errand up or down to change the order, or onto another day to move it.
- **Problem of the selected...:** click an errand, then pick its problem here. A customer can come back on another day with a different problem: add them to that day and pick the new problem.
- **Add customer...** adds an errand at the end of the day. A day takes at most 3.
- **Double-click** an errand to open that customer in the Dialogue tab.
- **Save** (or Ctrl+S) writes the days.

Below the days:

- **The flag table** lists every flag, what switches it on (**Set by**) and what reacts to it (**Checked by**). Yellow means something is missing: a flag that nothing sets, or that nothing checks, is usually a typo.
- **Missing links** lists what doesn't connect yet, in plain sentences: a choice without an answer, a customer who comes on a day where they have nothing to say, a flag that nothing sets. "None." means the week holds together.

## The Dialogue tab: what they say

[[images/dialogue-guide/dialogue_conversation.png|alt=The Dialogue tab with a conversation tree]]

From left to right:

1. **Customers.** Pick one.
2. **The customer:** their name, their **Voice**, and their **conversations**. When the moment comes, the game plays the *first* conversation from the top whose condition fits, so put the special ones (only on day 4, only with a flag) above the general one. **Up** and **Down** reorder them; type an id and press **Add** for a new one.
3. **The tree** of the picked conversation, with the editor of the picked row below it. Drag the bar between them to give the tree more room.

In the tree:

- The top row is the **conversation** itself: its first lines.
- `>` rows are **choices**: what the player can say.
- `-` rows are **replies**: what the customer answers.
- Text in `[brackets]` is the row's condition and the flags it sets, such as `[needs skater_new_windows, sets skater_cambion]`.

Click a row to edit it below the tree.

### The conversation row

- **Plays on:** `ARRIVE` (they bring the computer), `PICKUP` (they come for it) or `PHONE` (you call them).
- **Only once:** it plays the first time only.
- **Effect:** a voice effect for every line, such as a Cambion glitch.
- **Days**, **Needs flags**, **Not with flags:** when it may play.
- **Sets flags:** what switches on when it starts.
- **Lines:** what the customer says, in order. Each line has a **pose** (the photo that shows), an effect (leave it on "Conversation's" for the conversation's effect) and **Play** to hear it.
- **Add a choice for the player** starts the tree.

### A choice row

[[images/dialogue-guide/dialogue_choice.png|alt=Editing a choice]]

- **The player says:** the text on the button.
- **Ends the conversation after the reply:** the customer goes after answering, as with "OK, leave it with me."
- **Offered when:** the button shows only when this fits. Empty means always.
- **Add a reply:** a choice can have several replies. The first one from the top whose condition fits is the one the customer says. Put the special answers first and end with one that has no condition.

### A reply row

[[images/dialogue-guide/dialogue_reply.png|alt=Editing a reply]]

- **Plays when:** the condition of this answer.
- **Sets flags:** what switches on when the customer says it.
- **Lines:** what the customer says.
- **Add a choice for the player:** the next branch of the tree, under this answer.

**Up**, **Down** and **Delete** move or remove the picked choice or reply.

## From paper to the tree

A sketch like this:

```
Skater: "Hey. Is this the computer place?"
  You: "Nice board."             -> "Thanks, dude!"
  You: "So, what's your problem?" -> "My computer turns off. It gets warm."
      You: "When did it start?"   -> "Right after I got the new Windows."   (remember: new_windows)
      You: "Did you install anything?"
            if new_windows        -> "Oh yeah. Cambion."                     (remember: cambion)
            otherwise             -> "Nah, nothing."
                You: "Not even Windows?" -> "Oh... right. Cambion."          (remember: cambion)
      You: "Cambion?"  (only after: cambion) -> "It's the rad one."
      You: "OK, leave it with me."  (ends)   -> "Thanks, man!"
```

becomes this tree:

1. The conversation's line: "Hey. Is this the computer place?"
2. Choices under it: "Nice board." and "So, what's your problem?", each with its reply.
3. Under the reply to "So, what's your problem?": the choices "When did it start?", "Did you install anything?", "Cambion?" and "OK, leave it with me.".
4. "When did it start?" has one reply, which **Sets flags** `skater_new_windows`.
5. "Did you install anything?" has two replies. The first **Needs flags** `skater_new_windows` and sets `skater_cambion`; the second has no condition, and offers the choice "Not even Windows?".
6. "Cambion?" is **offered when** it **Needs flags** `skater_cambion`.
7. "OK, leave it with me." has **Ends the conversation** ticked.

In the game it looks like this. The customer's line stays in the box, and your choices come under it once they have finished talking:

[[images/dialogue-guide/game_greeting.png|alt=The greeting with the first choices]]

[[images/dialogue-guide/game_problem.png|alt=The problem, with the questions about it]]

A reply without choices of its own goes back to the list it came from. A deeper list gets a "Something else..." button to go back up, and the first list gets "That's all, thanks." to let the customer go, unless a choice in that list already ends the conversation:

[[images/dialogue-guide/game_followup.png|alt=A follow-up question, with the way back]]

## Recipes

- **An option that shows only after the customer said something:** the reply sets a flag; the choice needs that flag.
- **A different answer depending on what happened:** give the choice two replies. The top one needs the flag; the bottom one has no condition.
- **Something to ask only once:** the reply sets a flag; the choice is **Not with** that flag. (Choices you already picked turn grey but stay clickable.)
- **A customer who comes back with a new problem:** in the Week tab, add them to the later day and pick the new problem. In the Dialogue tab, give them an `ARRIVE` conversation with **Days** set to that day, above their general one.
- **Something that happens on a day, whatever the player does:** put the flag in that day's **Sets flags at start** in the Week tab.
- **A corruption sign:** set its flag (`sign_...`) from a day or from a reply. The **+** menu lists every sign by what it does.
- **Small talk before the problem:** chitchat choices whose replies have no choices of their own; the player comes back to the list, then picks "So, what's your problem?".

## In the game

- A click anywhere (or Enter) shows the rest of a line that is typing out, then goes to the next line. A line also goes on by itself a moment after the voice ends.
- Choices wait for the player. The picked one lights up, the others fade, then the customer answers.
- Choices show at the counter (arrivals and pickups). The phone doesn't show them yet.

## Check your work

1. **Save** in the tab (Ctrl+S).
2. Look at **Missing links** in the Week tab. It should say "None."
3. Play the game (F5). The debug menu (**F2**) has **Presets** that jump to a moment, such as "Skater bro at the counter", and its **Game** tab shows and changes the flags.
4. Ask Claude to "run the story check" or "show me the skater's conversation as an outline": it reads the same tree and can fill in what is missing.

## Share your work

In GitHub Desktop, commit the files you changed: the customers in `Godot/customers/` and the days in `Godot/days/`. When **Play** made a new voice file, commit the new files in `Godot/voices/` too. Then push. If Godot changed other files that you didn't mean to change, ask before you commit them.
