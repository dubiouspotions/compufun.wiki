This page says how the game is put together and how content gets into it. The game is on [[Game Concept & Loop]] and [[Storyline]]. The code rules are in the repo: `AGENTS.md` and `docs/`.

## Goals

1. **You can edit everything in the Godot editor.** A room, a customer, a problem, a day: each one is a scene (`.tscn`) or a resource (`.tres`) that you open, change and save.
2. **A script or an agent can also edit everything.** `.tscn` and `.tres` are text files. A script can make the first version. After that, the file is the source.
3. **Merges stay simple.** One thing is one file. Two people who add two customers never touch the same file.
4. **The game runs the same on Windows, macOS and the web.**

## Three layers

| Layer | What it is | What is in it |
| --- | --- | --- |
| **UI** | Control scenes, drawn on top, sharp pixels | dialogue overlay, post-it, CompufunDB, Win95 desktop, F9 screen |
| **World** | 3D, low resolution, PSX look | the shop, the customers who walk in, the computer on the bench |
| **Data** | resources (`.tres`) | people, customers, problems, computers, days |

- The world renders at a low resolution with the PSX look. The game scales it up with sharp pixels.
- The UI is drawn on top of the world, at the full game resolution. The PSX look does not change the UI.
- The data says what happens: which customers come on which day, what they say, what is broken. Scenes read the data. The data does not know about the scenes.

## Screen and look

| Setting | Value | Why |
| --- | --- | --- |
| Game resolution | 1920 × 1080 (16:9), `canvas_items` stretch | The UI is drawn at this size. The Screen View shows the 1280 × 960 screen buffer 1:1 in it. |
| 3D resolution | 480 × 270, a quarter of the game resolution | PS1-like. The world container shrinks by a whole number (4 ×), so the pixels come out even. |
| Renderer | GL Compatibility (already set) | The web build needs it. It has no decals, no SDFGI and no volumetric fog. |

The PSX look is two small shaders in `Godot/shaders/`:

- `psx_world.gdshader`, on 3D materials: vertices snap to the pixel grid (the PS1 wobble), textures warp (affine mapping), and texels stay sharp. Large polygons warp the most, so split big floors and walls.
- `psx_post.gdshader`, on the 3D picture: a light vignette toward the corners, a 4 × 4 ordered dither, then fewer colours. The colours are either 32 steps per channel (15-bit, as on the PS1) or our palette (`original files/fade-grub.gpl`, 8 colours).

Each effect has a slider. A day can turn them up as the shop warps (see "Days and the warp").

## Rooms and views

A **room** is a 3D scene: `Godot/rooms/<room>/<room>.tscn`. The shop is the first room.

A **view** is a fixed point of view in a room: Main View, Left View, Right View, and the close-ups Workview, Screen View and CompufunDB. Each view is a `Marker3D` in the room scene, with the name of the view. To change a view, move its marker in the editor. One camera moves between the markers.

A **hotspot** is a thing that the player clicks: the computer on the counter, the monitor, the phone, the shelf. All hotspots use one scene, `hotspot.tscn` (an `Area3D` with a shape). Its inspector says what a click does: go to a view, or open a UI screen.

The **customer path** is a `Path3D` in the room, from the door to the counter. Draw it in the editor.

### Scripts that make rooms

A script can make the first version of a room, for example a greybox. Three rules:

1. The script writes the scene one time. After that, **the scene is the source**, and people edit it in the editor.
2. The script does not write over a scene that exists. (A re-run that deletes hand edits is the most expensive mistake.)
3. If a part must stay generated, for example shelves full of boxes, the script writes it to a child scene, `<room>_generated.tscn`. The room instances that child. The script can write the child again. It never writes the room.

## People and customers: the photo pipeline

We photograph ourselves. Each person gives two pictures:

1. **The portrait**: the cut-out picture of the customer in the dialogue overlay, visual-novel style. Every person is photographed in the same eight poses: `neutral`, `happy`, `angry`, `problem`, `thinking`, `irritated01`, `irritated02` and `irritated03`. Each line of dialogue picks one. The list is `Person.POSES` in the code.
2. **The face texture**: a square picture on the face of the 3D customer who walks from the door to the counter.

