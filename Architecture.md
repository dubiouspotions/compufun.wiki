This page says how the game is put together and how content gets into it. The game is on [[Game Concept & Loop]] and [[Storyline]]. The code rules and the code layout are in the repo: `AGENTS.md`, `docs/architecture.md` and `docs/`.

## Goals

1. **You can edit everything in the Godot editor.** A room, a customer, a problem, a day: each one is a scene (`.tscn`) or a resource (`.tres`) that you open, change and save.
2. **A script or an agent can also edit everything.** `.tscn` and `.tres` are text files. A script can make the first version. After that, the file is the source.
3. **Merges stay simple.** One thing is one file. Two people who add two customers never touch the same file.
4. **Web first.** The web build on itch.io is the main target. The game also runs on Windows and macOS.

## Three layers

| Layer | What it is | What is in it |
| --- | --- | --- |
| **UI** | Control scenes, drawn on top, sharp pixels | dialogue overlay, post-it, the sharp screens in the Screen View and CompuFunDB, F9 screen |
| **World** | 3D, low resolution, PSX look | the shop, the customers who walk in, the computer on the bench |
| **Data** | resources (`.tres`) | people, customers, problems, computers, days |

- The world renders at a low resolution with the PSX look. The game scales it up with sharp pixels.
- The UI is drawn on top of the world, at the full resolution of the window. The PSX look does not change the UI.
- The data says what happens: which customers come on which day, what they say, what is broken. Scenes read the data. The data does not know about the scenes.

## Screen and look

The game draws three pictures, called buffers, and puts them together in the window.

| Buffer | Size | What it shows |
| --- | --- | --- |
| **Main buffer** | the window, at full resolution (design size 1920 × 1080) | the world buffer scaled up, the UI on top, and in the Screen View and CompuFunDB the sharp screen buffer on the 3D monitor |
| **World buffer** | 480 × 270, fixed | the 3D room with the PSX look |
| **Screen buffer** | 640 × 480 (VGA), fixed, one per monitor | the bench screen: the Win95 desktop of the customer's computer; the work computer: CompuFunDB in DOS |

```mermaid
flowchart LR
  screen["screen buffer<br>640 x 480<br>Win95 desktop"] -->|texture on the 3D monitor| world["world buffer<br>480 x 270<br>3D, PSX look"]
  world -->|scaled up, 4 x in 1080p| main["main buffer<br>the window<br>UI on top"]
  screen -->|Screen View: on the 3D screen, 2 x in 1080p| main
```

- **The main buffer** renders at the resolution of the window. The UI is drawn here, so its text is sharp. Godot's stretch mode `canvas_items` scales the UI to other window sizes.
- **The world buffer** has a fixed size, so the PSX feel is the same in every window. The main buffer scales it up with sharp pixels: 4 × in 1080p, 8 × at 4K. In a window where the scale is not a whole number, the pixels are a little uneven, or we add black bars.
- **The screen buffer** has the size of the Win95 desktop. Each monitor that the player zooms into has one, and one `ui/screen_view.tscn` that shows it; its inspector says which monitor and which scene runs in it. In the close-up, the main buffer lays a sharp copy of it over the screen of the 3D monitor, at a whole-number scale: 2 × in 1080p, 4 × at 4K. A window that is too small scales it down.
- **For now we design for a 1080p window.** Other window sizes and the size of the itch.io frame come later.
- **Renderer:** GL Compatibility (already set). The web build needs it. It has no decals, no SDFGI and no volumetric fog.

The PSX look is two small shaders in `Godot/shaders/`:

- `psx_world.gdshader`, on 3D materials: vertices snap to the pixel grid of the world buffer (the PS1 wobble), textures warp (affine mapping), and texels stay sharp. Large polygons warp the most, so split big floors and walls. With `world_uv` on, the texture follows the world, so boxes of any size tile the same; `uv_scale` sets the repeats per metre.
- `psx_post.gdshader`, on the world buffer only: a light vignette toward the corners, a 4 × 4 ordered dither, then fewer colours. The colours are either 32 steps per channel (15-bit, as on the PS1) or our palette (Fade Grub, 8 colours).

Each effect has a slider. A day can turn them up as the shop warps (see "Days and the warp").

