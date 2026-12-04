The week, day by day: who comes, what each visit is for, and what is said. CI builds this page from the story files in the repo (`Godot/story/`) on every push to `main`, from commit 19dcab88. Don't edit it here: edit the week in the Story Lab (F4 in the running game). The writers' guide is [[Writing Dialogue and Planning the Week]].

2 things are still missing in the week; each visit lists its own.

## Day 1: Friday, May 31, 1996
_clear, warp 0.0_

**Remembers:** as the day starts: skater bro runs cambion, sign calc 666

### 0101 Middle manager (no computer, in the shop before it opens)
**What this visit is for:** Tutorial conversation.

**Problem:** none

<details><summary>Drop-off: 28 lines</summary>

```
(neutral) ...so as mentioned I'm off for vacation. I'll need you to mind the store for me until I'm back.
(trust) And you'd better not rat me out to the suits up at corporate that I'm away. I DESERVE the week off! [voice irritated03]
(angry) I'm trusting you here! [voice thinking]
(neutral) The job is a piece of cake:
(explanation) Customers come in. They tell you what's wrong with their computer. They leave. [voice problem]
(explanation) You fix it. You call them. They come back to pick it up. [voice problem]
(neutral) Bish-bash-bosh. Job's done!
(trust) EVEN A INVERTEBRATE LIKE YOU CAN DO IT! [voice angry]
(explanation) You don't even need to know anything about computers! [voice happy]
(explanation) Just input the symptoms of the customers computer in the CompuFun Database and it'll give you step by step instructions. [voice thinking]
(explanation) You find it over there on your right, in the office area. [look right] [voice problem]
(neutral) It's that old machine: Just boot it up every morning.
(neutral) Oh, and for a smoothbrain like you - I'd recommend printing the checklist!
(neutral) Connect the customers computer to the testing screen here on the counter and press power to solve software issues. [look ahead]
(explanation) If the problem is hardware. Open up the chassi with the screwdriver on the counter. [voice irritated01]
(angry) Just chuck any broken parts in the office trashcan and then head into the storage to get replacement parts.
(explanation) The storage is that closet to the left: [look left] [voice problem]
(neutral) Just pop in there and grab what you need
(trust) You got all that!? [look ahead] [voice angry]
- Uhm..
- Well..
(neutral) GREAT! [voice happy]
(bye) Enough chit-chat:  I'm off! [voice happy]
(explanation) After I've left: Feel free to take a second to collect yourself. [voice neutral]
(trust) BUT DON'T TAKE MORE THAN THAT [voice angry]
(neutral) Then - when you' feel "mentally prepared" or, whatever - Turn on the CompuFun Database and flip the open sign in the window to start the day. [voice irritated01]
(angry) If you have any issues or problems.. [voice irritated01]
(trust) DON'T BOTHER ME ABOUT THEM! [voice angry]
(bye) I'll be on the playa, specifically not thinking of you or FUGGING CompuFun! [voice irritated02]
(bye) See ya in seven days sucker! Adios! [voice happy]
```

</details>

<details><summary>Skip: 1 lines</summary>

```
(trust) You think you're special and don't need my instructions? Suit yourself.. [voice irritated03]
- I'm sure - I've got this. [end]
- No, I changed my mind: Please teach me all you know, Sensei!
```

</details>

### 0102 Skater bro (leaves the computer)
**What this visit is for:** His computer runs Cambion: like every Cambion computer's, its calculator answers 666 to every sum (the Calc666 bug, secret). Nothing points the player there; they find it by chance.

**Problem:** Dust Overheat. Post-it: "Windows starts and turns off"

<details><summary>Drop-off: 10 lines</summary>

```
(neutral) Yo! What's up! Is this the computer repair shop?
- Welcome to Compufun! You're in the right place! How can I help you?
	(happy) Sweet! Maybe you can help a buddy out!
	(neutral) My computer isn't working!
- What gave it away?
	(angry) Whatever dude.. You don't have to be a douche about it, I have some real issues here: My computer is all fugged...

- What seems to be the issue?
	(problem) Dude! Check it: When I try to start it, everything first seems to work primo.. But as soon as it opens Windows it just turns off and then turns on again!
	(angry) Now I can't access any of my dope MIDI songs!

+ Can you think of anything else that might help me diagnose the issue?
	(thinking) I guess it was a little hot when I unplugged it to bring it over.. I figured it was my cat Loka.
	(happy) She tends to sleep on the box while I'm at the computer.
- I'll take a look. Just leave it here and I'll call you when it's ready for pickup!
	(happy) Dope! I appreciate it! Catch you on the flipside!
	- Have a FUNtastic day!
	- ...later.
	(neutral) Later, skater! [leaving]
```