```mermaid
flowchart LR
  photo["photo (HEIC)<br>original files/"] --> cut["cut-out (PSD)<br>original files/"]
  cut --> portrait["portrait_pose.png"]
  photo --> face["face.png 64 x 64"]
  portrait --> person["person.tres"]
  face --> person
  person --> customer["customer.tres"]
  customer --> overlay["dialogue overlay (UI)"]
  customer --> body["customer body (3D)"]
```

The steps:

1. Take the photos: even light, a plain wall, one photo straight to the camera (for the face) and one photo for each pose.
2. Put the original photos in `original files/`, outside Godot. Godot cannot import HEIC.
3. Cut out each pose in an image editor (PSD next to the photo). Export a PNG with a transparent background, about 300 px high: `Godot/people/<name>/portrait_<pose>.png`.
4. Crop the face, from the eyebrows to the chin, to 64 × 64 px: `Godot/people/<name>/face.png`.
5. In Godot, make `person.tres` in the same folder (a `Person` resource) and drag the pictures into it.

Do not colour the photos by hand. The `psx_post` shader puts the palette and the dither on the portraits too, so all photos match the game. A palette change then changes every portrait.

One **person** can play many **customers**. We are five people, and the game has more customers than that.

The **customer body** is one 3D model for all customers (from Meshy, `.glb`). The face texture goes on a flat square on the head bone, so it moves with the walk. (The Compatibility renderer has no decals.) The square uses the PSX world shader, so it looks like part of the room. If the 3D body is too much work, the fallback is the portrait itself as a flat cut-out (`Sprite3D`) that walks in.

## Content data

The data is Godot resources. Each type is a script with `class_name` and `@export` fields, so the inspector shows the fields. Each thing is one `.tres` file.

| Resource | One file per | What it holds | Folder |
| --- | --- | --- | --- |
| `Person` | photographed person | the name, the portraits (one per pose), the face texture | `Godot/people/<name>/` |
| `Customer` | customer | the person, the name in the game, the conversations, the computer, the problems | `Godot/customers/` |
| `Conversation` | conversation | an id, the lines (text and portrait pose) | in the `Customer` file |
| `Problem` | problem | the post-it text, the symptoms, the fix (hardware or software), the CompufunDB entry | `Godot/problems/` |
| `Computer` | computer that a customer brings | the 3 hardware parts, Cambion or not, the Win95 setup (see below) | in the `Customer` file |
| `Day` | day of the week (1 to 7) | the customers in order, the warp of the day | `Godot/days/` |

Rules:

- **CompufunDB is made from the problems.** Each `Problem` holds its own CompufunDB entry, and the CompufunDB screen lists them. So the database text is never a second copy that can be out of date.
- **The dialogue** is a list of `Conversation`s in the `Customer` file. Each one has an id that is unique in that customer, for example `arrive`. The customer says the lines, one at a time. The player has no replies yet: they come with the choices, flags and branches. The counter plays the conversation `arrive`. Which conversation plays in which situation (the day, the phone, flags) comes next.
- **The Dialogue tab** in the Godot editor (`addons/dialogue_editor/`) lists every customer and its conversations, so you can read and edit all the text in one place. It saves the same `Customer` files as the inspector. It works only in the editor, because an exported game cannot write its own files.
- **Text that the player reads is in the data**, not in the scenes or the code.
- **The days are the one shared list.** The person who owns the story edits the `Day` files. Everyone else adds customers and problems as new files.

## Days and the warp

The game is one week, day 1 to day 7 ([[Storyline]]). Each `Day` has a **warp** value from 0 to 1: how far Win95 "Cambion" has changed the shop.

- The warp drives the PSX look: fewer colours, more wobble.
- In the room, a `Warp` node shows its children only when the warp is at or above its own `from` value. You put the Win95-ified props under it in the editor, and the shop changes day by day without code.
- After day 7, if the player did nothing, the game ends with the bluescreen.

## The UI