The shop's monitors, the bench screen and the work computer (CompuFunDB), have the **CRT look** of a mid-90s office VGA monitor: a gentle curve, faint scanlines, a fine shadow mask, glow, slight convergence error and a bluish 9300 K white. The Screen View uses the look `subtle_vga`; the 3D bench screen uses `world_monitor`, which bends more, so the curve shows from a distance. The Screen View starts its zoom with the 3D screen's curve and relaxes to its own. The mouse follows the curve, and the shader draws the desktop's cursor into the picture. Each monitor has its own **tube**. It is on when the game starts and has no power button. It locks onto a running computer's signal with a relay click and a rolling picture, and loses it with a tear; the work computer's tube is always locked. A lit tube also lights the desk in front of it: a soft bluish spot light on each monitor follows the tube's warm-up and collapse, brighter with a picture than with "No signal" (#119). Each look is a ShaderMaterial in `Godot/shaders/crt_looks/` with a slider per effect; the details are in `docs/crt.md`.

## The placeholder build

The first build tested the structure and the loop with grey boxes. The placeholder build keeps that structure and starts the look. The team still decides the final art.

- **3D:** placeholder models made from simple shapes: the counter, CRT monitors, PC towers, keyboards, the phone, the shelf, the desks, the door and a low-poly customer who walks in. The customer's upper body is a **photo relief** of one portrait (`customers/photo_relief.gd`), the neutral one unless the person's `relief_pose` names another: the photo on the front, bulging towards the middle of its outline, and the person seen from behind (`back.png`) on the back, so the customer looks like the photo from every side. Where front and back meet at the outline, both fade into one shared colour, so the edge shows no seam. The arms are the photo's, so they hang stiff, and a customer carries a computer in front of them. A portrait cut at the chest stands on the modelled torso. The trousers are one straight low-poly mesh that bends at the hips, in the customer's colour. To go back, untick `photo_relief` on `customers/customer_body.tscn`; the F2 World tab's "Photo relief customers" box switches it while the game runs, to compare. With it off, or for a person with no portrait, the modelled body shows instead: the face photo on the face, the shirt of the neutral portrait, and a hat prop (#56) and a neckwear prop (the activist's scarf, #120) on the `Customer`. The photo relief shows the portrait's own hat and scarf instead. Each prop is its own scene in `Godot/props/`, used again wherever it appears.
- **Textures:** small basic textures (64 × 64 px or less) in `Godot/materials/textures/`. Each surface has one shared material in `Godot/materials/`. To change a surface, replace its PNG and keep the name.
- **The PSX look is on:** the world buffer is 480 × 270, every surface uses `psx_world`, and `psx_post` cuts the colours to 32 steps per channel with a dither.
- **No labels on things.** The mouse cursor turns into a hand over a hotspot.
- **The door and the room sound:** the shop's door is a swing door on a spring hinge. It stands shut, and while the shop is closed (in the morning before opening, at night and at the end) it is locked shut (#103); while the shop is open, a customer pushes it open away from them (in from the street, out from the shop), and the door closer swings it back past shut and back until it rests. Sound follows the rooms: two zones (`rooms/shop/sound_zones.tscn`) send a 3D sound in the street to the Street bus and one in the shop into the Room reverb. The street, the city ambience too, is near silent and muffled while the door is shut, and opens up as the door swings open.
- **The back alley:** the shop windows and the door show a back alley: asphalt with puddles, a dumpster, boxes, lantern lamp posts that light up at night, a low garden wall with a hedge, trees behind it, and the backs of other buildings. Customers walk in along the alley.
- **Day and night, and rain:** see "Days and the warp". The debug menu (F2) changes them.
- **Loading:** the boot splash shows the red CompuFun sign; then the loading screen draws the black logo in on white, its outline with the ink close behind, as the game loads. 0.5 s after the logo is complete, "a dubious potions game" fades in under it over 0.75 s (`byline`). Then the game starts underneath, and 1.5 s after the byline is in (`byline_seconds`), the byline fades out as the letters turn into windows onto the shop, and the paper zooms in through the middle of the logo, centred on the screen, until the shop fills it. The letters take 1.6 s to turn see-through (`reveal_seconds`), and the zoom starts 0.13 s after that (`zoom_after_seconds`, 1.73 s from the start of the fade), very gently, and goes faster and faster, at a steadily growing speed, over 2.55 s (`zoom_start_speed`, `zoom_seconds`); from 70 % of its time the speed grows 3 times as steeply, a last push into the logo (`zoom_boost_from`, `zoom_boost`). It zooms until the logo's ink covers every pixel of the screen, for any window shape, and only then the paper goes, with no fade, so no white shows. The CompuFun jingle (`sounds/compufun_jingle.ogg`) plays from the first frame, and the ink follows its sung syllables: "Com", "pu" and "Fun" each fill in black as they are sung (`draw_keys` on the loading screen). The ink follows the jingle as the player hears it; without sound (a browser before the first click) it follows the clock.
- **The perspective:** each view has its own field of view in the inspector of its view marker: 50° for the room views, 40° to 50° for the close-ups.
- **UI:** Godot's default theme with plain panels. The dialogue still shows a PORTRAIT box.
- **Content:** one day with one customer for each problem on [[Computer Problems]] (two in the game now). The names and the lines of the customers are samples.
- **Not in it yet:** the warp beyond the Pipedream (see "Days and the warp"), and the portraits in the dialogue. The Workview has no panel: the screwdriver beside the computer and its dashed outline do the work, as [[Hardware Repair]] says.

## Rooms and views

A **room** is a 3D scene: `Godot/rooms/<room>/<room>.tscn`. The shop is the first room.

A **view** is a fixed point of view in a room: Main View, Left View, Right View, the Up View (straight up at the ceiling), and the close-ups Workview, Screen View, CompuFunDB, Storage View, Trash View and Note View (the instruction note taped to the counter). Each view is a `Marker3D` in the room scene, with the name of the view. To change a view, move its marker in the editor. One camera moves between the markers. The marker also says which view is to its left, to its right, above it and behind it (for "back"), so the turning is edited in the inspector too.

The player turns with the left and right arrow keys (or A and D), or with the arrow buttons at the sides of the screen. From the Main View, the up arrow key or W looks straight up at the ceiling; from the Left View, they enter the storage room (Storage View), as a click on the doorway does (#109). There is no up button. The buttons look like the plastic of a PS1 D-pad: pixel art in `Godot/ui/nav_buttons/`, drawn by `tools/make_nav_buttons.py`. A turn, with a button or a key, shows its button pressed down for a moment. Esc, the down arrow key, S or the Back button leaves a close-up or the Up View. So does a click on empty space in the bottom strip of the screen (the **back strip**, #86) in the Workview, the Storage View, the Trash View, the Note View and the Up View.

A **hotspot** is a thing that the player clicks: the computer on the counter, the monitor, the phone, the shelf. All hotspots use one scene, `rooms/hotspot.tscn` (an `Area3D` with a shape). Its inspector says what a click does: go to a view, or call the customer. A hotspot that goes to a view is off while that view shows. The view marker says which UI screen opens in its view.

The **customer path** is a `Path3D` in the room, from the door to the counter. Draw it in the editor.

### Scripts that make rooms

A script can make the first version of a room, for example a greybox. Three rules:

1. The script writes the scene one time. After that, **the scene is the source**, and people edit it in the editor.
2. The script does not write over a scene that exists. (A re-run that deletes hand edits is the most expensive mistake.)
3. If a part must stay generated, for example shelves full of boxes, the script writes it to a child scene, `<room>_generated.tscn`. The room instances that child. The script can write the child again. It never writes the room.

## People and customers: the photo pipeline

We photograph ourselves. Each person gives two pictures:

1. **The portrait**: the cut-out picture of the customer in the dialogue overlay, visual-novel style, one per **mood**. The main characters have `neutral`, `happy`, `thinking`, `angry`, `problem` and `irritated01` to `irritated03`; the office girl also `despair`; the middle manager `neutral`, `explanation`, `trust`, `angry` and `bye`; the other customers `neutral`, `problem` and `happy`. Each line of dialogue picks a mood of its person, which picks the portrait and the voice mood. `Person.MOODS` lists every mood name.
2. **The face texture**: a square picture on the face of the 3D customer who walks from the door to the counter.

```mermaid
flowchart LR
  photo["photo (HEIC)<br>outside the repo"] --> cut["cut-out (PSD)<br>outside the repo"]
  cut --> portrait["portrait_mood.png"]
  photo --> face["face.png 64 x 64"]
  portrait --> person["person.tres"]
  face --> person
  person --> customer["customer.tres"]
  customer --> overlay["dialogue overlay (UI)"]
  customer --> body["customer body (3D)"]
```

The steps:

1. Take the photos: even light, a plain wall, one photo straight to the camera (for the face) and one photo for each mood.
2. Keep the original photos and the PSDs outside the repo. Godot cannot import HEIC.
3. Cut out each mood in an image editor (PSD next to the photo). Export a PNG with a transparent background, about 300 px high: `Godot/people/<name>/portrait_<mood>.png`.
4. Crop the face, from the eyebrows to the chin, to 64 × 64 px: `Godot/people/<name>/face.png`.
5. In Godot, make `person.tres` in the same folder (a `Person` resource) and drag the pictures into it.
6. If the 3D customer's shirt shows too much or too little of the neutral portrait, set `shirt_rect` in `person.tres`: the shirt area, from sleeve to sleeve and from the collar down.
7. Make the back of the photo relief: `python3 tools/make_portrait_backs.py --raw <a scratch folder> --only <name>`. An image model (codex on a ChatGPT plan, or Gemini) draws the person from behind from the portrait of the relief pose (`relief_pose` in `person.tres`, neutral by default); the script cuts it to that portrait's outline, mirrored, as `back.png`. Check the drawing, then drag `back.png` into `back` in `person.tres`. This sends the portrait to OpenAI or Google. When you change `relief_pose`, make the back again with `--force`: the back must come from the same portrait as the front.

Do not colour the photos by hand. The `psx_post` shader puts the palette and the dither on the portraits too, so all photos match the game. A palette change then changes every portrait.

One **person** can play many **customers**. We are five people, and the game has more customers than that.

The **customer body** is one 3D model for all customers (from Meshy, `.glb`). The face texture goes on a flat square on the head bone, so it moves with the walk. (The Compatibility renderer has no decals.) The square uses the PSX world shader, so it looks like part of the room. If the 3D body is too much work, the fallback is the portrait itself as a flat cut-out (`Sprite3D`) that walks in.

## Content data

The data is Godot resources and story files. Each resource type is a script with `class_name` and `@export` fields, so the inspector shows the fields, and each thing is one `.tres` file. What writers edit, the days and the errands with their conversations, is plain text in `Godot/story/` (the story files): the game loads it into the same kind of resources. The format is in the repo, `docs/dialogue.md`.

| Resource | One file per | What it holds | Folder |
| --- | --- | --- | --- |
| `Part` | part (motherboard, CPU, fan, RAM, GPU, hard drive, computer mouse) and place (`ram_1`, `ram_2`) | the kind, the name, the 3D model, and for a place, the part that it takes. Every computer has one of each, two of RAM, and no computer mouse ([[Hardware Repair]]) | `Godot/parts/` |
| `Person` | photographed person | the name, the portraits (one per mood; a person has the moods that it has portraits for), the relief pose (the mood whose portrait the photo relief shows; neutral by default), the back (the person seen from behind, drawn from the portrait of the relief pose), the face texture, the shirt area of the neutral portrait, the voice (`VoicePerson`) | `Godot/people/<name>/` |
| `Customer` | customer | the person, the name in the game, the computer, the colour of the trousers. It speaks with its person's voice | `Godot/customers/` |
| `VoicePerson` | person (`voices/persons/<name>.tres`, named like `people/<name>/`) | who speaks: a Chimera body (male, female or child) and the settings of its build and timbre | `Godot/voices/persons/` |
| `VoiceMood` | mood | how a line in that mood is said: the speed, the pitch, the pitch swing and more settings, such as strain | `Godot/voices/moods/` |
| `VoiceEffect` | effect | an effect such as a corruption: a base, an alternate and a curve over the line | `Godot/voices/effects/` |
| `Conversation` | conversation | the moment (drop-off, pick-up, phone), the brief, once or not, the voice effect, and what a `Reply` holds | in the errand's story file |
| `Choice` | thing that the player can say | the player's line, the condition, the customer's answers (`Reply`), and what follows them: below the list (`-`), the same list again (`+`) or the end | in the errand's story file |
| `Reply` | answer to a choice | the condition, the flags it sets, the lines (text and mood), the player's next choices, and what follows the list | in the errand's story file |
| `Condition` | condition | the days (from, to), the flags that must be set, the flags that must not be set | in the file that uses it |
| `Problem` | problem | the mechanics: the short name, where the symptoms are (hardware, software or both), and for a software problem its check (`SoftwareCheck`): how it breaks a healthy Win95 setup and when that is fixed. `SettingCheck` checks one setting (muted), and with `fixed_value` it is fixed only at that value (the Pipes screensaver); `FileCheck` checks one file: its name, or a line of its text; `MultiCheck` holds several checks and is fixed when all of them are (Noimages: every program lost its .EXE). `DesktopPrankCheck` is the screenshot prank: a picture of the desktop, saved as `prank.bmp` with a little colour lost, as the wallpaper, and the icons in a folder hidden mostly off the screen in a corner. A hardware problem can also show in Windows: `hangs_after` seconds after the desktop appears (as the startup sound starts), the computer hangs, its sound sagging and then freezing in a buzz, and `hang_seconds` later it reboots, until the part is replaced; with a `hang_message` the hang shows the Win95 bluescreen with that message instead, in silence (a broken hard drive); with `screen_artifacts` above 0 the picture breaks up in coloured blocks and torn lines from the moment the computer starts, more at a higher value, until the part is replaced (an overheating GPU); the broken part, for a hardware problem, in a random place when several take it (the RAM). A broken RAM module fails the BIOS memory test, and the computer halts. A problem can also leave a `blocker` in the computer, a `Part` that no place takes, such as the hamster on the fan ([[Hardware Repair]], "Something in the way"). A problem can name a `missing_part`, whose place starts empty, and `misplaced` pieces, each lying on a place of another kind until the player lifts it off ([[Hardware Repair]], "Tampered hardware"). Its text (the post-it, the symptoms with how each shows in the game, the repair steps and notes) is the problem file, `Godot/story/problems/<id>.problem`, which writers edit in the Story Lab; the game fills it into the `Problem` as the week loads. A problem file without a `.tres` is a problem that no developer has built yet | `Godot/problems/` and `Godot/story/problems/` |
| `Computer` | computer that a customer brings | Cambion or not, the case material, the case front (`case_front`: a scene in `props/case_fronts/`, empty for the classic front, #98) and the stickers (`Sticker`: picture, face, place; where stickers on a face overlap, the later one is on top, #168), which together tell the computers apart, the hardware, the Win95 setup (see below) | in the `Customer` file |
| `Hardware` | computer | what its BIOS finds as it boots: the BIOS and its date, the CPU, the memory and cache, the drives and the PCI devices, true to 1994-96. The boot builds its screens from it, so a 486 boots unlike a Pentium | in the `Customer` file |
| `Applet` | icon in the Control Panel | the name, the description, the icon and the property sheet (a scene; none opens the Stub). A `.CPL` file holds its applets | `win95/applets/` |
| `Errand` | visit on a day | the customer, the problem their computer has this time (or none), whether they leave the computer, bring none or only show it, the condition, the brief (what the visit is for) and the conversations. A customer who comes back brings the same computer, with a new problem | `Godot/story/errands/<code>_<customer>.errand` |
| `Ending` | way the week can end | whether it is on (`enabled`), when it may play (a `Condition` on the flags) and its priority; its scene plays while `Game.ending()` names it | `Godot/endings/` |
| `Day` | day of the week (1 to 7) | the weather, the warp of the day, the notes, the flags that it sets as it starts, the flags that it sets at closing and that stay (`close_flags`), the corruption signs that start at closing and stop the next day (`close_signs`), and its errands, from the errand files | `Godot/story/days/day_<n>.day` |
| `FinaleText` | the finale | the text of the finale: the error boxes, the errors of the player's own computer, the credits | `Godot/finale/` |

Rules:

- **CompuFunDB is made from the problems.** Its three columns are the player's records, what to check and what to fix. The checks are the symptoms of every problem, so the player has to find what applies. The fixes are the repair steps of each problem whose symptoms are all marked, numbered, each with its check box after the text, and every list ends with "Test the computer" (#91, #92). So the database text is never a second copy that can be out of date.
- **CompuFunDB prints.** P or `[ PRINT CHECKLIST ]` prints the selected record's checklist, and F or `[ PRINT FIX ]` its FIX steps, on the dot-matrix printer under the work desk (#110, #112, #128). A click on the page picks it up; the player carries one page at a time, apart from the hand, and the page peeks in low on the left of the view, clear of a part in the hand (#117, #156). A click raises it on the right side of the view, where the player ticks its lines in pencil, and a click on a tick rubs it out (#143, #161); a click outside the raised page lowers it (#156). Raising, lowering, taking and trashing a page rustle the paper (#159); in the CompuFunDB view it stays up beside the screen (#127). A page can't be dropped: while one is carried the trash can is outlined, and a click on the can throws it away (#142). The ticks are the player's own notes; the next day clears the page.
- **The records are typed up from the counter.** When the player opens CompuFunDB, it makes a record for each computer on the counter that has none, oldest first, with its customer's name and `perceived_issue`, which the character types up key by key. The player does not type. `Game` holds the records, with the symptoms marked and the steps ticked on each, so `Game.snapshot()` holds them, and they last the whole game; a record keeps the job's `order`, which tells whether a computer has one. The CUSTOMER column lists only the records of computers still on the counter; a record leaves the list when its computer is picked up (#133). CompuFunDB's start-up can't be skipped; Back leaves it mid-boot, and it keeps running meanwhile (#137).
- **CompuFunDB starts up once a day.** Until the player first opens it on a day, the work computer is off and its monitor shows no picture. Opening it boots the computer, a 1990 386 with 4 MB (`compufun_db/work_pc_boot.tscn`: the customers' boot screens with its own `Hardware`, faster, without Windows), the character types `CFDB` at the DOS prompt, and the modem dials up CompuFun HQ. Any key or click skips to the database. `Game` remembers the day of the last start-up.
- **CompuFunDB is a DOS screen.** It runs in the work computer's screen buffer like the Win95 desktop in the bench's: dBase style, 80 × 30 characters in the IBM VGA font, black with CompuFun-red bars. It takes the keyboard and the mouse.
- **The story files are the one home of the week.** An errand's file name starts with its errand code: `0101_skater_bro.errand` is day 1, the first errand (morning), with the skater. Who comes when is the set of errand files; two errands with one code are alternatives, and the first whose condition matches comes (day 7 evening). The prose that the game doesn't read (the lore, the cast, the end) is in `Godot/story/bible/`. The game refuses a story file that doesn't parse, and names the file and the line.
- **The dialogue** is a script in the errand file, one conversation per trigger: `drop-off`, `pick-up` (on whatever day the player calls) and `phone`. The customer says the lines, one at a time. A click anywhere (or Enter) shows the rest of a line that is typing out, then goes to the next line; a line also goes on by itself a moment after its voice ends (`auto_advance_seconds` on the dialogue overlay). There is no Next button.
- **The player picks what to say.** Once the customer has finished a reply's last line (typed out and voice quiet, or at a click), the dialogue box shows the player's **choices** as buttons under it, fading in one after another, so the player reads the customer's answer while picking what to say next. Choices wait for a pick; the picked one lights up while the others fade out, then the reply plays. A choice is offered only while its condition matches and one of its replies can play. Picking it plays the customer's **reply**: the first, from the top, whose condition matches, so an answer can depend on the flags. The reply sets its flags as it starts and can offer its own choices, the next step of the tree. After a `-` choice the conversation goes on below its list, so two branches meet again (as in a drawn tree); after a `+` choice the same list shows again, with the choices already picked in grey. A list without a `-` choice gets one more button that leaves it: `leave_text` at the top, `back_text` deeper. A choice can **end** the conversation after its reply. Choices show at the counter, for arrivals and pickups; the phone does not show them yet.
- **Which conversation plays:** when the trigger happens, `Game` plays the first conversation of the errand for that trigger whose condition matches and which has not played yet if it plays **once**. A pick-up with no match is a short thanks (`customers/conversations/thanks.tres`, #145); a phone call with no match is "Hello?", and a `phone` conversation without lines rings out: nobody answers. A customer never names themselves (#148). A conversation and a reply set their flags as they start (`set`: a name and a number; 0 clears the flag), so what a customer says changes what happens later. A `Day` sets its own flags the same way as it starts, for what happens on that day whatever the player does.
- **Flags** are the facts of the story, a name and a number, for example `skater_cambion = 1`. A flag that is 0 or missing is not set. `Game` holds them. `<customer>_runs_cambion` makes that customer's computer run Win95 Cambion.
- **The Story Lab** (Dev menu, F4) edits the story files in the running game, like the Voice Lab. On top, the week: a column per day, with its weather, warp and signs, and a card per errand, in order, that shows its customer, its problem and how far it is written. Below, the picked errand: its brief, customer, problem (its text from the `Problem` file), computer and condition, and one tab per trigger with the conversation as a graph (the customer's lines and the player's choices as boxes, laid out by itself) or as text. A line's mood is picked from its person's portraits, and Play says it. **Play here** jumps the game to that errand and plays the conversation in the real dialogue box; Esc goes back to the Lab. The Bible tab shows and edits `story/bible/`.
- **Drafts and Send.** A writer's edits are drafts in the player's user folder, never in the checkout, so the launcher's pull never meets a changed file. The game plays the drafts over the files from `main`, from the moment it starts, so the writer plays their own version. **Send** makes a GitHub issue with the labels `story` and `feedback`, like F9: each changed file whole, its diff, and the commit that the writer started from. The issue builder applies it to `main` as `docs/dialogue.md` says; a note that starts with `[test]` adds the label `test`, and the builder leaves it. A draft disappears once `main` has the same text; a draft whose file changed on `main` since shows both versions. A developer can **Save to checkout** instead (Dev menu toggle) and commit as usual.
- **The story check** lists the missing links of the week: a flag that nothing sets or nothing checks, a choice without a line, an errand without a drop-off, an errand code whose alternatives can all fail, a mood that the person has no portrait or voice for. The Story Lab shows each on its card, and `dev/story.gd` prints the list.
- **Voices:** [Chimera](https://www.chimera.audio/), a speech synthesizer (MIT), speaks each line in three layers, each over the one below: the **person** (`VoicePerson`: who speaks, one per photographed person, so a person sounds the same in every customer they play), the line's **mood** (`VoiceMood`: how), and an **effect** (`VoiceEffect`: a corruption, or none), for example a man, angry, not corrupted. In the Story Lab you pick a line's mood and press Play to hear it. `voices/render_voices.gd` renders one WAV per line into `Godot/voices/`; a WAV knows only the person's body and the mood's speed, pitch and swing. The file name is a hash of the body, the mood and the text, so the text stays the one fact: an edited line never plays old audio, it is silent until the next render. The game speaks each line live with Chimera as it shows it: as wasm in a Web Worker in the browser, as a Godot extension (`native/chimera_voice/`) on desktop. Where neither is built, it plays the rendered WAV, so the WAVs stay the fallback.
- **The Voice Lab** (Dev menu, F3 or Cmd+3) makes all three layers: pick a person, a mood and an effect to hear them together, edit one, and save it to `voices/persons/`, `voices/moods/<mood>.tres` or `voices/effects/`. Each photographed person has their own voice person, so the Voice Lab lists the characters, and a line from the game brings its character's voice; a conversation has an effect for all its lines, and a line can have its own. An effect has a base, an alternate and a curve over the line that says how much of the alternate plays at each moment, from 0 (the base) to 1 (the alternate). The live voice blends the two as it speaks, with the same Rust on desktop and on the web (`native/chimera_voice/`), effects included (robotic ring and metal, bit crush, stutter, static, echo and more). What Chimera plans once per line (speed, pitch, melody, body, intonation, and tune, which snaps the pitch toward notes so a line sounds sung) takes the curve's average; the voice source and the effects follow the curve. The Voice Lab and the Dev menu live in `Godot/dev/`, which no export contains.
- **Sound effects:** each effect is a `SoundSet` (`sounds/<effect>.tres`): a few takes of one sound, a volume and a pitch range; each play picks a take and a pitch at random. The scene where the effect happens exports it, so a designer swaps a sound in the inspector. The shop plays what changed since its last sync, whatever made the change: a part coming into or leaving the hand, the keyboard cable going into or out of a computer. A jump (a new day or a restore, `Game.jump`) plays no change sound: scenes show the new state at once (#135). The counter plays a computer being put down and picked up, the customer's walk plays the footsteps of the ground under the body (asphalt in the alley, sidewalk at the door, tile in the shop; `rooms/ground.gd` on each floor exports its SoundSet, #108), the shop door slams shut when the player closes the shop (#106), and the Win95 screen plays a floppy going into or out of drive A:. Buses (#160): the shop's sounds play on the Shop bus (fed by Voice, Win95, Street and Room), which pans right while the player is in the Storage view, so the shop sounds from the right there. The Room zone sends to a small-room reverb in proportion to each sound; the Storage zone sends to a smaller, drier one; the Street bus (the alley, through the door) stays dry. The web build skips bus effects. The Win95 desktop's own sounds (the startup sound, the message box chord, the Empty Recycle Bin ding, the Exit Windows tada, Media Player) play on the `Win95` audio bus, which follows the volume and mute of the computer on screen. Only the computer on the VGA cable plays them aloud and sets the bus; the others play them silently, and their hardware sounds (fan, power-on, POST beep, drive) play on (#164). The README credits each sound.
- **Text that the player reads is in the data**, not in the scenes or the code.
- **One errand, one file.** Two writers who write two visits never touch the same file. A customer is one file for the whole week; their computer, with its running copy, comes back with them.

## Days and the warp

The game is one week, day 1 to day 7 ([[Storyline]]). Day 1 is Friday, May 31, 1996, so day 7 is 6/6/96; Win95 dates the files that the player saves with the day's date. Each `Day` has a **warp** value from 0 to 1: how far Win95 "Cambion" has changed the shop.

- The warp drives the PSX look: fewer colours, more wobble.
- **The magnetised screen:** while the bench screen shows a computer, Cambion magnetises it: blotches of wrong colour build up, faster as the warp rises, and none at warp 0. They stop at the day's warp, so only day 7 magnetises the screen fully. The Degauss button on the right of the bench screen clears them; the player can press it from the Main view and from the Screen View, and it lights up yellow under the mouse, as the computers' power buttons do. The rate is `magnetize_per_second` on the Screen View's `Tube`; the work computer's is 0, as it has no Degauss button.
- **The Pipedream** (`rooms/shop/pipedream.tscn`) is a corruption sign, `pipedream` (see "Corruption signs"): the Win95 Pipes screensaver grows out of the corner behind the player, by the work computer. It shows only while its flag is set. At stage 1 it grows with the warp: `first_amount` of the pipes up to the warp `from_warp`, all of them at warp 1. At stage 2 it spreads to all of them at once. The pipes are seeded, so a day always shows the same pipes, and a later day shows more of the same pipes. New pipe grows in at `grow_speed`, but only while the camera looks away: the player never sees a pipe move. The space, the colours, the length and the seed are in its inspector; press Regrow to see a change in the editor.
- In the room, a `Warp` node shows its children only when the warp is at or above its own `from` value. You put the Win95-ified props under it in the editor, and the shop changes day by day without code.
- **The time of day:** each day has a morning, a midday, an afternoon and an evening ([[Storyline]]). The `Outside` node (`rooms/shop/outside.tscn`) runs the time of day and the weather: the sun (moonlight at night), the sky, the fog, the lamps (on from dusk) and the rain. Its colours over the day are gradients and a curve in its inspector. Each day's `rain` flag (`Day.rain`) makes it rain all that day: days 2 and 5 (#113); the debug menu's rain switch overrides it until the next daypart. Its clock can run (`day_minutes`) or stand still. The wall clock above the right shop window (`props/wall_clock.tscn`) shows its hour: the afternoon is at 19 (dusk) and the evening at 20 (after dusk). The shop's ceiling lights are on from the afternoon (`props/ceiling_light.gd`).
- **The endings:** on the last day (day 7), closing the shop brings the evening as on other days, but then `Game` ends the game (`ENDED`) instead of the night, and one ending plays. Each ending is a file in `Godot/endings/` (`Ending`): of those that are enabled and whose condition holds, the one with the highest priority plays, and `Game.ending()` names it. The scene of an ending plays while `Game.ending()` names it, as a sign shows while its flag is set; to add an ending, add a file and a scene that plays for its id. The finale (`finale`, priority 0, no condition) is the default. The pipes (`pipes`) are ready but off until the team decides when they happen: tick `enabled` and give them a condition.
- **The pipes:** after a calm moment, with a stab, two Pipedream pipes come out through the chest from behind, and the player's head jerks up with a groan of shock (the `EndUp` view). They look down at their own body (the `End` view): the pipes stick a little out of the chest, one on each side, and each hand holds one. Then a second stab pushes them on through with a groan of pain, a rumble and a cloud of blood, and one bends off with a joint, as in the screensaver. Each stab jerks the chest along. A second later the finale takes over (see below). The 3D part is `rooms/shop/the_end.tscn`. Later, what the player did (the flags) can stop the end, and the week ends with the thank-you text instead; for now the player always dies.
- **The finale** is the default ending, and it follows the pipes; the F2 World tab plays it at any time (`finale/finale.tscn`): "Space and Time Bluescreens" ([[Storyline]]). The view turns to the shop, and the world stands still: no customer comes or talks, and only the finale moves. The shop's lights flicker, by day too. The sky turns bluescreen blue, and every thing in the world turns into the Win95 bluescreen, from the farthest (the alley) to the nearest (the door, the windows, the floor, the ceiling, the counter); each thing flickers between itself and the bluescreen before it stays blue. The view shakes more and more as the wave comes near, and in its last seconds Win95 error boxes from Cambion pile up over the screen, faster and faster. Then the whole window shows the bluescreen with the Critical Stop chord (`ui/window_bluescreen.tscn`, the same as at the end). Then the player's own computer seems to restart (`finale/host_boot.gd`): on the web, the browser's user agent says which computer it is, and on desktop the OS. Windows shows its logo and spinning dots, then "Preparing Automatic Repair", then a Recovery screen: the drive is corrupted. A Mac shows the Apple logo with a progress bar that stops, then the prohibitory sign: the startup disk is corrupted. Linux shows a boot log that ends in a kernel panic. A computer that the game doesn't recognise shows the boot screen of Win95 Cambion, and stays on it. The Windows logo is four squares; the Apple logo is from Simple Icons (CC0). The error stays 12 s, then the credits show every person with a name and a portrait in a row, the thanks and the team (placeholder credits). A key or a click then starts the game again, but not in the credits' first seconds, so a stray key does not skip them. F2, F3 and F9 work during the finale. The F2 buttons play it as this computer or as Windows, macOS or Linux; Cmd+N (Ctrl+N) skips to the next stage. The times are in the inspector of `finale/finale.tscn`; all the text is in `finale/finale_text.tres` (`FinaleText`).

### Corruption signs

The corruption signs ([[In-world ‐ Corruption Signs]]) are Cambion's changes to the shop: the logo turns blue, the bell plays a Windows sound, a poster falls. Each sign is one scene, `Godot/corruption/<id>.tscn`, and the `CorruptionSigns` node in the shop loads every file in that folder. To add a sign, add a file.

- **The trigger layer starts a sign.** A sign never decides when it shows. It shows while its flag `sign_<id>` is set: 1, or a later stage for a sign that goes further (the Pipedream spreads) or a one-time event that records that it is done (the bell rang). The flag keeps the sign through a snapshot, a restore and an F9 report. The first piece of the trigger layer is a day's `close_signs`: closing the shop that day sets their flags to 1, and the next day sets them back to 0 (day 5 starts `posters_bounce`). A conversation or a day starts any sign by setting `sign_<id>` in its `set_flags`; a day's `close_flags` set flags at closing that stay, for a sign that lasts the rest of the week. The F2 Signs tab sets the flags too, for testing.
- **The night waits for a busy sign.** A sign that plays a one-time event at closing says so with `busy()`, and the end of the day does not fade out the evening until no sign is busy.
- **Each sign has a feature switch,** `enabled`, in the inspector of its scene. Off, the sign never shows, whatever its flag says.
- **The F2 Signs tab** lists every sign under Early, Mid and Late (its `timing`, as the wiki page groups it), with a line on what the player must do to see it (its `hint`). Its ON button allows the sign and starts it at stage 1; the numbers set a later stage; OFF sets 0. The changes last until the game quits.
- **A sign finds what it changes by group,** so it does not live inside that scene: `logo_signs`, `door_bell`, `shop_glass`, `shop_poster`, `trash_can`, `storage_room`, `book_spot`, `desk_mouse`, `alley_buildings`, `world_post`, `ui_layer`, `dialogue_overlay`, `shop_text` (the post-its and the calendar), `pipedream`, `win95_wordpads`, `solitaire_posters` (the sheets of `posters_bounce`). A sign keeps its own pictures and sounds in `Godot/corruption/<id>/`.
- **A sign converges.** Every change of the game state shows the sign's current stage again, and stage 0 puts the shop back as it was.
- **The logo changes in the dark.** When `logo_blue` or `logo_cambion` starts during play, the lit ceiling lights black out for a moment and stutter back on, and the logo changes while they are dark; after a jump (a new day, a restore) it shows at once. The dark time is `cover_seconds` on the ceiling light.
- A computer runs Win95 Cambion while its customer's flag `<customer>_runs_cambion` is set (`Game.runs_cambion`). The [x] (`customer_x`) is a one-off: it shows only over the customer that its scene names (`target`, the young entrepreneur) while its flag is set, and a click sets `gone_<customer>`.

### The ceiling mouse (an easter egg)

**It is off.** The playtesters did not enjoy finding it, so the `enabled` box of the `CeilingMouse` node in the shop is unticked (2026-11-21). Tick it to try the egg. Off, the ceiling has no hole and nothing squeaks; Up still looks at the ceiling.

A mouse lives in the shop ceiling, just in front of the player's head (`rooms/shop/ceiling_mouse.tscn`). It comes out once in the whole game:

1. The ceiling has no hole at the start. At a random time 30 s to 2 min after the game starts, the mouse chews a hole and squeaks. Bits of ceiling fall past the player's eyes with each bite and each squeak, and it squeaks again every few seconds.
2. When the player looks straight up, it peeks out of the hole with a computer mouse, squeaks and drops it into the player's hand. With a full hand, it keeps the computer mouse and peeks out again on the next look up.
3. The computer mouse goes into the player's hand; the player puts it in the trash ([[Hardware Repair]], #111).

Which customer needs the computer mouse is not decided yet. The flag `ceiling_mouse` says how far it got (0: in the hole, 1: squeaking, 2: dropped into the hand), so a conversation can check it. The wait, the time between two squeaks and the part that it drops are in the inspector of the `CeilingMouse` node.

## The UI

Each UI screen is a Control scene in `Godot/ui/`: the dialogue overlay, the post-it and the F9 screen. You change the layout in the 2D editor. One theme (`ui/theme.tres`) holds the fonts and colours.

### Win95 interface: a placeholder here

Another developer designs and builds the Win95 interface ([[Win95 interface]]). This page only says where it plugs in:

- **Where:** `win95/desktop.tscn` runs in the screen buffer (640 × 480). One desktop shows in two places:
  - **On the 3D monitor, always.** The screen material of the monitor uses the texture of the screen buffer through the CRT look, so the desktop is live in the room and gets the PSX look.
  - **In the Screen View, sharp.** The camera zooms into the monitor. A sharp copy of the same buffer, through the CRT look, (`ui/screen_view.tscn`) lies exactly over the 3D screen, follows it every frame and fades in. At the end of the zoom it is 1280 × 960 (2 × in 1080p) and passes the mouse and the keys to the desktop. Zooming out does the same in reverse. There is no 2D bezel: the 3D monitor is the bezel, so the player sees one screen that comes closer.
- **Why two places:** in the world buffer (480 × 270), the 3D monitor is too small to read the desktop or to click it with precision.
- **In:** the `Computer` that the keyboard cable is connected to. Its Win95 setup is a `Win95Setup` sub-resource (`win95/win95_setup.gd`): the palette, the wallpaper, the desktop icons and the files on drive C (`Win95File`), the emails (`Email`), the installed apps and the sound settings. At its first boot, `Game` copies it into the computer's **running copy**, so the running desktop never changes the `.tres`. The running copy lasts for the whole game: a customer who comes back brings the computer as the player left it. Each new job applies its problem's break to the running copy, on top of what is there. A `ComputerState` node shows the running copy and changes it. A computer that stays on overnight finishes what it was running: Disk Defragmenter clears a fragmented drive C (the Defrag problem) when `Game` starts the next day. Cut and Paste (Ctrl+X, Ctrl+V) and drag and drop move files and folders in it: onto a folder or its window, onto the Recycle Bin to delete, and on the desktop an icon stands where it is let go. As in Win95, a desktop icon keeps its place when others leave, and a new one takes the first free cell. Win95's own icons (My Computer, the Recycle Bin and the others) are files of the running copy too, so they move like the rest, but can't be deleted. Right-click the desktop, Properties opens Display Properties. Notepad and Paint save files into it (File > Save, and a Yes/No/Cancel prompt before unsaved changes are lost). The red power button on its case starts and stops it (#44). A floppy in drive A: (`floppy_in_a`, the Bootfloppy problem) stops the boot at "Non-System disk or disk error" until the player ejects it: while it is in, it sticks out of the case's floppy drive with a Windows 95 logo on its label, and the drive's eject button sticks out and pulses; a click on the button, in the Main View or the Workview, with an empty hand, slides the floppy out into the hand (a `Part`, `floppy`, that no place takes, like the computer mouse), and it goes in the trash; then a key boots Windows; before it starts, the screen shows "NO SIGNAL". Start > Shut Down halts Windows: the screen says that it is safe to turn the computer off until the power button turns it off; on again, it boots as usual (#152).
- **Control Panel:** a folder that lists the applets of every `.CPL` file in `C:\WINDOWS\SYSTEM`, as Win95 does, so a renamed or moved `.CPL` hides its applets. The stock folder is `win95/system_stock.tres`; a customer can have their own. Each applet opens a **property sheet** (tabs, OK, Cancel, Apply) that changes the running copy through `ComputerState`, and the desktop shows the change at once: the wallpaper, the colour scheme, the mouse buttons and trails, the clock, the screensaver. Display > Screen Saver's Preview plays the chosen screensaver until a key or a click; only 3D Pipes is drawn, the others show black. The colour schemes are `Win95Palette` files in `win95/theme/schemes/`. Every setting is a `Win95Setup` field, so a `SettingCheck` can break it without code. The computer's clock is the game's time plus the setup's offset. Add/Remove Programs lists the folders in `C:\Program Files`.
- **Out:** after every change to the copy, `ComputerState` tells `Game` whether the problem's check passes. Undoing a fix, such as muting again, un-fixes the problem, and the computer is no longer ready for pickup. A software fix made in the running Windows also counts as tested.
- **For the Win95 developer:** the desktop runs inside a viewport, not in the window. Use the size of its own viewport, not the window size, and do not use OS dialogs. The viewport embeds sub-windows, so menus and popups stay inside the desktop.

The bench's screen buffer runs `ui/bench_screen.tscn`, which shows `win95/win95.tscn` of the connected job; the bench screen has it as an inspector field.

Two details for the code: the screen buffer updates always, also when the Screen View is closed, so the 3D monitor stays live. `main.tscn` gives the monitor the texture at the start, because a `ViewportTexture` in `shop.tscn` cannot point to a viewport in another scene.

## The game state and the loop

Several computers can be in the shop at the same time (decided in #12):

- **Up to 4 errands a day**, from the story files, on a timer: the first comes 5 to 8 s after the player opens the shop, and each next one 20 to 40 s after the previous one leaves, so the player can work between them. A door chime (an electronic two-tone bing bong, #115) sounds when a customer comes in or leaves, so the player hears it while focused on a computer.
- **What a visitor brings:** most leave their computer on the counter. One who brings none (`computer: none`, such as the manager's tutorial) walks out when the talk ends; an errand like that at the start of a day doesn't move the daypart. One who only shows theirs (`computer: shows`) puts it on the counter and waits there; a click on them plays the pick-up, and they leave with it.
- **At most 4 computers on the counter.** A computer can stay overnight, so the counter can hold more computers than today's customers.
- **A full counter pauses the day.** The next customer waits until the player has cleared a computer from the counter. The arrivals are scripted: this is a narrative-first game.
- **The customers move the day forward; time doesn't move on its own.** The day starts in the morning with the shop closed; the second and third arrivals make it midday and afternoon, and closing the shop makes it evening. The sky outside follows. The player is never rushed by a clock.
- **The player opens the shop each morning** by clicking the "Open" sign in the shop window, with no confirm; no customer comes until then (Mascolls, #100).
- **The player ends the day** by clicking the "Open" sign in the shop window and confirming. The sign works only after all of the day's customers have come in and left, or while the next one waits because their computer is still in the shop. A customer whose computer is in the shop doesn't come in again until it is picked up, and the customers after them wait too (#132); closing sends them away for the day. The evening fades to black, "DAY N" shows in the PSX look of the world (pixel font, dither, vignette), and the next day starts in the morning; after day 7 the week ends (#47).
- **No cart.** The computers wait on the counter.
- **The customer leaves** when the conversation is done and the player has the job. The customer comes back only when the player calls.
- **The phone calls the oldest fixed computer's customer** (Mascolls, #93). A click on the phone calls the customer of the done (fixed and tested) computer that came in first, with no menu, in the dialogue box with the phone where the portrait stands (`ui/phone_call.tscn`); with no computer fixed, the box lists the computers on the counter in four columns, with no headers: the customer's name, their number, the problem and the status, *untested* or *unfixed* in italic (#179). The phone is a 3D prop, `props/phone.tscn`, one beige mid-1990s push-button desk phone on the counter and in the call box, a low-poly mesh with a keypad atlas built by `tools/make_phone.gd` (Mascolls, #193), drawn live at a third of the resolution through the `psx_post` dither, so it is as coarse as the portraits. The call goes like this: the phone rings and rattles, the customer answers with their `PHONE` conversation, the player says the computer is ready, and hangs up. Like the dialogue, the call has no button: each line goes on by itself once it ends, or at a click anywhere (or Enter). Then the customer comes to the shop at once, and the pickup conversation starts as usual.
- **The phone and a customer in the shop never meet.** The phone can't be picked up while someone is in the shop, and nobody comes in while its receiver is off the hook (`Game.phone_off_hook`); a customer who is due waits until the player puts it down.
- **Each computer has its own post-it**, with a short note of its problem, so the player can tell the jobs apart. On a done computer (fixed and tested, #91), the post-it shows a green check and "call customer for pickup". In the Workview, a click on the post-it brings it up close in front of the camera; a click anywhere or Esc puts it back, and nothing else takes that click. The distance and the time are in the inspector of the `Shop`.
- **The player clicks a computer to focus it**, for a hardware fix.
- **A software fix goes through the keyboard cable.** The cable chooses which computer boots on the screen: the player drags the cable's plug onto a computer to connect it (dragging it off disconnects) and starts it (#16, #35), or clicks the plug and then clicks a computer (#88). Both work in the Main view and the Workview (#87). Hover highlights on the cable and the computers are suggested. The cable is a VGA cable. The screen stands on the left side, and shows "No signal" when no computer is connected.
- **Computers keep running when the cable moves.** Each computer keeps its own Win95 desktop; reconnecting the cable shows it as it was, without a reboot. Only the first connection boots it.

One autoload, `Game`, holds the state that the whole game shares: the day, the warp, the computers on the counter (each with its customer, its problem, its parts and their screws, its side panel), the records in CompuFunDB and the day it last started up, the part in the player's hand, the printout that the player carries with its ticks, the parts in the trash can, the computer in focus, the computer that the cable is connected to, the phone (off the hook, on a call), the current view, the flags, the conversations that have played and the running copy of each computer's Win95 setup. All other state is in the scenes.

`Game.snapshot()` gives the state as plain data, and `Game.restore()` sets it from that data. Every scene draws itself from the state, not from the step that led to it, so a restore can jump into the middle of a day.

| Step ([[Game Concept & Loop]]) | What does it |
| --- | --- |
| 1. A customer enters | the room moves the customer along the path, carrying their computer; the dialogue overlay opens once the player faces them (a view marker with `faces_customer`), and until then the customer calls out (`ui/customer_calling.tscn`), in a box at the edge of the screen toward them, with an arrow that points at them |
| 2. The customer leaves the computer on the counter, with the post-it, and goes | the room puts the computer rightmost on the counter; when a computer leaves, the computers to its right slide left, so the oldest is always leftmost (Mascolls, #191); the post-it shows the `Problem` text; the customer turns and walks back out to the alley, and the next customer can come in only after they have left |
| 3. The player checks CompuFunDB | `compufun_db/compufun_db.tscn` in the screen buffer of the work computer, in the Right View |
| 4. The player fixes a computer: hardware (focus it, Workview) or software (connect the screen and cable to it, Screen View) | the Workview or the Win95 desktop tells `Game`; a fixed computer is done once the player tests it (boots it to the desktop with the monitor cable on), and then its post-it shows the green check |
| 5. The player calls the customer | the phone works only when a computer is finished, and calls the customer of the oldest fixed computer, until they hang up; CompuFunDB is offline during the call (the land-line cuts the modem); the customer comes back at once, takes the computer and carries it out |

The `Game` state is also what the F9 report saves.

## F2: debug menu

In a debug build, **F2** (**fn+F2** on a Mac laptop) opens the debug menu. It has three tabs:

- **World:** the time of day (a slider, and Morning, Noon, Afternoon, Evening, Night), the day cycle and its speed, the rain, and the frame rate. It works on the `Outside` node of the scene. The Finale buttons play the finale (see "Days and the warp").
- **Game:** the `Game` state: the day, the phase, the arrivals, the daypart, the visitor, the jobs on the counter (repair, power, post-it, focus, cable), the flags and the conversations that have played. A change goes through `Game.restore()`.
- **Presets:** buttons that set a state all at once. **Days** has two buttons per day, made from the data: the closed morning, and the open shop with every errand of the day come and gone, ready to close. Each carries the flags that the week has set by then: the days' own flags and those of the drop-off conversations, but not those of the player's choices. **Computer problems** has one button per problem in `Godot/problems/`, made from the data, so a new problem gets its button by itself: it puts the computer of the customer who brings it (the first day's errand with that problem, or a stand-in while no day has it) on the counter, ready to repair, in the Workview for a hardware problem, booted on the bench in the Screen View for a software one. **Moments** are hand-written states, for example "Skater bro at the counter". All three are in `ui/debug_presets.gd`. **Copy state** copies the current state in the same format, so a new preset is a paste. The state in an F9 report has the same format too.

In a debug build, **Cmd+N** (Ctrl+N) skips to the next event: it ends the wait for the next customer, the walk in or out, or the phone call.

## F9: feedback

For now, F9 is only for us: it works in a debug run from the editor, not in the published game. Press **F9** anywhere in the game. On a Mac laptop, press **fn+F9**.

1. The game stops and shows a screenshot.
2. Draw on the picture: circle or underline the thing that you mean. You can draw more than one mark. Ctrl+Z (Cmd+Z) removes the last mark, and Clear removes all of them.
3. Type a note.
4. Keep **Send to GitHub** ticked (the default) or untick it.
5. Choose **Bug** or **Idea**. Esc cancels.

The game saves one folder per report, with the time and your name: `feedback/2026-11-21_14-05-33_pierre/`. The name is the first word of `git config user.name`, in lowercase ASCII.

- `shot.png`: the screenshot, with the marks on it.
- `report.json`: the note, the kind, the marks (their points and bounds), the `Game` state (day, customer, problem, post-it, view), the room, the camera, the open UI screens, the git commit and the OS, and the Story Lab drafts that the game played, which the issue lists too, so a report reproduces against the writer's text. For each mark, it also holds the node at the centre of the mark (the hotspot or the UI control), so we know which thing you meant.

**The report becomes a GitHub issue.** With Send to GitHub ticked, the game sends the report in the background while you play on, through the GitHub CLI (`gh`):

1. The screenshot (a JPG, 1280 px wide) goes to the branch `feedback`. CI does not build that branch. The game makes the branch from the default branch the first time.
2. The issue gets the label `feedback`. Its title is `[Bug]` or `[Idea]` and the first line of the note. Its text has the screenshot, a table of the state and the build, and the full `report.json`.
3. The issue joins the [Human error board](https://github.com/orgs/dubiouspotions/projects/4).

The game then shows "Issue #12 created", or why the send failed. Each person needs `gh` and one login: `gh auth login`, then `gh auth refresh -s project` for the board (see `docs/working-together.md`). The repo is public, so the issues and the screenshots are public.

The `feedback/` folder stays as a local backup, also when the send fails. Git ignores it.

## Folders

The folders, the main scene tree and the load-bearing settings are in the repo, in `docs/architecture.md`, so they change in the same commit as the code.

## Who edits what

- **One thing, one file.** To add a customer, add a file. Do not add it to a list in a shared file.
- **Split the shop.** The shop scene is big and everyone wants it. Make each group of furniture or props its own scene, and instance it in the shop. Say on Discord before you edit `shop.tscn`.
- **Hot files:** `project.godot` and `main.tscn`. Pull just before you change them, and push just after.
- **The rest** (Windows and macOS setup, file names, merge conflicts) is in the repo: `docs/working-together.md`.

## Decisions to make

1. **Customers in 3D?** The README says customers are 2D cut-outs only. This page suggests both: a 3D body with the face texture walks in, and the portrait shows when they talk. The fallback is a flat cut-out that walks in.
2. **Decided:** the game runs at 1920 × 1080, the 3D at a quarter of that (480 × 270), and the screen buffer is 640 × 480, shown 2 × in the Screen View (see "Screen and look").
3. **Palette:** Fade Grub (8 colours) on everything, only on the portraits, or 15-bit colour?
4. **Names:** one name for each thing, in the code and the docs. Suggestions: **counter** (not desk or working desk), **CompuFunDB** (not Company Database or BBS), **portrait** (not person card), **CompuFun** (the spelling).
5. **Decided:** the week is plain-text story files (`Godot/story/`), one per day and one per errand, with conversations in a text format modelled on Dialogic's timelines, and edited in the in-game Story Lab; no addon (see "Content data"). Writers send drafts as issues, so they never use git.
6. **F9:** only Bug and Idea?
7. **Decided:** the 3D monitor shows the live Win95 desktop as a viewport texture (see "Win95 interface: a placeholder here").
8. **Save game:** do we save between days, or does a play-through take one sitting?
9. **Decided:** this page keeps the design and the "how to add content" steps. The repo's `docs/architecture.md` keeps the code layout (the folders, the main scene tree, the load-bearing settings) and links here, so a code change carries its layout. Agents load both at the start of each session (`AGENTS.md`).
10. **Later:** the limits of the browser: sound plays only after the first click, the web build has no threads, and the download size matters.
11. **Several computers (#12, #16, #27):** the loop above is decided. Still open: what a computer left overnight means (does its customer come back the next day?).