</details>

<details><summary>Pick-up: 3 lines</summary>

```
(neutral) Yo yo yo! You rang! Did you fix it?
- Hello, sir! Yes! It was overheating because of a dusty fan. I cleaned and replaced it!
- Yup - Here you go!
(happy) DOPE! Muchos gracias dude!
- You're welcome! Have a funtastic day!
- No biggie. Stay safe!
(neutral) Peace out! [leaving]
```

</details>

### 0103 Old dude (leaves the computer)
**What this visit is for:** The only customer who brings the same problem more than once. He is overjoyed when the sound comes back.

**Problem:** No Sound. Post-it: "Can't hear sounds"

<details><summary>Drop-off: 7 lines</summary>

```
(neutral) Good day.
- Welcome to CompuFun! Lovely weather today.
	(neutral) Is it? I hadn't noticed. I've been inside with the tax returns all week.
	- So, what's your problem?
- So, what's your problem?
(problem) My computer has gone quiet. Not a sound, not even the little tune when it starts.
- Has anyone looked at it?
	(neutral) My nephew says it is something in the settings, but I don't dare touch them.
	- OK, leave it with me.
		(neutral) I need it for the tax returns, so fingers crossed it's an easy fix.
		- I'll call you as soon as I've fixed it. Have a Funtastic day!
	- You asked Clippy how to fix your sound?
		(problem) But he's always so helpful! I ask him questions all the time!
		- Well, he won't be able to help you in this case. But I should be! I'll call you when the problem i sorted! Have a Funtastic day!
(neutral) ...
```

</details>

<details><summary>Pick-up: 3 lines</summary>

```
(happy) Good day. Did you find out what was wrong?
- Yep, and I fixed it too!
- The sound was turned off...
(happy) It plays its little tune again? Wonderful.
- ...
- Yeah, isn't it?
(neutral) Thanks a lot.
- Good luck with those tax returns!
```

</details>

### 0104 Activist guy (leaves the computer)
**What this visit is for:** Really a hacker; the player's character calls him the activist. He knows what is wrong, asks for new RAM and says little. His computer holds hints that he researches Cambion.

**Problem:** Bad Ram. Post-it: "Stops before Windows starts"

<details><summary>Drop-off: 8 lines</summary>

```
(neutral) Hello! Have you got a minute?
- Busy day?
	(neutral) Always. The newsletter doesn't write itself.
- Nice button. What's it for?
	(happy) Oh, this? It's just a group a couple of my friends online and me are part of. You probably haven't heard of it. We fight for online freedom.

- Right. So, computer problems?
	(problem) Yes. On boot, BIOS fails POST. Somewhere in the 8M range.
	(thinking) Most likely RAM, but it could be the mobo I suppose, a weak trace or a blown cap...
	(neutral) I'd fix it myself. No time, no spares. Gotta get to my research.
	- I'll take care of it for you.
	- Uh... POST...? It's fine, I'll fix it.
	- Research...?
		(irritated02) Something about a distro. It's... I'm investigating.
	(neutral) I don't like not having access to the forums - It's insane what the other users get up to when the mod isn't around. So please hurry if you can!
	- I'll do my best. Have a FUNtastic day!
```

</details>

<details><summary>Pick-up: 4 lines</summary>

```
(neutral) It POSTs? Wonderful.
- Happy I could help.
	(neutral) Was it the new memory?
	- Yeah.
- That upgrade...
(irritated02) Yeah, I figured. Next time I'm not getting parts off of DALnet.
- Maybe come back here next time you need an upgrade and I'll throw in a discount for you.
	(happy) Thanks dude. I'll keep that in mind.
	- Take care now.
```

</details>

## Day 2: Saturday, June 1, 1996
_rain, warp 0.15_

RAINY DAY
Early corruption signs start: small and flashy, never obvious.

**Remembers:** as the day starts: young entrepreneur runs cambion

### 0201 Nice lady (leaves the computer)
**What this visit is for:** Her child's hamster crept into the computer and lies on the fan. The symptoms are the Skater's (Dust Overheat) on purpose: the player finds the difference by opening it. The fan is fine; swapping it changes nothing.

**Problem:** Hamster. Post-it: "Computer smells weird and won't start"

<details><summary>Drop-off: 5 lines</summary>

```
(neutral) Hello, sir.
- Welcome to Compufun! How can I help you?
	(problem) I'm not sure you can help me, but I have an odd problem with my daughter's computer. As you can probably tell, it has started to smell terribly.
- Woha! What is that smell?
	(problem) I was hoping you could tell me!

- Yeah, that reeks. I'll take a look.
	(happy) Lovely! I'll check back later, I have some family issues to take care of for now.
	- I'll call you when it's ready for pickup!
		(neutral) Thank you, sir. Goodbye!
		- Have a Funtastic day!
```

