<div align="center">

# HOLD**SHORT**
### Air traffic control simulator and academy

**Be the voice of the tower.** Talk to pilots with push-to-talk, run Ground (121.9) and Tower (119.9), and learn real radio phraseology in the built-in Academy.

![game](docs/screenshots/game-radar.png)

</div>

> **Status: early playable version.** It runs and is tested in code, but the voice features depend on your browser and system voices, and I could not test real speech in the build environment. See [What is not done yet](#what-is-not-done-yet).

## Play it
You need only a browser. For the microphone, serve it from `localhost` or https (browsers block the mic on plain files).

```bash
git clone <your-repo-url>
cd holdshort
node scripts/serve.js      # open http://localhost:8080  (Node 18+)
# or: python3 -m http.server 8080
```
Chrome or Edge give the best speech recognition. If the mic is unavailable you can type every command.
To put it online for free, enable **GitHub Pages** on the repo (branch `main`, folder `/`). The game is plain HTML, CSS and JavaScript with no build step and no dependencies.

## Screens
| Radar view | 3D view |
|---|---|
| ![radar](docs/screenshots/game-radar.png) | ![3d](docs/screenshots/game-3d.png) |

| New game: pick Ground, Tower or both | Live settings |
|---|---|
| ![new game](docs/screenshots/new-game.png) | ![settings](docs/screenshots/settings.png) |

| Academy | Radio log | Phone |
|---|---|---|
| ![academy](docs/screenshots/academy-lesson.png) | ![log](docs/screenshots/radio-log.png) | <img src="docs/screenshots/mobile.png" width="200"> |

## How it works
1. **Pick your position.** *Ground* (gates and taxiways), *Tower* (runway and sky), or *Ground + Tower*. The position you do not play is run by an **AI controller with its own voice**, giving correct phraseology.
2. **Aircraft call you.** Amber rings and the Traffic list show who is waiting.
3. **Tap an aircraft** for its position, route, altitude, speed, frequency and a **tip** with the best next instruction (you can switch tips off).
4. **Hold the big button** (or the space bar) and speak: *"Speedbird 123, pushback approved."* Release to send. The pilot reads back and acts. Typing works too.
5. The **GROUND / TOWER buttons** show where you are: the lit one is your frequency, the grey one is the AI's. In *Ground + Tower* mode you tap to switch.

### Realistic radio behaviour
- Say a **Tower** instruction while on Ground (or the reverse) and the pilot asks: *"that sounds like a Tower instruction. Should we switch to Tower 119.9?"* One tap switches and repeats your instruction.
- Unclear or unknown callsign: *"say again, you were unreadable."* Unrecognised instruction: *"say again, we did not copy that."*
- Impossible requests get *"Unable, …"* with a reason (runway occupied, wrong runway, gate taken).
- An aircraft on the other frequency does not hear you ("No reply").
- Pilots nag if you leave them waiting. No landing clearance means a go-around. Runway occupied on short final means a go-around.

### Voices
Every pilot and each AI controller is given a **different voice profile**: a different system voice where your device has several, plus a different pitch and speed (deep, low, mid, high, fast, slow). The aircraft card shows which voice a pilot uses. Browsers only offer the voices installed on your device, so the more English voices you have, the more variety you hear.

### Settings (new game and during play)
Aircraft at once (2–14), departures on/off, arrivals on/off, time between departures and arrivals, pilot patience, incidents allowed, shift length, tips on/off, voices on/off, game speed (1×/2×/3×). Difficulty presets: Easy, Normal, Hard, Expert.

## Academy
Eight lessons: the airport and the two controllers, radio language, Ground, handoffs and the wrong frequency, Tower departures, Tower arrivals, airborne instructions, tough situations. Each has reading, **speaking drills checked by the same parser the game uses**, and a quiz. Progress is saved in your browser.

## Phraseology cheat sheet
| Situation | Say |
|---|---|
| Pushback | *Speedbird 123, pushback approved* |
| Taxi to runway | *Speedbird 123, taxi to runway 27 via alpha* |
| Hold / resume | *Speedbird 123, hold position* / *continue taxi* |
| Hand to Tower | *Speedbird 123, contact tower 119.9* |
| Line up | *Speedbird 123, runway 27, line up and wait* |
| Takeoff | *Speedbird 123, runway 27, cleared for takeoff* |
| Stop takeoff | *Speedbird 123, cancel takeoff clearance, stop immediately* |
| Release after takeoff | *Speedbird 123, contact departure* |
| Land | *Delta 456, runway 27, cleared to land* |
| Wait for landing | *Delta 456, continue approach* |
| Spacing / missed | *Delta 456, reduce speed to 160* / *go around* |
| Exit runway | *Delta 456, vacate via charlie* |
| Hand to Ground | *Delta 456, contact ground 121.9* |
| Taxi to gate | *Delta 456, taxi to gate 3 via alpha* |
| Airborne | *heading 270*, *climb and maintain four thousand*, *maintain 180 knots* |

## Project layout
```
index.html          the page
css/style.css       styles
js/data.js          airport layout, airlines, aircraft types, phonetics
js/parser.js        voice/text command parser (callsigns, numbers, intents)
js/sim.js           aircraft simulation, radio rules, AI controllers, scoring, tips
js/render.js        radar and 3D canvas renderer
js/radio.js         speech recognition, speech output, voice profiles
js/academy.js       lessons, drills, quizzes
js/main.js          screens, game loop, push-to-talk, settings
tests/core.test.js  node --test suite
```
Run the tests with `node --test` (no install needed).

## What is not done yet
- **Voices were not heard by me.** Speech input and output depend on the browser; the build environment had no microphone or voices. Logic and phrasing are tested in code, the sound is untested.
- **One fictional airport, one runway.** No crossing runways, no runway crossings, no Clearance Delivery, no Approach/Departure radar position.
- **No emergencies** (Mayday/Pan-pan), no weather changes, no wind-shift runway changes, no wake-turbulence spacing rule enforcement (shown only as H/M).
- **Basic physics.** Aircraft follow simplified paths; go-around circuits are fixed patterns.
- **Speech recognition accuracy** varies by accent and browser; Firefox has no recognition (typing works).
- No account, leaderboard or multiplayer.

## Credits and note on the name
Inspired by the idea of browser ATC simulators such as Towerline. HOLDSHORT is an independent project with its own code, airport and content. Please check that the name is free for your use before publishing widely. Not for real-world training or navigation.
