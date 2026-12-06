# Stickman Playground

A paper-and-ink canvas toy where procedurally animated stick figures walk, run, jump, and get into kung-fu duels — optionally with wall-blasting superpowers, synthesized sound, and comic impact effects.

Built with vanilla JavaScript and the Canvas 2D API, bundled with Vite. No game engine, no framework.

## Features

- **Procedural stick figures** — every pose is computed from limb angles, so motion is smooth and resolution-independent.
- **Articulated poses** — a split hip → chest → neck spine, shoulder and hip anchors, and visible hands and feet give each stance a readable skeleton. Combat uses a chin-high guard, chambered kicks, and hip-driven punches.
- **Motion behaviors** — idle, walk, run, and a physically simulated jump with crouch, air, and landing phases.
- **Individual movement** — each figure gets its own walk/run speed, jump height, crouch timing, and landing rest, so a crowd never moves in lockstep.
- **Motion polish** — smoothed frame-to-frame velocity drives subtle head, torso, and arm lag; landings squash and settle; footsteps kick up dust; fast strikes leave short smear arcs. All of it respects `prefers-reduced-motion`.
- **Autonomous mode** — figures randomly switch actions on their own, each with a randomized "think" timer.
- **Chaos mode** — a top-bar toggle pairs every eligible figure into cross-color duels with randomly assigned, mismatched styles. Same-floor pairs fight immediately; figures on different floors run at each other across the stairs or off a floor edge. Every leftover immediately hunts the nearest valid enemy instead of standing around; if no nearby enemy remains, it helps a same-colored teammate. Dying or blasted-away targets are dropped immediately. Chaos fighters keep their current HP when they join or change roles; only new figures start at full health, and helper assignment or promotion never heals. Teams prioritize finishing an enemy they are already fighting, then the smallest or weakest remaining team, so attacks concentrate instead of spreading out. Helpers joining a teammate slide to the opposite side of the target, alternating front/back slots so they pincer instead of stacking. Helpers are also valid secondary targets: enemy helpers can be hunted and attacked, so the brawl can split into smaller fights instead of everyone ignoring them. A watchdog nudges anyone left standing or stuck on a staircase, so stale chase state cannot freeze a fighter for the rest of the round. Like manual fights, Chaos only pairs different-colored figures, so an odd leftover or a color imbalance can leave some figures without a partner; those figures join or start another fight instead of waiting. Same-colored crowds stay allies instead of fighting each other. When one color clearly dominates, the two smaller colors temporarily ally against it and stop fighting each other until the dominant team falls. The last color with a living figure wins the round, shown as a team-survival banner; if every figure dies, the round ends with “Nothing left.”
- **Ambient chatter** — idle figures on the same floor occasionally face each other and trade a short speech-bubble exchange, with style-specific lines for Wing Chun, Muay Thai, MMA, and Brawler. A figure may also walk over to start the conversation. Only one conversation runs at a time.
- **Fight spectators** — bystanders on the same floor sometimes wander over to watch a duel, comment on the action, and drift back to their own business when it ends.
- **Living sky** — the paper sky carries a sun and moon on a local 24-hour orbit, plus occasional drifting bird flocks. Night is a deep blue-violet, the celestial bodies fade near the horizon, and the birds thin out at night.
- **Kung-fu combat** — AI duels with approach, block, dodge, punch, kick, combo, 12-punch flurry, sweep, uppercut, flying kick, stagger, knockdown, launch, and get-up states. Hits use natural recoil poses and knockdowns fall, settle, and push back up continuously.
- **Health and defeat** — fighters carry a small health bar above their heads; blocks and dodges avoid damage, and a fighter at zero HP falls, lies for two seconds, rises like an angel with a halo and wings, fades out, and is removed. A survivable knockdown shows `DOWN!` and orbiting dizzy stars; only a fatal hit shows `K.O.`.
- **Fighting styles** — each figure can switch between Brawler, Wing Chun, Muay Thai, MMA, and Shaolin. Wing Chun uses a centerline guard, chain punches, a short back-hop burst straight, low heel kicks, and a compact parry; Muay Thai uses teep, roundhouse, knee, and elbow; MMA fights from a bladed lead stance and mixes a GSP-style lead-hand Superman punch, flying knee, high kick to the head, overhand right, low kick, a stop-hit burst straight, lead finger jab and chain punches, side and high kicks, low lead kicks, and a fast 12-punch combination at close range that alternates head and body shots; Shaolin uses a deep horse stance, tiger/crane palms, whirlwind high kicks, and close knees and elbows. Styles change guard poses, attack timing and range, and AI distance preferences.
- **Superpower** — give a figure the power with a toggle, then blast the nearest figure into the wall with knockback, slow-motion, impact typography, ink splats, and screen shake. Blasting a fighter also takes 20 HP off their health bar. Toggle the power off at any time, or press `R`.
- **Comic impact feel** — sprite-based dust and ink, persistent ground splats, starbursts, manga sound-effect words (`BAM`, `WHACK`, `DOWN!`, `K.O.`, `BOOM`) that fade out early so they never hide the action, tinted flashes, and hit-stop.
- **Synthesized audio** — a small WebAudio engine generates whooshes, impacts, footsteps, jumps, landings, blasts, and K.O. sounds. No audio files, with stereo panning by on-screen position and a persisted mute setting.
- **Cinematic camera** — a damped camera adds gentle idle framing, duel intro push-in, fight follow, K.O. focus, death rise, and blast tracking, with letterbox bars and a persisted toggle. Pointer input is inverse-transformed, so selection and dragging stay accurate while the camera moves.
- **Multi-level stage** — a paper/ink mezzanine and a left-side second-floor loft connected by a switchback staircase give the playground vertical space: figures climb stairs, jump between floors, fall off edges, and can be dragged onto any level. Duels lock to one floor once they start; challenging someone across floors sends the attacker up or down the stairs — or off a floor edge — first.
- **Six scenes** — blank paper plus five photo backgrounds (lake, factory, bridge, highway, floating island), desaturated behind a paper veil. The selection persists via `localStorage`.
- **Selection & dragging** — click, shift/meta/ctrl-click to multi-select, drag to move a group, or marquee box-select.
- **Remove figures** — select one or more figures and use the trash button in the selection chip, or press `Delete` / `Backspace`, to remove them. The playground can be emptied and Add still works.
- **Keyboard shortcuts** — `1–5` for motion, `F` fight, `P` toggle power, `B` blast, `R` revoke, `A` add, `M` mute, `C` cinematic, `Delete` remove selection.
- **Responsive, accessible UI** — the top bar and contextual action dock adapt to narrow screens, buttons expose `aria-pressed`, and `prefers-reduced-motion` trims particles, flashes, slow-motion, and camera motion while CSS disables transitions and grain animation.