Each UI screen is a Control scene in `Godot/ui/`: the dialogue overlay, the post-it, CompufunDB and the F9 screen. You change the layout in the 2D editor. One theme (`ui/theme.tres`) holds the fonts and colours.

### Win95 interface: a placeholder here

Another developer designs and builds the Win95 interface ([[Win95 interface]]). This page only says where it plugs in:

- **Where:** `win95/desktop.tscn` (1280 × 960) runs in its own `SubViewport`. One desktop shows in two places:
  - **On the 3D monitor, always.** The screen material of the monitor uses the texture of that viewport, so the desktop is live in the room and gets the PSX look.
  - **In the Screen View, 1:1.** The camera moves until the monitor fills the screen. Then a `SubViewportContainer` in the UI layer shows the same viewport at full size, sharp. The container passes the mouse and the keys to the desktop.
- **Why two displays:** the 3D picture is 480 × 270, so the desktop on the 3D monitor has a small fraction of its pixels. You cannot read its text there or click it with precision.
- **In:** the `Computer` that the keyboard cable is connected to. Its Win95 setup is a `Win95Setup` sub-resource (`win95/win95_setup.gd`): the palette, the wallpaper, the desktop icons and the files on drive C (`Win95File`), the emails (`Email`), the installed apps and the sound settings. A `ComputerState` node boots from a copy of it, so the running desktop never changes the `.tres`.
- **Out:** a signal when the player fixes a software problem, with the problem.
- **For the Win95 developer:** the desktop runs inside a viewport, not in the window. Use the size of its own viewport, not the window size, and do not use OS dialogs. The viewport embeds sub-windows, so menus and popups stay inside the desktop.

Until it exists, `win95/desktop.tscn` is a stub with one "Fix" button that sends that signal.

Two details for the code: the desktop viewport updates always, also when the Screen View is closed, so the 3D monitor stays live. `main.tscn` gives the monitor the texture at the start, because a `ViewportTexture` in `shop.tscn` cannot point to a viewport in another scene.

## The game state and the loop