</details>

<details><summary>Pick-up: 8 lines</summary>

```
(neutral) Hello, sir! That was quick!
- I have indeed found the issue and fixed it.
	(happy) That's just lovely!
	- Just one little detail... There seems to have been a dead hamster in your chassi.
	- Well... About that smell...
		(neutral) Yeah, it really smelled like something crawled up and died inside my daughter's computer!
		- ...
- I have both good and bad news for you.
	(problem) Oh, no. That doesn't sound good. I'm still struggling with our family issues and now this.
	- I'm sorry to hear that...
	- I'll start with the good news then.
	- I'll start with the bad news then.
	(problem) Oh, god. Just tell me already.
	- Well... Did your family own a pet hamster by any chance?
		(problem) Are you talking about Mr. Nibbles? And what do you mean "OWNED". He's just missi..
		- ...
(problem) Oh, no! Poor Mr Nibbles! So THAT'S where he went.
(neutral) Well, I guess I have two problems less to worry about. Thank you for your help. Goodbye sir.
- Have a Funtastic day!
```

</details>

### 0202 Young entrepreneur (leaves the computer)
**What this visit is for:** The boot floppy is how Cambion got onto his computer. It carries only a Windows 95 logo: naming Cambion is too early here, and nothing points at it.

**Problem:** Bootfloppy. Post-it: "Computer doesn't start - just a bunch of text"

<details><summary>Drop-off: 7 lines</summary>

```
(neutral) Hello. Do you do business computers?
- What's your business?
	(happy) Import and export. Mostly import. Okay, mostly ideas, so far.
- We do all sorts of computers.
	(thinking) Of course you do. Anything else would have been a bad business decision.

- So, what is your problem?
- Well...
(problem) My computer won't start. It just shows a bunch of text, something about a disk.
- Did you put a floppy in?
(thinking) Just some software a guy gave me. Business stuff. Very cutting edge.
- OK, leave it with me.
(happy) Great. I'd really appreciate it if you fixed it as soon as possible. You'd really do me a solid there.
(irritated01) Time is money, you know.
- So I've heard...
```

</details>

<details><summary>Pick-up: 3 lines</summary>

```
(happy) That was quick! You sure seems to know what's essential for running a successful business!
- It was quite an easy fix actually.
- Just doing my job.
(neutral) Still! I see unleashed potential!
- Oh, really?
- What does that even mean?
(neutral) I have to run! But you should come to our business after work sometime!
- ...sure...
```

</details>

### 0203 Old dude (leaves the computer)
**What this visit is for:** Exactly the same issue as his first visit: the only duplicate problem of the week.

**Problem:** No Sound. Post-it: "Can't hear sounds"

<details><summary>Drop-off: 5 lines</summary>

```
(neutral) Hello again.
- Back so soon?
	(problem) Believe me, I'd rather not be.
	- So, what's your problem?
- Oh, it's you again! Anything happened?
(problem) It's silent again! Since last night. I didn't touch a thing, I promise.
- Really? Nothing? Not even the volume?
	(neutral) Well... maybe I clicked the little speaker. Once. Or twice.
	- OK, leave it with me.
		(neutral) Please hurry. The tax office won't wait.
		- I'll call you.
```

</details>

<details><summary>Pick-up: 2 lines</summary>

```
(happy) Thanks for getting back to me so quickly!
- Well.. It wasn't really a complicated issue...
- I didn't want to make the tax office wait
- We are known for our swiftness here at CompuFun .
(happy) So it plays its little tune again? Wonderful.
- Pling plong! Good luck with those tax returns and stay off the speaker button!
```

</details>

## Day 3: Sunday, June 2, 1996
_clear, warp 0.3_

Mid corruption signs start.
Closing: the CompuFun logo turns Windows blue. The lit ceiling lights black out for a moment and stutter back on, and the logo changes while they are dark. If that doesn't hide it well enough, find a better cover.

**Remembers:** as the day starts: sign pointer escape; at closing, for the rest of the week: sign logo blue

### 0301 Office girl (leaves the computer)
**What this visit is for:** The Young entrepreneur pranked her: High Contrast Black. Their emails go back and forth about it; nothing leads the player there.

**Problem:** Inverted Colors. Post-it: "Computer's colours have changed"

<details><summary>Drop-off: 8 lines</summary>