## Getting Started

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev       # start the Vite dev server
```

Other scripts:

```bash
npm run build     # production build into dist/
npm run preview   # preview the production build
npm run check     # syntax-check the JavaScript modules
```

## Controls

### Mouse / touch

| Action | Result |
| --- | --- |
| Click a figure | Select it |
| Shift / Meta / Ctrl + click | Toggle selection (multi-select) |
| Drag a figure | Move the whole selection |
| Drag on empty canvas | Marquee box-select |
| Click empty canvas | Clear selection |

### Keyboard

| Key | Action |
| --- | --- |
| `A` | Add a stick figure |
| `1` | Idle |
| `3` | Walk |
| `4` | Run |
| `5` | Jump |
| `F` | Fight the nearest enemy, pick a target, or cancel a chase / end the current duel |
| `Esc` | Cancel target picking or a chase |
| `P` | Toggle the superpower on or off |
| `B` | Blast with the superpower |
| `R` | Revoke the superpower |
| `M` | Mute or unmute sound |
| `C` | Toggle the cinematic camera and letterbox |
| `Delete` / `Backspace` | Remove the selected figure(s) |

### Toolbar

The top bar holds the always-relevant controls: **Add**, **Autonomous**, **Chaos**, **Scene**, **Sound**, and **Cinematic**. The selection chip beside the wordmark shows the current selection, its color swatch, the superpower state, a small × to revoke the power, and a trash button to remove the selection.

Selection actions live in a floating dock at the bottom of the screen. It appears whenever a figure is selected and sits inside the cinematic letterbox bar when cinematic mode is on:

- **Motion** — set the selection to Idle, Walk, Run, or Jump.
- **Combat** — start/stop a duel, pick among several enemies, chase someone on another floor, toggle the superpower on or off, and blast with it.
- **Style** — choose Brawler, Wing Chun, Muay Thai, MMA, or Shaolin for the selection. Mixed selections show **Mixed**, the selector locks during a duel, and new figures inherit the last chosen style.

## How It Works

The game loop, rendering, physics, AI, and input live in [`src/main.js`](src/main.js). Camera math and screen/world transforms live in [`src/camera.js`](src/camera.js). Sound is generated by [`src/audio.js`](src/audio.js). The top bar and action dock markup are in [`index.html`](index.html), with styles in [`src/style.css`](src/style.css).

### Render loop

The `frame()` loop in [`src/main.js`](src/main.js) uses `requestAnimationFrame` with a delta capped at 50 ms to avoid huge jumps after tab switches. Each frame it:

1. Scales the timestep for hit-stop or slow-motion.
2. Advances figure physics, Chaos pairing, ambient chatter, bird flocks, timed effects, and persistent splats, then flushes any figures whose death sequence has finished.
3. Caches one pose per figure for the frame.
4. Updates the cinematic framing target and damps the camera toward it.
5. Repaints the cached scene only when it is dirty or the local minute changes.
6. Applies screen-space shake, then the camera transform, and draws the scene, birds, ground splats, shadows, figures, marquee, and effects in world space.
7. Restores the camera, draws any screen-space speech bubbles, applies the tinted flash overlay, and syncs the selection chip at ~10 Hz.

The scene is rendered once to an offscreen canvas on resize, scene change, or local minute change, so photo backgrounds cost almost nothing per frame.

### The stick figure model

Figures are assigned one of three visual heights: short, medium, or tall. Height affects the pose, face, shadow, health-bar position, and hit-testing visuals, but not combat range, damage, timing, AI, or HP.

`StickFigure` stores position, facing, behavior, animation phase, velocity, and combat state. Its `pose()` method builds a split torso (hip → chest → neck) with shoulder and hip anchors, then attaches two-segment arms ending in hands and two-segment legs ending in feet and toes. `draw()` renders the articulated skeleton, expressive face, motion-trail ghosts, selection ring, power glyph, speed lines, and ground shadow.

Idle uses a relaxed contrapposto with asymmetric knees and separated arms. Walk plants the front foot with a heel/toe stroke; run adds a flight phase, pointed feet, and stronger arm drive. Jump poses cover crouch, airborne extension, and a compressed landing. Combat stances use staggered feet, a chin-high guard, chambered knees, hip rotation into punches, and counterbalancing arms. These are visual poses only: hit ranges, timings, knockback, and AI balance are unchanged.

Gravity is a constant `1500 px/s²`. Horizontal movement is driven by per-behavior speeds — walk is 70 px/s and run is 200 px/s — multiplied by a per-figure randomized `speedMul` (0.9–1.25), with facing flips at the screen margins. Voluntary jumps also vary in height (`jumpMul` 0.92–1.12), crouch duration, and landing rest. Faster runners lean slightly more and draw longer speed lines, so movement differences read clearly.

Frame-to-frame position changes are smoothed into per-figure velocity and acceleration. Those values drive damped springs for the upper body, head, and arms (scaled down during authored attacks), add landing squash and settle, spawn small footstep dust puffs, and draw brief smear arcs on fast strikes. All of these are visual-only and are disabled or reduced when reduced motion is requested.

### Combat state machine

When two figures of different colors fight, `startDuel()` locks them to the attacker's floor and points them at each other; knockback stays inside that floor's bounds. Enemies on other floors are still valid targets: pressing **Fight** starts a single active chase, and the attacker runs to the nearest staircase (or a floor edge), climbs, descends, or drops, and closes in while the target waits and faces them. A chase cancels after a few seconds with `Can't reach`, on `Esc`/`F`, when either figure is dragged or blasted, or when the selection changes. `updateFight()` runs a per-figure state machine:

```
ready → approach → punch / kick / combo / sweep / uppercut / flyingkick
      ↳ block / dodge
      ↳ stagger / knockdown / launched / getup
```

`landHit()` checks range, honors block/dodge, subtracts health, rolls for knockdown, applies knockback, and spawns hit effects, hit-stop, sound, and impact typography. Staggered figures recoil with a timed guard and recovery step. Knockdowns use a continuous knee-buckle → hip-drop → torso-rotate fall, land with dust and a thud, lie grounded with the head rotated, then push up through hands and crouch instead of popping upright. A knocked-down fighter is dazed: small stars orbit the head until they recover, and the impact word reads `DOWN!`; `K.O.` is reserved for the fatal hit. Facing is frozen while a figure is down or launched. A fighter hit from behind by a Chaos helper or hunter turns, closes the gap, and keeps attacking that rear attacker until it drops, leaves, or stops fighting, then resumes its original duel opponent.

Every fighter starts a duel at 100 HP. A small bar above the head shows the remaining fraction and empties as hits land; blocks and dodges avoid damage entirely. At zero HP the fighter falls, lies for two seconds, then rises with a halo and angel wings, fades out, and is removed from the playground. Dying figures cannot be targeted, dragged, chatted with, or recruited as spectators, and the cinematic camera follows the rise before returning to normal framing.