Several computers can be in the shop at the same time (decided in #12):

- **At most 3 customers a day.**
- **At most 4 computers on the counter.** A computer can stay overnight, so the counter can hold more computers than today's customers.
- **No cart.** The computers wait on the counter.
- **The customer leaves** when the conversation is done, and comes back when the player calls.
- **The player focuses one computer at a time** for a hardware fix.
- **A software fix goes through the bench screen and the keyboard cable.** The player moves them to a computer on the counter (#16).

One autoload, `Game`, holds the state that the whole game shares: the day, the warp, the computers on the counter (each with its customer, its problem and its post-it, ticked or not), the computer in focus, the computer that the cable is connected to, the phone (on a call or not), the current view and the story flags. All other state is in the scenes.

| Step ([[Game Concept & Loop]]) | What does it |
| --- | --- |
| 1. A customer enters | the room moves the customer along the path; the dialogue overlay opens |
| 2. The customer leaves the computer on the counter, with the post-it, and goes | the room puts the computer in a free place on the counter; the post-it shows the `Problem` text |
| 3. The player checks CompufunDB | the CompufunDB screen, in the Right View |
| 4. The player fixes a computer: hardware (focus it, Workview) or software (connect the screen and cable to it, Screen View) | the Workview or the Win95 desktop tells `Game`; the player ticks that computer's post-it |
| 5. The player calls the customer | the phone works only with a ticked post-it; CompufunDB is offline during the call (the land-line cuts the modem); the customer comes back and takes the computer |

The `Game` state is also what the F9 report saves.

## F9: feedback

Press **F9** anywhere in the game. On a Mac laptop, press **fn+F9**.

1. The game stops and shows a screenshot.
2. Drag a box around the thing that you mean. You can drag more than one box. Ctrl+Z (Cmd+Z) removes the last box.
3. Type a note.
4. Choose **Bug** or **Idea**. Esc cancels.

The game saves one folder per report, with the time and your name: `feedback/2026-11-21_14-05-33_pierre/`.

- `shot.png`: the screenshot, with the boxes on it.
- `report.json`: the note, the kind, the boxes, the `Game` state (day, customer, problem, post-it, view), the room, the camera, the open UI screens, the git commit and the OS. For each box, it also holds the node under the box (the hotspot or the UI control), so we know which thing you meant.

Where the folder goes:

- A run from the editor writes it in the repo, in `feedback/`. Commit it. Each report has its own folder, so reports never cause a merge conflict.
- An exported game writes it to its user folder and shows the path. Send us the folder.

From a report to a task: a report becomes an issue on the [Human error board](https://github.com/orgs/dubiouspotions/projects/4), with the label `feedback` and a link to the report folder. You or your agent make the issue.

## Folders

```
Godot/
  main.tscn          the game: the world viewport, the UI layer, the F9 layer
  game.gd            the Game autoload
  shaders/           psx_world.gdshader, psx_post.gdshader
  rooms/shop/        shop.tscn, storage.tscn (the storage room), outside.tscn, their meshes and textures
  people/<name>/     person.tres, portrait_<pose>.png, face.png
  customers/         one .tres per customer, customer_body.tscn
  problems/          one .tres per problem
  days/              day_1.tres to day_7.tres
  ui/                dialogue overlay, post-it, CompufunDB, F9 screen, theme.tres
  win95/             the Win95 interface (the Win95 developer's folder)
  addons/dialogue_editor/  the Dialogue tab in the editor
feedback/            the F9 reports (outside Godot, so Godot does not import them)
original files/      the source files: photos, PSD, palettes
```

The main scene:

```
Main (Node)
├─ World (SubViewportContainer, psx_post material, 4 × shrink)
│  └─ SubViewport (480 × 270)
│     └─ the room (shop.tscn); its monitor shows the Desktop texture
├─ UI (CanvasLayer)
│  ├─ the UI screens
│  └─ ScreenView (SubViewportContainer, visible only in the Screen View)
│     └─ Desktop (SubViewport 1280 × 960, updates always, embeds sub-windows)
│        └─ win95/desktop.tscn
└─ Feedback (CanvasLayer, on top of everything)
```

## Who edits what

- **One thing, one file.** To add a customer, add a file. Do not add it to a list in a shared file.
- **Split the shop.** The shop scene is big and everyone wants it. Make each group of furniture or props its own scene, and instance it in the shop. Say on Discord before you edit `shop.tscn`.
- **Hot files:** `project.godot` and `main.tscn`. Pull just before you change them, and push just after.
- **The rest** (Windows and macOS setup, file names, merge conflicts) is in the repo: `docs/working-together.md`.

## Decisions to make

1. **Customers in 3D?** The README says customers are 2D cut-outs only. This page suggests both: a 3D body with the face texture walks in, and the portrait shows when they talk. The fallback is a flat cut-out that walks in.
2. **Decided:** the game runs at 1920 × 1080, the 3D at a quarter of that (480 × 270), and the screen buffer is 1280 × 960 (see "Screen and look").
3. **Palette:** Fade Grub (8 colours) on everything, only on the portraits, or 15-bit colour?
4. **Names:** one name for each thing, in the code and the docs. Suggestions: **counter** (not desk or working desk), **CompufunDB** (not Company Database or BBS), **portrait** (not person card), **Compufun** (the spelling).
5. **Decided:** the dialogue is our own `Conversation` resources in the `Customer` file, with our own Dialogue tab in the editor, and no addon (see "Content data").
6. **F9:** only Bug and Idea?
7. **Decided:** the 3D monitor shows the live Win95 desktop as a viewport texture (see "Win95 interface: a placeholder here").
8. **Save game:** do we save between days, or does a play-through take one sitting?
9. **Several computers (#12, #16, #27):** the loop above is decided. Still open: how the player picks the computer in focus; when the next customer comes in; what a computer left overnight means (does its customer come back the next day?); where the bench screen stands, what it shows with no computer connected, and how the player connects the cable.
10. **The home of this page:** the wiki keeps the design and the "how to add content" steps. The repo `docs/architecture.md` keeps the code layout and links here. Then one fact has one home.