```
(neutral) Hey mr I.T -guy! Nick from work recommended this place. I have NO IDEA what happened but I need URGENT help!
- Welcome to Compufun! I'll do my best to help. Tell me more.
	(problem) The colors are all messed up! Open it and see for yourself!
- ... that's pretty evident.
	(angry) Hey! I don't need your sarcasm! I swear! I just opened my computer and it was like this!!

- What do you mean?
	(irritated02) It's my work computer! All the colours have changed! Everything is all black and tacky looking. I can't work like this!
	- This machine is from your workplace? Are you the only one using this computer?
		(neutral) It's only me! I worry about people accessing my files, so Nick helped me set up the computer all safe-like!
		- I think I know what might be up... Just leave it with me.
	- I feel you girl!
	- I'll take a look. I'm sure this is nothing critical.
	(happy) I'm so relieved.
	(problem) Nick said he thought it was something about my OS version maybe?
	(happy) Of course: he isn't a computer WIZ like you, so what does he know! At least coming here was good advice!
	- You're in safe hands miss. I'll call you when you can come and pick it up! Have a Funtastic day!
```

</details>

<details><summary>Pick-up: 4 lines</summary>

```
(neutral) Hey mr IT-guy! You already figured out why my computer suddenly became so awful looking?
- It was an easy fix. All is back to normal. Nothing to worry about.
	(happy) I'm so happy! Thanks mr IT-guy! You're the best!
	- Thanks... I guess... Have a Funtastic day!
- Looks like someone set you up for a little prank. Did you perhaps leave your computer unlocked and unattended?
	(thinking) Hmm. Not that I can think of. I mean, it was just me and Nick in the office this week.
	- ...
		(happy) Well then! I'll be on my way! Buh-bye mr IT-guy!
		- Have a... Funtastic day...
```

</details>

### 0302 Hat guy (leaves the computer)
**What this visit is for:** He thinks he is an expert, won't listen, and breaks his own computer: he removed ".exe" from every program in the Windows folder, where Win95 keeps them, so nothing starts. He is grumpy at pickup. A choice there: "Someone removed all the .exe." "Well, I did that." The player can tell him what they think of that.

**Problem:** Noimages. Post-it: "Can't open files or programs"

<details><summary>Drop-off: 6 lines</summary>

```
(neutral) Howdy!
- Nice hat.
	(happy) Why, thank you. It was my granddad's. Never leave home without it.
	- So, how can I help you?
- Welcome to CompuFun, how can I help you?
(problem) I try to open my programs, and nothing opens. Not a single one.
- Did you change anything?
	(thinking) Well... I did tidy up a bit. Shortened some of those long program names.
	- ...you did WHAT? Nevermind, I'll take care of it.
- Do you get an error?
	(irritated01) Some box pops up saying it can't find something. I just click it away.
	- Well that's a clue. You know what, just leave it to me.
(happy) Much obliged.
- See you soon.
```

</details>