Brawler keeps the original state set. Wing Chun, Muay Thai, MMA, and Shaolin route their signature attacks through a shared `strike` state driven by the `STRIKES` table, so each move has its own wind-up, hit windows, range, knockback, and recovery. Wing Chun closes distance with a back-hop burst straight, and otherwise favors chain punches, low kicks, and parries; Muay Thai uses teep and roundhouse at range and knee/elbow up close; MMA mixes the GSP-style Superman punch, flying knee, high kick to the head, overhand right, low kick, and a 12-punch flurry at close range, and also fights from a bladed lead stance with a stop-hit burst straight, chain punches, finger-jab overhands, side and high kicks, and low lead kicks; Shaolin opens with long high kicks and roundhouses before closing for tiger-palm overhands, knees, and elbows. The flurry fires alternating jabs, crosses, hooks, body shots, and uppercuts in quick succession, then closes with a heavy overhand knockdown finisher and a `12 HIT COMBO!` word; the head punches track the opponent's head while the body shots land at rib height, and filler hits use short reactions, no hit-stop, and slightly rising pitch so the sequence stays fast instead of stuttering. The combo aborts if the target blocks, dodges, goes down, or drifts out of range. The Superman punch is the signature hit: a lead low-kick feint, a short switch-step hop, and a straight lead hand while the rear hand stays by the chin — a deceptive range-closer rather than a flying leap, with its own launch/crash sound. Style is per figure, saved as `stickman.style`, and locked while a selected figure is dueling.

### Ambient chatter

When Autonomous is on, two idle figures on the same floor can strike up a short conversation. Nearby pairs stop and face each other; if nobody is close enough, a figure may walk over to someone 120–600 px away first. They take turns saying an opener and a reply in screen-space speech bubbles. Conversations avoid stairs, fights, chases, dragging, jumping, blasts, and spectators, and only one runs at a time. Dragging, combat, power, motion commands, and turning Autonomous off cancel the chat. Figures with the same fighting style occasionally use style-specific lines. Bubbles are drawn after the camera transform, so they stay upright and readable during cinematic zoom and rotation.

### Fight spectators

When a duel starts and Autonomous is on, up to two bystanders on the same floor may walk over to watch. They pick a viewing spot outside the pair, on their own side of the action so they do not walk through the fight, and stay out of combat. Spectators face the fighters and occasionally comment in a speech bubble, using generic lines or style-aware lines such as “Keep the centerline!” and “Elbows up!”. Only one spectator comment appears at a time. When the duel ends they linger for a moment, possibly say a final line, and then return to normal wandering. Spectators are cancelled if they are dragged, blasted, challenged, pulled into a chase, or if Autonomous is turned off. Spectator assignment pauses while Chaos is on, since the single-headline-duel model does not fit several fights at once.

### Chaos mode

