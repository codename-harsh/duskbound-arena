# Duskbound

**[Play in your browser](https://codename-harsh.github.io/duskbound-arena/)**  ·  [Fighter guide](https://codename-harsh.github.io/duskbound-arena/guide.html)  ·  [Step through a fight](https://codename-harsh.github.io/duskbound-arena/Footwork.html)  ·  [Timing trials](#how-late-can-you-move)

[![Duskbound title screen with a shadow warrior against a gold moon](media/title.jpg)](https://codename-harsh.github.io/duskbound-arena/)

Try the same opening twice. Walk toward Aya, throw a kick and follow it with a strike. On the third pass, stop just short of the kick. If Aya has started to guard or retreat, you have a chance to close the gap on your own terms.

That little exchange is the idea behind **Duskbound**, a free 3D shadow fighting game by [Harshvardhan Singh](https://github.com/codename-harsh). A duel gets interesting when a move that worked a minute ago starts giving you trouble.

There are eight fighters, eleven weapon loadouts and two arenas. The browser edition runs on desktop and mobile. No download or account is required.

## A good first fight

Pick **Practice**, keep Ren and Aya, then open **Training → Counter into combo**. Let the demonstration play once. When the dodge cue appears, tap **U**. As the counter bar turns green, press **J**, then **J** twice more. The return strike counts as the first hit of the chain.

![Ren completing the counter lesson at Ember Pass. The game shows the input sequence, three hits and 30 damage.](media/counter.jpg)

If the last hit misses, try tapping once per impact. Holding the button also works for Ren, but the rhythm changes. You can slow the drill down, record an attack for the other fighter and loop it until the timing feels familiar.

| Mode | What to try |
| --- | --- |
| Adaptive duel | Play a best of three or five. The rival changes tactics and climbs a difficulty level each round. |
| Ascent | Clear four gates or take the endless route and see how long you can hold on. |
| Daily trial | Fight the matchup chosen for that UTC day and improve your personal best. |
| Local versus | Grab a second player and share one keyboard. Each side gets its own fighter and weapon choice. |
| Online arena | Find a rival in the public queue or invite a friend to a private match. First to two rounds wins. |
| Practice | Switch between a still target, high guard, low guard or a sparring partner who fights back. |

## Play against a friend

Open [Duskbound](https://codename-harsh.github.io/duskbound-arena/) on both devices and choose **Online arena**. Pick a nickname, fighter and weapon. One of you selects **Create private room**. Send the six-character code to your friend, who enters it under **Room code** and selects **Join**. You can request a rematch after the fight. Opening the pause menu leaves the other player free to keep fighting.

![Two players facing off in a local test of a private room](media/online.jpg)

*This screenshot uses a local test server. The ping in the corner reflects that setup. Your network route and the room location determine the live figure.*

### Voice chat and input delay

Press **V** or tap **Mic off** during a private fight. Both players must opt in. **Voice live** means the connection is ready. Tap again to turn off your mic and leave voice chat. The game releases the microphone at the end of the match. Voice starts off again for a rematch.

Audio travels directly between browsers over WebRTC. The game server passes connection details between the two players and never receives an audio stream. Direct calls can reveal your network address to your opponent. Share the room code with a friend you trust. If a network blocks direct connections, voice may fail while the match keeps running.

**Direct play** is on by default in private rooms. Use it with a friend you trust because the connection can reveal your IP address to your opponent. Either player can turn it off before creating or joining a room. Public matchmaking always uses the server. Voice chat has a separate switch.

In a private match, look at the bottom left of the screen. **DIRECT** measures the round trip between the two browsers. **ROOM** measures the round trip to the Cloudflare server that runs the match. A friend nearby can have a much shorter route to you than the server does. If you see only **ROOM**, the server is carrying inputs while the direct connection starts or when the network blocks it.

Each browser runs both fighters at 60 simulation steps per second. When you strike, the game can show the swing, contact and recoil as they happen. It sends the same button change to your friend and the server. The first copy to arrive is enough. A late block can change the outcome, so the browser replays the affected steps and smooths out position corrections. The server checks both players' inputs and decides damage and round results.

**Find match** pairs you with the next person in the queue. If nobody else is waiting, you can cancel the search and try a Daily trial while you arrange a match with a friend.

### How the global leaderboard works

Finish a **Daily trial** while connected and look for **Verified** on the results screen. The server plays back your inputs, calculates the score and keeps your best run. Open **Leaderboard** to see the top 20 for **Today** or **All time**. The challenge changes at midnight UTC. Online duels are separate from these rankings.

Use a public nickname. Scores belong to a randomly assigned browser profile ID. If you clear site data or switch browsers, the old score can still appear, but the game will treat you as a new player. Rival memory stays on your device.

GitHub Pages serves the game. A Cloudflare Worker connects both players to one match simulation over WebSockets. A SQLite-backed Durable Object stores the verified scores. The free service has [usage limits](https://developers.cloudflare.com/durable-objects/platform/pricing/). If the arena is unavailable, solo play and same-keyboard duels still work.

### Reading a fight in silhouette

Look at the fighters from a distance. Ren's helmet sweeps back in three layers. Vesper has a violet seam along the folded hood, while Onyx carries a pair of tall horns. Each of those forms turns with the head. The bright line at the eye helps you see a change of direction. Cloth and hair trail the motion of a step. The darkest parts of the armour stay solid, with a fine screen tone across the lit surfaces.

![Vesper and Onyx in a practice bout at Winter Shrine](media/ink.jpg)

## How the fight changed

The easiest way to see the difference is to put Ren and Aya in the same arena across the releases. The first two images below were captured by running the archived browser builds.

| [First release · 6d27016](https://github.com/codename-harsh/duskbound-arena/commit/6d27016) | [Projected courtyard · 297c438](https://github.com/codename-harsh/duskbound-arena/commit/297c438) |
| --- | --- |
| ![Two flat silhouettes facing each other against an orange sky](media/first-duel.jpg) | ![The next release adds armour highlights, a floor ring and lanterns](media/courtyard.jpg) |
| The sharp outlines made it easy to read the gap between the fighters. With both feet on one line, a retreat was often the only way to make a swing fall short. | The floor ring, lanterns and joint shading made the space easier to read. The fighters still had to meet along a single line. |

### Moving off the line

[The 3D release](https://github.com/codename-harsh/duskbound-arena/commit/797c9b5) gave both fighters a second direction of travel on the ground. Drag the camera up and the spacing becomes obvious. A blade can pass in front of your shoulder even when the side view makes it look like a hit.

| Default camera | Looking down the line |
| --- | --- |
| ![Ren and Aya in the current Ember Pass ring](media/ember-duel.jpg) | ![The camera rotated above Ren and Aya to show their stance and weapon alignment](media/camera.jpg) |

A fighter turns to face the other player before committing to a strike. During the swing, the game checks how far along the attack the target is and how far to the side they have moved. This gives a straight cut a narrow path. Sweeps cover more ground. A late sidestep can still get caught.

One bug showed up when both fighters attacked across the ring. A clash pushed them left and right even when they were standing almost directly in front of one another from the camera’s point of view. The game now applies the push along the attack direction. There is a test for that exact position.

### Why a hit can feel heavy while movement stays light

- **Before contact**, the arm follows the grip. The shoulders turn, the elbow bends and the feet adjust to the stance. A long shaft needs room for both hands.
- **At contact**, a short hit stop gives the eye time to register the blow. The defender starts reacting during that pause. The next input can be queued while the two fighters are still in contact.
- **After contact**, the next move starts from the previous pose. The body keeps travelling through the transition. A finishing hit gets a brief camera push and a slower release. Reduced motion tones those effects down.

The fight simulation advances 60 times a second. The renderer blends between those steps. Three.js draws the fighters and courtyard with WebGL 2, and a canvas layer handles the health bars and cues. The poses are animated procedurally. The Classic view is still available in Settings.

## Pick a fighter

![Vesper facing Onyx at Winter Shrine, with the scythe and war hammer held at very different angles](media/winter.jpg)

| Fighter | Weapon | Signature art | Try this |
| --- | --- | --- | --- |
| Ren | Moonblade | Red horizon | Learn the three-strike rhythm, then change weapons while keeping the same opponent. |
| Aya | Twin knives | Ghost step | Get inside a long weapon’s reach before committing to a chain. |
| Goro | Iron fists | Earth splitter | Punish a missed swing from close range. |
| Iori | Reed staff | Rising tide | Stand where the end of the staff catches a forward step. |
| Vesper | Eclipse scythe | Night harvest | Pull a distant rival in and follow with a short strike. |
| Kaida | Twin swords | Split sky | Stay close for the second cut, which comes six ticks after the first. |
| Ryo | Dusk katana | Still lightning | Time the draw as a strike approaches. The opening of the move is vulnerable. |
| Onyx | War hammer | Fault line | Catch a grounded opponent with the wave. On defence, jump or guard low. |

Ren also carries the **Dawn spear**, **Rift axe** and **Gauntlets**. Pick Ren, open **Weapon** below the portrait and try the same drill with each loadout. You can feel the difference most clearly if you keep the starting distance fixed.

## How late can you move?

The scythe reaches farther than the katana. Does that make it harder to avoid? In this particular setup, Aya had **more time to move against the scythe**.

![Results of 99 sidestep trials. Each row compares weapon reach and nine different delays before Aya sidesteps.](media/step.svg)

Each row starts from a fresh Practice round. The attacker stands at 650 and Aya at 805, both at zero depth. The attacker taps neutral **J** once. Aya holds **Near** from the selected tick onward. A filled square means she lost health during the first 25 ticks. A ring means she escaped.

At a delay of two ticks the katana connected. The scythe first connected at five and the hammer at six. The left bars show each loadout’s base reach in game units. Individual attacks also move the fighter, so base reach alone won’t tell you which swing lands first.

[Download all 99 trials as CSV](media/trials.csv) · [Watch a katana counter](https://codename-harsh.github.io/duskbound-arena/Footwork.html?weapon=katana&sequence=counter) · [Watch a scythe backstep](https://codename-harsh.github.io/duskbound-arena/Footwork.html?weapon=scythe&sequence=retreat)

## What the rival remembers

The rival keeps track of seven kinds of action. Strikes, heavy attacks, kicks, lows, aerials, guards and signature arts each have a weight. An action adds one to its own weight after all seven weights are multiplied by 0.91. Old habits gradually matter less.

![A line graph of eight strikes followed by eight kicks. The kick weight overtakes the strike weight at action 13.](media/rival.svg)

In this small experiment the first eight actions were strikes. Then came eight kicks. By the **fifth kick**, the kick weight had overtaken the strike weight. [The underlying observations are here](media/rival.csv).

That graph shows one part of the decision. The game also tracks what usually comes next, and whether the previous attack hit, was defended or missed. A rival can pick up on a repeated follow-up even if your opening moves vary.

The starting difficulty can be **Novice**, **Adept**, **Master** or **Eclipse**. A longer duel gives the rival more chances to adapt. If the match goes the distance, here is what to watch for.

| Round | Approach | A useful adjustment |
| --- | --- | --- |
| 1 | Outboxer | Close in as a long kick misses. |
| 2 | Counter | Leave a beat between your first two attacks. |
| 3 | Breaker | Step back from the knee and catch the recovery. |
| 4 | Rushdown | Meet the end of a dash with a low strike. |
| 5 | Mimic | Change the opener your rival has started copying. |

## Controls and finishers

| Action | Player one | Player two |
| --- | --- | --- |
| Run left or right | A / D | ← / → |
| Jump or crouch | W / S | ↑ / ↓ |
| Sidestep far or near | Q / E | O / P |
| Strike or kick | J / K | B / N |
| Guard | L | M |
| Dash | U | G |
| Signature art | I | H |

**Drag across the ring** to change the view. Press **C** to put the camera back. Use **Esc** for match options. Hold a direction with Guard to move behind your defence. Try **S + U** for a low slide or **U** in midair for one air step.

<details>
<summary><strong>All eleven weapon routes, including the quick and power endings</strong></summary>

Face right for the inputs below. Swap A and D when facing left. Land the opening pair, then choose one ending. A plus means press together. An arrow means wait for the next input.

| Weapon | Opening | Quick | Power | Dodge counter |
| --- | --- | --- | --- | --- |
| Moonblade | K → A+J | D+J · Half moon | S+K · Nightfall | Moon turn |
| Twin knives | J → S+J | A+J · Sidewinder | K · Fang lift | Pinprick |
| Iron fists | J → D+J | A+J · Liver shot | D+K · Hammer fist | Check hook |
| Reed staff | K → S+J | D+J · Reed lift | D+K · Floodgate | Reed check |
| Eclipse scythe | K → D+J | D+J · Crooked fang | K · Grave bell | Sickle turn |
| Twin swords | K → A+J | S+J · Split current | D+K · Heron wings | Scissor step |
| Dusk katana | K → S+J | A+J · Silk cut | K · Thunder ascent | Flash draw |
| War hammer | J → A+J | S+J · Bell ringer | S+K · Forge lift | Iron check |
| Dawn spear | K → D+J | A+J · Needle point | D+K · Sky hook | Stop thrust |
| Rift axe | K → S+J | S+J · Back bite | S+K · Root breaker | Axe return |

[Open Footwork](https://codename-harsh.github.io/duskbound-arena/Footwork.html) to step through any of the eleven loadouts. Each has ten playback sequences, including both endings and two ways to counter.

</details>

### On a phone

<img align="right" src="media/mobile.jpg" width="168" alt="Portrait layout with a movement pad, Far and Near buttons and attack controls">

The left pad reads diagonals. Slide from right toward the upper corner to jump forward. Return to the centre to stop. Far and Near control movement across the ring.

One of the last problems showed up while sliding a thumb from Far to Near. The original touch handler only looked for attack buttons once the finger started moving. It could hold the old direction and even throw a strike if the thumb wandered far enough.

The fix keeps each gesture in the group where it began. The regression test presses Far, slides to Near, crosses Strike, returns to Far and lifts. It checks the active controls at every step.

For local two-player matches, use a keyboard. For a lighter rendering load, open Settings and switch the visuals to Classic.

<br clear="right">

## Release checks

A short local run in headless Edge sampled **366 frames** while running, striking, dodging, jumping and kicking. The viewport was 1600 × 900 and the drawing surface was 1525 × 858. These numbers describe one machine and one run.

| Measurement | Median | 95th percentile | 99th percentile |
| --- | ---: | ---: | ---: |
| Time between frames | 16.7 ms | 17.0 ms | 17.1 ms |
| Time in the frame callback | 4.0 ms | 6.7 ms | 7.9 ms |

No sampled interval exceeded 25 ms. The sample starts after warm-up, so it leaves out first-load shader compilation. Frame callbacks measure the browser's work submitting a frame and updating game state. They don't measure the full delay from a key press to a visible hit.

| Check | What passed |
| --- | --- |
| Combat and rules | 129 automated tests covering movement, equipment, combat, round changes, replay and input handling |
| Animation | 110 weapon sequences played through in the Footwork viewer |
| Browser | Six viewport sizes from 360 × 800 through 1920 × 1080, including landscape touch, plus simulated gamepad input |
| Local server | Two clients agreed on results. Room codes, matchmaking, rematches, disconnects and daily replay checks worked in local tests. |
| Live arena | Two separate browser profiles joined the same private room from the public game link. A third opened both global boards. The server rejected an incomplete replay. We tested successful score writes in an isolated database to keep the public rankings clean. |
| Public site | Desktop and mobile navigation, game metadata, the fighter guide, charts and a direct link to the scythe finisher |

## About this repository

This repository hosts the playable browser release, screenshots, guides, trial data and licenses. The development project and game server are maintained separately. To run the published version locally, download this repository, serve its root with a static web server and open the local address it prints. For example, with Python installed, run `python -m http.server 8000 --bind 127.0.0.1` and visit `http://127.0.0.1:8000/`.

If you find a bad hit, [open an issue](https://github.com/codename-harsh/duskbound-arena/issues/new) with the two fighters, weapon, inputs and browser. A short clip of the **Last exchange** replay is especially helpful.

Duskbound © 2026 Harshvardhan Singh. [Game credits and terms](LICENSE.txt) · [Three.js](three-license.txt) · [Cinzel](cinzel-license.txt) · [Barlow Condensed](barlow-license.txt) · [Kenney impact sounds](https://kenney.nl/assets/impact-sounds) · [Kenney RPG audio](https://kenney.nl/assets/rpg-audio)