### 0303 Old dude (leaves the computer)
**What this visit is for:** Fixing the sound closes the errand. He also misses Clippy (NoClippy, a corruption that has no problem file, because CompuFunDB doesn't handle corruption): when he opens an office program, WordPad shows Clippy's frame empty. Clippy is only noticed; there is no solution, and the player can call him once the computer is tested and report no success. From now on Clippy is gone from every computer; before, he was there.

**Problem:** No Sound. Post-it: "Can't hear sounds"

<details><summary>Drop-off: 8 lines</summary>

```
set sign_no_clippy
(neutral) It's me. Again.
(problem) I'm so sorry.
- The sound is gone?
- Don't be sorry. I'm here for you!
(problem) The sound is gone again. And now the little paperclip in my letters is gone too.
(neutral) He always helped me with the tax letters.
- Did you touch the volume?
	(neutral) No!
	(problem) Well. I might have clicked the little speaker.
	- And what about the paperclip?
- The paperclip?
(problem) Yes, he sat in the corner and helped. Now there's only an empty note.
- You mean Clippy? That's weird... I'll take a look.
	(neutral) Thank you. I kind of miss him...
	- ... I'll call you with my findings.
```

</details>

<details><summary>Pick-up: 4 lines</summary>

```
(happy) Wow you are fast!
- Well... Clicking a checkbox once...
- I sure am!
(happy) It plays its little tune again!
(problem) And the paperclip?
- Honestly - that's super weird. I couldn't bring him back. It shouldn't affect anything though.
	(neutral) Oh. Well. He had a good run, the little fellow.
	- Yeah, I've never seen that happen before...
```

</details>

## Day 4: Monday, June 3, 1996
_clear, warp 0.45_

**Remembers:** as the day starts: sign windows noises

### 0401 Young entrepreneur (leaves the computer)
**What this visit is for:** As he sets the computer down, its CD tray goes out and in. He says the mouse moves by itself when he dials up with the modem; the player can't test that, he only tells it. Asked more, he admits an email with a "business opportunity" that he answered. The game doesn't push the emails, but this is the first hint to read them.

**Problem:** Email Virus. Post-it: "CD-tray keeps on opening and closing"

<details><summary>Drop-off: 5 lines</summary>

```
(neutral) Hello. New day, new obstacles to overcome on the path to success.
- Oh, I can see your computer is acting up again.
- That is not normal behavior.
(problem) Yeah. I mean, I can't concentrate when the CD tray is going in and out all the time. And every time I connect to the internet the mouse moves around by itself.
- That sounds really weird. Did you change anything lately?
(thinking) I didn't change a thing! Except maybe my future. I got this email with an excellent business opportunity so I'm now waiting to hear back from them.
- Sounds like you will have a brilliant future...
- Maybe an email virus then...
(neutral) Well, I trust you to take care of it!
(irritated01) And as I like to say: Time is money!
- I know, I know.
```

</details>

<details><summary>Pick-up: 2 lines</summary>

```
(irritated02) Now let's hope this was the last time I get interrupted on my mission for greatness.
- Fingers crossed.
- Just don't click on things you do not know what they are and you'll be fine.
(happy) Nice chatting with you but I have no time to waste! See you at the after work!
- ... when is it even?
```

</details>

### 0402 Handsome dude (leaves the computer)
**What this visit is for:** A jock who doesn't care about computers, but his colleague at work has a cool screensaver, and he wants it too. The fix is the Pipes. No Cambion.

**Problem:** Screensaver. Post-it: "Wants a good-looking screensaver"

<details><summary>Drop-off: 5 lines</summary>

```
(neutral) Well hello there! I was hoping you could help me with kind of an urgent matter.
- Welcome to Compufun! I'll do my best to help. Tell me more.
- Urgent, huh? Haven't heard that in awhile.
(problem) You see, an attractive guy like me needs a matching screensaver.
- You want me to... change your screensaver..?
	(happy) Exactly! To something suiting my formidable person. I heard there's one with pipes or cables or whatever?
	- Sure! I know just the perfect one.
	- It's one of my most expensive services and I'm actually fully booked but for an extra fee I'll make an exception for you and let you skip the line.
	- What the actual...
	(happy) Excellent!
	(neutral) I'll be back to pick it up soon!
	- Have a Funtastic day!
```

</details>

<details><summary>Pick-up: 4 lines</summary>

```
(neutral) Thanks for taking care of my problem so swiftly! I'm very excited to see my new screensaver!
- It was a tedious process but after thorough analysis I have managed to find the perfect fit.
- I truly hope it will meet your expectations.
- It was a tight game between the aquarium, the 3D pipes, the maze and the other "attractive" options...
(happy) Let me see it this instant!
- Behold! The most attractive screensaver there is!
- Here we go...
(happy) WOW! It's even better than I could've imagined! So cool! So futuristic! Formidable! And most important of all: Attractive! Just like me!
(neutral) I will definitely recommend your services to the other gentlemen at the club.
- Uhm.. Thank you? Have a great day!
```

</details>

### 0403 Skater bro (leaves the computer)
**What this visit is for:** His computer runs Cambion. He leaves it for a defrag, which finishes in the afternoon of day 5.

**Problem:** Defrag. Post-it: "Computer is sluggish"

<details><summary>Drop-off: 5 lines</summary>

```
(happy) Yo, me again.
+ How's the board?
	(happy) Rad. Learned a new trick yesterday.
+ So, what's your problem?
	(problem) Everything's just slow and sucks, man. Can't even watch my pics without waiting for ages.
	+ Is the whole computer slow?
		(thinking) Kinda, yeah. Everything takes forever to open.
	- OK, leave it with me. [end]
		(happy) Cool. Call me, dude.
```

</details>

<details><summary>Event: 5 lines (Placeholder for the writers: he pops up too early to ask whether his computer is done; the defrag runs until day 5.)</summary>

```
brief: Placeholder for the writers: he pops up too early to ask whether his computer is done; the defrag runs until day 5.
(happy) Yo! Is my computer done yet?
- Not yet. I'll call you when it's ready.
	(neutral) Aw, man. Okay, okay.
- You only just left!
	(thinking) Time flies when you're shredding, dude.
(neutral) Later, dude! [leaving]
```

</details>

## Day 5: Tuesday, June 4, 1996
_rain, warp 0.6_

RAINY DAY
Late corruption signs start at noon.
Closing: the Open sign, then the posters jump off the walls like the Solitaire win, then the signs on the counter follow as it gets dark. The next morning all is normal again.

**Remembers:** at closing, until the next morning: posters bounce

### 0501 Hat guy (leaves the computer)
**What this visit is for:** He took one part out and put the others in the wrong places. "I'm fixing it, it'll be super good."

**Problem:** Hardware Puzzle. Post-it: "Computer doesn't start"

<details><summary>Drop-off: 5 lines</summary>

```
set sign_bell_sound
(neutral) Howdy, partner!
- Hat guy! I mean, hello, sir!
- Welcome back! Partner...
(happy) You will not believe your eyes, fellow hacker, but I'm fixing my computer. It'll be super good!
- Really now...
- So what brings you here then?
(problem) Well... Currently it doesn't start. But it makes no sense whatsoever.
- Did you change anything?
- How so?
(irritated01) I only took out some unnecessary parts and rearranged the rest to my new optimized super flow!
- ...you did WHAT? Nevermind, I'll take care of it.
- ...
(happy) Nice to collab!
- Yeah. That's the word.
```

</details>

<details><summary>Pick-up: 2 lines</summary>

```
(neutral) Howdy Hacker! How's our project coming along?
- "Our project"...?
- I found the issue and fixed it. Remember that certain hardware parts need to be in their correct place for them to work at all.
(happy) You're a star!
- Just [sigh] doing my job.
```

</details>

### 0502 Office girl (leaves the computer)
**What this visit is for:** A colleague's prank (desktop_prank). Special event, the Skater jumpscare: while the player works on the Hat guy's hardware, the Skater pops up from behind the counter, as if he had hidden there: "Is my computer done?" When the player zooms out, he stands as usual; a short talk, "OK, I'll wait", and he leaves.

**Problem:** Desktop Prank. Post-it: "Icons don't open"

<details><summary>Drop-off: 6 lines</summary>

```
(angry) Mr IT-guy! I have NO IDEA what happened but my computer is acting up AGAIN!
- Welcome back and tell me more!
	(problem) My programs won't open! See for yourself!
- No idea you say...
	(problem) I swear! I just opened my computer and it was like this!!

- What do you mean?
	(angry) I can't click on any of the icons on my desktop! It's like they are all frozen in place.
	(irritated01) I absolutely cannot work like this!
	- That sounds odd!
	- I feel you girl!
	- I'll take a look. It's probably nothing major, like last time.
	(neutral) Well, Nick says the trusts you and you fixed my issues earlier this week so I hope you'll figure this one out as well mr IT-guy.
	- I will do my absolute best. Have a Funtastic day!
```

</details>

<details><summary>Pick-up: 8 lines</summary>

```
(neutral) This is starting to feel like my second home. Did you figure it out mr IT-guy?
- It was an easy fix. All is back to normal. Nothing to worry about.
	(happy) You're truly the best!
	- Thanks. See you around. Oh, and hey - Don't leave your computer unattended!
- You didn't by any chance leave your computer unattended again..?
	(neutral) What do you mean "again"!?
	- ...I think someone is playing pranks you!
		(thinking) Playing pranks...?
		(irritated03) Oh.. my..god!
		(irritated02) It's NICK isn't it!?
		(thinking) I THOUGHT he has been acting weird around me. I thought he didn't like hanging out with me anymore!
		(happy) But It's OBVIOUSLY just because he's sneaking about orchestrating these HILARIOUS Hijinks to brighten my day! Thank you for fixing my computer! I'm off to the office to prank him RIGHT BACK!
		- Have a... Funtastic day...
```

</details>

### 0503 Nice guy (leaves the computer)
**What this visit is for:** A calm errand. The Skater picks up his defragged computer this evening, with a special dialogue: he is hooked and needs it back.

**Problem:** Bad Gpu. Post-it: "Blue screen of death"

<details><summary>Drop-off: 6 lines</summary>

```
set sign_win_trash
(neutral) Hi there! No rush at all, I know you're busy.
- Welcome to CompuFun! Wet out there?
- You seem a bit... moist?
(happy) It's pouring. But the plants are happy, so I'm happy.
- So, how can I help you?
- Anyway, what seems to be the problem?
(problem) My computer starts, and then the whole screen goes blue with white text.
- Ah, the Blue screen of death...
	(neutral) Wh-what did you say?
	- Um... nothing! Nothing... I'll take a look at it as soon as possible!
- Ouch, that's not very good.
	(problem) That's what I thought too!
	- Good news is that I'll probably be able to fix it.
- A very nice clue. I'm sure I can fix it in a jiffy.
(happy) I'm so relieved! See you soon!
- Take care out there!
```

</details>

<details><summary>Pick-up: 2 lines</summary>

```
(problem) So, did you get to the bottom of that blue screen?
- Yep! All fixed now!
- No more blue!
(happy) You're a star!
- Just doing my job. Have a Funtastic day!
```

</details>

## Day 6: Wednesday, June 5, 1996
_clear, warp 0.8_

Closing: the CompuFun logo reads CambIon, hidden by the ceiling lights the same way; it stays blue.

**Remembers:** as the day starts: hat guy runs cambion, sign customer x, sign win95 boxes; at closing, for the rest of the week: sign logo cambion; at closing, until the next morning: shop windows

### 0601 Young entrepreneur (leaves the computer)
**What this visit is for:** The deletion event. A Win95 [x] floats over him all of day 6, also when he picks up, and only that day. A click deletes him: he and his computer vanish (also from the counter) and are never mentioned again, except at the end. His voice glitches with Cambion.

**Problem:** Gpu Overheating. Post-it: "Visual artifacting"

<details><summary>Drop-off: 4 lines</summary>

```
(irritated02) I didn't think we'd meet again so soon but as you understand there are things hindering my way to the millions.
- What's wrong this time?
- Millions? Of... dollars?
(problem) Just start it and you'll see what's wrong.
(irritated03) Everything is glitching and it just disturbs my workflow!
- Okay, I'll take a look!
(happy) Great! And as I like to say...
- Time is money. Yeah, I know, I know.
```

</details>

<details><summary>Pick-up: 3 lines</summary>

```
(angry) Give me that! I have no time to waste! Fame and fortune awaits!
- Woha! Take it easy man. I've fixed the error.
- I think I found the issue. It should work now.
(irritated03) I sure hope so because I have no time for these technical shenanigans trying to deprive me of my glorious future.
- ...
(irritated03) TIME IS MONEY!!!
- ...bye.
```

</details>

### 0602 Top hat man (leaves the computer)
**What this visit is for:** A rich mogul (Cole Vanderbilt on his computer). He wants his hard drive replaced, won't say what's wrong with it, and insists that the old one is thrown away.

**Problem:** Replace Hard Drive. Post-it: "Replace the hard drive"

<details><summary>Drop-off: 5 lines</summary>

```
set sign_clippy_jumpscare
(neutral) Good day, dear sir. I come in a matter of great importance.
- Welcome to CompuFun!
- Tell me more and I'll see if I can help you.
(happy) I must say I really appreciate your store! So small and out of the way. Just perfect.
- Thanks, I guess...
- So, how can I help you?
(thinking) I really need to get my hard drive replaced.
- What's wrong with it?
	(angry) That's really none of your business! Prying like that will not get you far in life.
	- Oh, I'm sorry. I didn't mean to pry. Just trying to do my job.
	- Woha man, calm down.
	(neutral) Just change the hard drive. And don't forget to throw away the old one.
	- Don't worry we always throw away the parts we don't use.
```

</details>

### 0603 Activist guy (leaves the computer)
**What this visit is for:** He has seen what happens and leaves town. He just leaves his computer and leaves, without a problem: "I would recommend you stay away from tech as well." Digging deep in it finds his research. With a lot of time: he has downgraded his OS. His narrative ends here.

**Problem:** none

<details><summary>Drop-off: 8 lines</summary>

```
(neutral) Dude.
- What?
- Are you ok? You look a little...
(irritated03) Listen. The bogon flux around here is off the charts. Do what I'm doing. Pack up and leave.
- Uuh...
- I can't really leave. I promised to take care of the store this week.
	(irritated02) Forget the store.
- What do you mean "bogon flux"?
	(irritated02) It's in the computers. Something's spreading, box to box.
	- Spreading how?
		(irritated03) I don't have time to explain. Figure it out.
	- Yeah, I've been noticing some strange things myself.
		(irritated01) We're running out of time.
(irritated02) I would be halfway to the coast by now if I hadn't come by to warn you. Just scram already. (irritated03) Or don't, for all I care!
- Okay, thanks for the heads up. What about your computer?
	(neutral) I always help when I can. About the computer... (angry) You can keep it - I'm planning on staying away from any tech for the foreseeable future.
	- Okay...? Stay safe, I guess!
```

</details>

## Day 7: Thursday, June 6, 1996
_clear, warp 1.0_

The ending times. The week ends after it, so anything goes.
After the evening, space and time bluescreen.

**Remembers:** as the day starts: sign customer x is false, sign win phone, sign pipedream; at closing, for the rest of the week: sign pointer escape is false

### 0701 Hat guy (leaves the computer)
**What this visit is for:** Newly infected. He only wants to show off his "super computer": "I just removed all the unnecessary parts and this time I succeeded!" Opened, it has no parts and runs anyway, on Cambion. He leaves it with the player: "Keep it until you have time to take a closer look! I'll be back for it later!"

**Problem:** No Parts. Post-it: "Take a closer look at the super computer"

<details><summary>Drop-off: 5 lines</summary>

```
(neutral) It is DONE!
- What?
- You again...
(irritated03) I have finally created it! THE SUPER COMPUTER!
- Woha! How did you do that?
- Really now...
(problem) I just removed all the unnecessary parts and this time I succeeded!
(irritated02) Take a look immediately!
- O-oh, okay.
	(irritated03) You know what! Keep it until you have time to take a closer look! I'll be back for it later!
	- ...thanks...
```

</details>

### 0702 Office girl (no computer)
**Comes when:** gone young entrepreneur

**What this visit is for:** The Young entrepreneur was deleted on day 6: the Office girl comes without a computer, desperate.

**Problem:** none

<details><summary>Drop-off: 12 lines</summary>

```
(despair) HE IS GONE! [voice angry]
- Woha! Calm down! Who is gone?
- Your computer? Or...?
(irritated03) NICK! GODDAMNIT!
(irritated02) He didn't show up to work and when I went by his apartment it.. wasn't THERE anymore. The building had just VANISHED! And everyone at work pretends he doesn't exist!
(despair) But he was here earlier this week! RIGHT!? Brown hair in a bun, always wears white shirts. You remember? [voice problem]
- I mean, yeah. He was just here the other day. Why do you think he's gone? I'm sure he's...fine!
	(happy) Oh, thank god! I'm not insane: You remember him!
	(thinking) He didn't show up last night when we were supposed to... nevermind.
	(irritated01) He just doesn't usually disappear like this. And the weirdest thing is that noone in the office remembers him.
	(despair) I feel like I'm going insane here. I NEED TO FIND HIM [voice irritated03]
- Nick, who?
	(despair) Don't you dare not remember him! [voice angry]
	(irritated02) I KNOW you do!!
	(irritated03) I'M NOT CRAZY
	(despair) I'M NOT! [voice angry]
```

</details>

### 0702 Young entrepreneur (no computer)
**Comes when:** not gone young entrepreneur

**What this visit is for:** The Young entrepreneur was not deleted: he comes in the Office girl's place, without a computer, as a special dialogue event now with glitched voice. What happens is open. An idea, not decided: he stands in front of the player, and when they turn to fetch parts he is there too, and when they look right...

**Problem:** none

<details><summary>Drop-off: 5 lines (He should only ask if the player has upgraded their Os in scary ways.)</summary>

```
brief: He should only ask if the player has upgraded their Os in scary ways.
(neutral) YOu nEeD to uPDaTE
- Uhm, sorry.. What?
	(neutral) DoN'T fORgeT to UpDaTE yUOr oS
	- My OS? What are you talking about? Are you hurt?
		(irritated03) UpDaTE yUOr oS uPDaTE UPdatEUPDATEupdateOsOsososososososososososoooooooooo
		- Whoa - Calm down! [end]
- My Os? We just run an old database here..
	(neutral) UpDaTE yUOr oS You NeEd tO
	- Are you ok?
		(irritated03) uPDaTE uPdATE OoooooS UpDaaatE
		- Are you alright? Do you need medical attention or something? [end]
```

</details>

### 0703 Skater bro (leaves the computer)
**What this visit is for:** Noticeably corrupted. His voice is strange, and he walks in very slowly with the computer. As he sets it down, a little blood seeps out under it. "I upgraded the computer, I just want to check the function." Inside, his organs have replaced the parts: kidneys (RAM), heart (motherboard), lungs (fan), liver (GPU), brain (hard drive), spleen (CPU); CompuFunDB doesn't list that symptom. It works: plain Cambion, nothing odd in Windows. He leaves it. Throwing the organs away and putting in new parts works too, but when the player calls, nobody answers. Blood stays on the counter for the rest of the game.

**Problem:** Organ Failure. Post-it: "None"

<details><summary>Drop-off: 3 lines (That cambion has taken over the mind of Skater bro enough for him to give his organs to the computer.)</summary>

```
brief: That cambion has taken over the mind of Skater bro enough for him to give his organs to the computer.
(irritated01) I've updated my OS. I'm it. It's me. It's so fast now.
- Wow, man - Are you ok? Is that blood?
	(irritated03) The computer was to slow. But I figured it out! It needed more! More everything! I need it to go faster and it needed parts. I gave it parts. Parts of me.. So it could go faster!
	- What are you talking about? Parts of you? What the hell have you done!?
		(irritated01) I.. I'm a little tired. I'm going to go away and lay down now. I am slowing. But the computer is fast now. The OS can run free.
```

</details>

<details><summary>Phone: 0 lines</summary>

```

```

</details>