The **Chaos** button in the top bar turns the playground into a running brawl. While it is on, `updateChaos()` tries to keep every eligible figure fighting in complete pairs. It prefers same-floor pairs; when none are available it pairs different-colored figures across floors, and both fighters run at each other up or down the stairs (or off a floor edge) until they meet. It skips anyone who is jumping, dragging, blown, chatting, spectating, chasing, or already dueling. Same-floor pairs start immediately, and any leftover figure immediately hunts a target or joins a teammate instead of waiting for the next pairing tick. Free fighters pick the nearest valid enemy first; dying or blasted-away targets are skipped immediately, a hit from behind temporarily overrides the current opponent, and teammate assistance is used only when no nearby enemy remains. Each new pair gets two random styles that are guaranteed to differ. Like manual **Fight** targeting, Chaos only pairs figures of different colors, so same-colored figures remain allies and a crowd with only one color will not break into a civil war. An odd figure or an unbalanced color split can therefore leave some figures without a partner; everyone who can form a cross-color pair fights. A leftover figure with a same-colored teammate already in a Chaos duel joins that fight as a helper, running across floors if needed and striking the enemy at 75% damage and 75% knockback. Chaos helpers and duelists keep their current HP across role changes; joining a fight or becoming a helper does not heal them. If no teammate is currently fighting, the leftover hunts the focus enemy team on any floor, using the stairs or a floor edge, and either joins that enemy's fight or starts a duel when it arrives. Each team picks a focus enemy: first a team it is already fighting, then the remaining team with the fewest living members, lowest total HP, or nearest position. Helpers join the focus fight or hunt the weakest reachable member of that team, and new Chaos pairs prefer focus-team opponents, so a team concentrates its damage and closes rounds faster. When one color clearly dominates with at least half of all living figures, the two smallest and weakest other colors automatically ally against it. Allies do not target or attack each other and both focus the dominant color; the status bar announces the alliance. The truce ends when the dominant team is eliminated, the timer expires, one ally is eliminated, a manual fight starts between allied colors, or Chaos is turned off. After the truce, former allies become enemies and fight for the last-team win; if only one team remains, Chaos stops immediately with the banner. When a helper reaches a teammate who is already fighting the target, it moves to the side opposite the teammate and attacks from behind; extra helpers alternate front/back slots and spread out, so they pincer the target instead of crowding one side. A short facing hold after a rear hit keeps the target from flipping between attackers on every strike. Helpers are valid secondary targets: teams still prioritize the focus team's main duelists, but enemy helpers can be hunted and attacked too, and a helper that gets hit turns to retaliate while the original duel continues. Helpers do not show a duel health bar and stop when their target's fight ends or Chaos is turned off. A watchdog watches for stalled figures: if an unpaired fighter stands still for about 1.5 seconds it is sent after a valid enemy, and if a figure stops moving on a staircase for about 2 seconds it is walked to the nearest landing. Starting Chaos also clears stale chase and support links, so a leftover cannot be permanently marked as waiting. Because the goal is team survival, the last color with a living figure wins; a banner names the surviving team, or says “Nothing left.” if everyone dies. After the result, Chaos switches off automatically. Adding a figure while Chaos is on makes it join the current brawl immediately. Once the round has ended and Chaos has stopped, adding more figures does not restart it; only clicking Chaos starts a new round. Chatter and spectator assignment are paused while Chaos is on. Turning Chaos off ends every duel that it started, restores normal chatter and spectators, and leaves the assigned styles in place. While Chaos is on, a compact standings strip below the top bar shows a round clock and each team's living count, with allied teams underlined.

### Superpower

`blastFigure()` pushes the caster back, resets the target, and puts it into a `blown` sequence: it flies across the screen, hits the wall with a burst and `BAM`/`WHAM` text, falls, lies down, then gets up. Blasts trigger brief slow-motion, a gold flash, an ink splat, and screen shake. Blasting a fighter also subtracts 20 HP; if that empties the bar, the target dies instead of being blown. If the blast rings a fighter off the mezzanine or second floor, the locked duel ends and the remaining fighter automatically chases to the landing floor, then resumes the fight once the target gets up. The dock's **Give Power** button is a toggle: once the figure has the power it becomes **Remove Power**, and **Blast** becomes available. `P` toggles the power, `B` blasts, and `R` revokes it. During a chase, **Blast** targets the chased figure specifically, giving the attacker a cross-floor ranged option.

### Scenes

Scenes are declared in `SCENES` in [`src/main.js`](src/main.js). Photo images are preloaded, cover-scaled, desaturated with a canvas filter, and veiled with the paper color. The chosen scene is saved to `localStorage` under `stickman.scene`.

### Sky and birds

The sky follows the viewer's local time: the sun and moon ride a 24-hour orbit, with the sun overhead at local noon and the moon overhead at local midnight. A vertical gradient shifts from a deep blue-violet night through warm dawn and dusk tones to pale daylight, and the sky around the sun or moon picks up a faint matching glow. Each body fades in and out near the horizon. On photo scenes the sky is drawn before the paper veil at reduced strength so it sits behind the photograph's atmosphere. The cached scene repaints when the local minute changes. Bird flocks of two to five drift across the upper sky every 25–45 seconds, less often at night, with simple ink silhouettes and a gentle wing flap. Reduced-motion mode lowers the flock size and calms the flap.

### Level and surfaces

[`src/level.js`](src/level.js) defines the stage geometry: a ground floor, a back-right mezzanine, and a left-side second-floor loft, connected by a lower staircase and a switchback upper staircase. `surfaceAt(x, currentY)` returns the walkable height under a figure with a small step-up tolerance, `floorAt(x, y)` identifies the ground, mezzanine, loft, or stairs, and `floorBounds(floor)` keeps duels on their floor. Stairs collide as a smooth ramp but draw as discrete steps, so feet follow the climb without stair-stepping jitter.

Figures query the level every frame instead of using a fixed ground line. Walking follows the surface, jumps and falls land on the surface below, and walking off a floor edge drops to the level beneath. Dragging can place figures on any level; dropping over an edge falls. The level is drawn into the cached scene, so it works over both plain paper and the photo backgrounds. New ground figures spawn clear of the staircase footprint.

### Cinematic camera

[`src/camera.js`](src/camera.js) implements a small damped 2D camera with `x`, `y`, `zoom`, and a subtle `rotation`. `updateCinematic()` in [`src/main.js`](src/main.js) chooses a framing target:

- **Idle** — selected figures, or all figures when nothing is selected.
- **Duel intro** — a short push-in on both fighters.
- **Fight follow** — keeps both active fighters in frame.
- **Target picking / chase** — frames the attacker together with every valid target, then follows the chase pair across the stairs.
- **Chaos fights** — frames all active fighters; while several duels are running, new-pair intro push-ins and K.O. jumps are suppressed so the camera does not whip between fights.
- **K.O. focus** — pushes in on a knocked-down figure, and holds a longer follow on a dying fighter as the body rises.
- **Blast focus** — tracks from the caster toward the target.

The camera is applied only to the world layer. Letterbox bars, the top bar, the action dock, and impact flashes stay in screen space. Screen shake remains a screen-space offset applied after the camera. Pan, zoom, and rotation are clamped so the visible viewport never leaves the world canvas. Pointer coordinates are converted with `camera.screenToWorld()` before hit testing, so selection, dragging, and marquee selection work at any zoom, pan, or rotation. Motion is damped and gentle; `prefers-reduced-motion` uses static framing and disables letterbox animation. The toggle is in the top bar or on `C`, and persists as `stickman.cinematic` (on by default).

### Effects

`updateEffects()` and `drawEffects()` handle short-lived `star`, `dust`, `ink`, `ring`, `burst`, and `word` effects. Dust and ink use pre-rendered sprite atlases for soft, irregular shapes; bursts are layered white/gold star stickers; impact words pop, drift, and fade. Ground splats are a separate persistent layer managed by `updateSplats()` and `drawSplats()`, drawn beneath the figures, capped in count, and cleared on scene changes or resize. Impact flashes are tinted per event and reduced under `prefers-reduced-motion`.

### Audio

[`src/audio.js`](src/audio.js) exports a singleton `SoundEngine`. The `AudioContext` is created lazily on the first pointer/key/touch gesture, then routed through a master gain and dynamics compressor. Small synthesized voices generate whooshes, punches, kicks, blocks, footsteps, jumps, landings, blasts, wall hits, K.O. cues, power charges, and duel starts. Output is stereo-panned from each figure's on-screen position. The mute state is saved under `stickman.muted`, and can be toggled from the top bar or with `M`.

### Input

Pointer positions are converted from screen to world through the camera before hit testing, so selection, dragging, and marquee selection stay accurate when the camera is zoomed, panned, or slightly rotated. Pointer handling then distinguishes figure drags from marquee selection using a small movement threshold. Hit testing is done per figure via `hit()`, which checks the head, torso, and feet. Keyboard handling maps keys to the dock actions, ignores typing in form fields, and handles `M` and `C` separately.

## Project Structure

```
stickman-playground/
├── index.html                 # Toolbar markup + canvas
├── package.json               # Vite scripts and metadata
├── src/
│   ├── main.js                # Game logic, rendering, input, AI
│   ├── camera.js              # Damped cinematic camera + screen/world transforms
│   ├── level.js               # Multi-level stage geometry and surface queries
│   ├── audio.js               # Synthesized WebAudio sound engine
│   └── style.css              # Paper-themed UI, responsive layout
└── public/
    └── backgrounds/           # Photo scenes + CREDITS.md
        ├── lake.jpg
        ├── factory.jpg
        ├── bridge.jpg
        ├── highway.jpg
        └── island.jpg
```

## Credits

Background photographs are from Wikimedia Commons and are licensed under CC BY / CC BY-SA. See [`public/backgrounds/CREDITS.md`](public/backgrounds/CREDITS.md) for authors, licenses, and sources. Derivative backgrounds follow the same licenses as their sources.
