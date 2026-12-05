# Prime Meridian: the PC rebuild in Godot 4 and C#

A plan for rebuilding Prime Meridian as a PC game, with much cheaper draw calls and an architecture ready for the rest of the game you have in mind. Written December 2026. The starting point is the web version at v43 (`../../index.html`), which is now retired.

## Contents

1. [The decisions so far](#1-the-decisions-so-far)
2. [Why the rebuild makes draw calls cheap](#2-why-the-rebuild-makes-draw-calls-cheap)
3. [What carries over and what is rebuilt](#3-what-carries-over-and-what-is-rebuilt)
4. [The new architecture](#4-the-new-architecture)
5. [Moving the content across](#5-moving-the-content-across)
6. [How the game is built and tested](#6-how-the-game-is-built-and-tested)
7. [The phases](#7-the-phases)
8. [Performance targets and budgets](#8-performance-targets-and-budgets)
9. [Repository, branches, versions and builds](#9-repository-branches-versions-and-builds)
10. [Risks](#10-risks)
11. [Costs](#11-costs)
12. [How big the job is](#12-how-big-the-job-is)
13. [What I need from you](#13-what-i-need-from-you)
14. [Glossary](#14-glossary)

## 1. The decisions so far

| Question | Decision |
|---|---|
| Platforms | PC only: Windows first, then Linux and macOS |
| Engine | Godot 4 with C# (.NET). The newest stable 4.x release when Phase 0 starts (4.6 or later), pinned so every machine uses the same version |
| Where the game is going | More places and puzzles, then story and quests. No online play or accounts |
| The web version | Retired at v43: no more changes. Its code stays in this repository as the reference for the port |

**Why Godot rather than Unity.** Both use C#, and both make draw calls far cheaper than a browser can. Godot is free and open source (MIT licence) with no account, licence activation or royalties. Its project files (scenes, resources, settings) are plain text, and it runs from the command line. That means I can build, run, test and screenshot the game myself in my cloud sessions. With Unity, every build and check would have to happen on your PC through its desktop editor.

**What we give up:**
- **Web play and the Claude artifact.** Godot can't export C# projects to the web yet, which fits your choice of PC only.
- **Tablet support.**
- **Saves from the web version.** It's retired, so its saves aren't imported.

## 2. Why the rebuild makes draw calls cheap

A draw call is one request to the graphics card to draw one thing. At the Welcome Garden, the web version makes about 1,500 a frame. What limits the frame rate is the CPU time spent preparing them, not the graphics card. On my test machine, a frame's CPU work broke down like this:

| What the CPU does each frame (web version, v43) | Share |
|---|---|
| Preparing and sending ~1,500 draw calls | ~50% |
| Recalculating the position of all 12,868 objects (only ~800 of them move) | ~14% |
| Going through the scene to find what's in view | ~11% |
| The game's own logic (animations, sounds) | ~10% |
| Garbage collector | ~4% |
| Other | ~9% |

The rebuild attacks this in four ways:

1. **Each draw call costs much less.** In the browser, every draw call goes through:
   - JavaScript and three.js
   - the browser's WebGL checks
   - a hand-off to the browser's separate GPU process
   - a translation layer (ANGLE) into Direct3D 11

   Godot is C++ talking straight to Direct3D 12 on Windows (Vulkan on Linux, Metal on macOS). All those layers are gone.
2. **Far fewer draw calls.**
   - **Static scenery:** anything that never moves is merged at build time into a few big meshes per area and material.
   - **Repeated things:** grass, flowers, trees, bushes, rocks, fence posts and lamps are drawn with MultiMesh, which puts thousands of copies in one draw call.
   - **Distance:** far-away things switch to simpler versions or vanish (LOD and visibility ranges).
   - **Hidden things:** things behind the hill or big buildings aren't drawn at all (occlusion culling).
3. **No wasted work per object.** Godot recalculates an object's position only when it moves. The web version recalculates all 12,868 objects every frame.
4. **Work spread over several CPU cores.** Godot draws on its own render thread, and loading and bulk game logic run on worker threads (see [4.5](#45-multithreading-and-the-garbage-collector)).

The targets are in [section 8](#8-performance-targets-and-budgets). The main one is 144 fps on your PC with room to spare.

## 3. What carries over and what is rebuilt

**Carries over:**
- **The design:**
  - the island, its ten places and the loop path
  - the rules, all 81 puzzles and the five final challenges
  - the towers and their charge sequences
  - the creatures and characters, the look, the sounds and the day
- **The data:** puzzles, progression, the positions of everything.
- **As much of the art as can be exported automatically** (see [section 5](#5-moving-the-content-across)).

**Rebuilt:** all the code. It moves out of one 1 MB file into a C# project organised into clear parts.

**Goes away:**
- the web version's workarounds:
  - the "strip" coordinates each piece of the island used
  - the random-sequence bookkeeping that kept planting stable between versions
  - the hand-made mirror reflections in the Match Maker hall

In Godot, places sit in one real world space, and scenery positions are stored as data instead of being re-rolled at every load. Mirrors use Godot's own box-projected reflection probes.

## 4. The new architecture

### 4.1 Project layout

```
prime-meridian/                 the new private repository (section 9)
  project.godot                 Godot project settings
  PrimeMeridian.sln             C# solution
  src/
    Core/                       pure C#: no Godot types; tested with dotnet test
      Puzzles/                  puzzle model, rules, validator, solver
      Progression/              areas, what each puzzle needs and opens, doors
      Power/                    the cable network: which panels and towers have power
      World/                    world flags shared by doors, characters, quests and dialogue
      Quests/                   quest definitions and progress (Phase 7)
      Save/                     save format, versions and migrations
    Game/                       the Godot side: nodes, scenes, input, rendering, audio
      Player/ Interaction/ Panels/ Cables/ Places/ Towers/ Environment/ Life/ Audio/ UI/ Debug/
    Tools/                      build-time tools: importers for the exported content, world builder, validators, editor plugins
  scenes/                       .tscn scene files (plain text)
  assets/                       models (glTF), textures, sounds, fonts; big binaries in Git LFS
  data/                         puzzles, places, cables, quests, dialogue: JSON or Godot resources, checked by tools
  tests/
    Core.Tests/                 xUnit tests for Core: no engine needed, seconds to run
    Game.Tests/                 GdUnit4Net tests run inside headless Godot
  docs/                         architecture, design and vision, decisions, parity checklist, performance
  CLAUDE.md                     working rules for my sessions: how to build, test and check
```

### 4.2 Four layers

- **Core (pure C#).** The rules of the game: puzzles, progression, power, world flags, quests and saves. It knows nothing about graphics, so I can test it in seconds without starting Godot, and it can't be broken by a change to how something looks.
- **Game (Godot).** Everything you see, hear and touch. It shows the Core's state and passes it the player's actions.
- **Content (data and assets).** Places, puzzles, cables, quests and dialogue are data files; models, textures and sounds are asset files. Adding a puzzle or a place means adding content, not editing code.
- **Tools.** Programs that build and check content:
  - the importers for what we export from the web version
  - the world builder
  - validators: every puzzle solvable, every door reachable, every place within its performance budget
  - editor plugins, such as a puzzle editor you could use yourself in the Godot editor

The parts talk through events (C# events and Godot signals). Solving a panel raises "puzzle solved", and then each of these reacts on its own:
- the power network
- the cables
- the gate lanterns
- the HUD
- the save system
- later, quests

Nothing reaches into anything else's insides, so new features plug in without breaking old ones. A sketch of how Core looks:

```csharp
// src/Core/Puzzles: no Godot types in here, so it is quick to test
public sealed record Puzzle(string Id, Grid Grid, IReadOnlyList<Symbol> Symbols, IReadOnlyList<Point> Starts, IReadOnlyList<Point> Ends);

public interface IRule            // one class per rule: separation, groups, fences, stars, clouds...
{
    RuleResult Check(Puzzle puzzle, LinePath line, Regions regions);
}

public static class Validator     // runs every rule the puzzle's symbols call for
{
    public static Verdict Check(Puzzle puzzle, LinePath line) { /* ... */ }
}
```

```
player traces a line on a panel (Game)
  -> Validator.Check (Core) says it's right
  -> Progression.MarkSolved("castle_3") (Core) raises PuzzleSolved
       -> Power works out which panels are now live -> cables glow, lanterns change (Game)
       -> Save writes the file
       -> HUD updates
       -> (Phase 7) quests check whether a step is done
```

### 4.3 The systems

| System | What it does | Built on |
|---|---|---|
| Game services | One place to reach events, world flags, progression, saves, settings, audio and scene loading | Godot autoloads |
| Player | First-person walking, running, looking, stairs and slopes, collisions, head bob (can be turned off), sitting on benches | CharacterBody3D |
| Interaction | What you're looking at: panels, benches, buttons; later characters and items | One short ray per frame |
| Panels | The line-drawing puzzles: the grid, tracing with mouse or gamepad, checking, effects and sounds | Rules in Core |
| Power and cables | Which panels have power; the cable meshes and the glow that runs along them | Routes imported, then kept as data |
| Places | Each of the ten places is its own scene, set around Meridian Hill | Loaded in the background |
| Towers | The shared charge (20 s, climbing rings, hum, beam to the receiver) plus each place's own sequence | One script per tower |
| Environment | Sky, sun, moon and stars, the hour-long day, fog, sea, rivers and ponds, weather such as the lighthouse storm | Custom sky and water shaders |
| Life | Pets, animals, birds, fish, characters and their routes | Crowds drawn with MultiMesh |
| Audio | Sounds placed in 3D with distance and muffling, echo in the caves, ambience per place, music | Godot audio buses |
| UI | Main menu, pause, settings, HUD, help, places menu, credits | Godot Control nodes, one shared theme |
| Saves and settings | Autosave on each solve, save slots, versioned files with migrations, settings in their own file | Files in the user's app-data folder |
| Debug | Console commands (teleport, solve, validate, reset), performance overlay, benchmark route | Left out of release builds |
| Story and quests (Phase 7) | World flags, quests, quest log, dialogue, cutscenes, items | Data-driven: see [4.6](#46-ready-for-more-places-puzzles-story-and-quests) |

### 4.4 Rendering and performance design

- **Renderer.** Godot's Forward+ renderer: Direct3D 12 on Windows (the default for new Godot projects since 4.6), Vulkan on Linux, Metal on macOS.
- **Static scenery.** Merged per place and per material at build time.
- **Repeated things.** MultiMesh, with wind in the vertex shader, so every plant sways like the twin leaf does today, at almost no cost.
- **Distance.**
  - Godot generates simpler versions of each model when it's imported, and swaps them in with distance.
  - Visibility ranges swap a far-off place for one cheap stand-in.
  - Baked occlusion culling skips anything hidden behind the hill and the big buildings.
- **Shadows.** One sun with cascaded shadow maps. Small things stop casting shadows past a set distance.
- **Effects.** Godot's own glow, ambient occlusion, depth of field, fog, tone mapping and anti-aliasing, grouped into Low, High and Ultra presets like today, plus individual settings.
- **Mirrors.** A box-projected reflection probe, redrawn only when the hall moves or the light has changed.
- **Frame rate.**
  - V-Sync on or off, plus a frame cap: off, or matched to your screen.
  - No hidden power-saving cap: a 144 Hz screen gets 144 fps.
- **Budgets enforced by tools.** Each place has limits for draw calls, triangles and shadow casters. The build reports any place over its limits, so performance can't quietly slip as content grows.

### 4.5 Multithreading and the garbage collector

- **Rendering:** on its own thread (Godot's separate render-thread mode), so drawing one frame overlaps with the game logic for the next.
- **Loading:** places, models and sounds load on background threads while you play.
- **Bulk logic:** moving creatures and other many-at-once updates run as parallel jobs over plain arrays. Their results are applied on the main thread, because Godot's scene tree must only be changed from the main thread.
- **Audio and physics:** Godot already runs these on their own threads.
- **Garbage collector:** C# uses .NET's collector, which handles short-lived objects far better than the collector in Unity. Still, the rule is the same as in any fast game: the code that runs every frame allocates nothing.
  - Godot's vectors are structs.
  - Lists and buffers are reused.
  - Hot paths avoid LINQ and string building.

  So the collector has almost nothing to do during play. The performance overlay shows memory allocated per frame, so any slip shows up at once.

### 4.6 Ready for more places, puzzles, story and quests

- **New place:** a template scene, a data file (its puzzles, cables, tower and gates) and its scenery. The world builder places it and the validators check it.
- **New puzzle type:** a new rule class in Core with its tests, plus how its symbols are drawn on a panel. Existing puzzles are untouched.
- **Puzzle editor:** a Godot editor plugin to lay out a panel, place symbols and try solving it. You can use it yourself.
- **World flags:** one saved store of named values (things done, choices made, items held). Doors, characters, quests and dialogue all read and write it.
- **Quests:** data files listing each quest's steps and what completes each one: solving a panel, talking to someone, reaching a place, bringing an item. Quest progress listens to game events, so adding a quest touches no other code.
- **Dialogue:** written as text scripts with branches, conditions and commands.
  - The leading option is Yarn Spinner for Godot, the official C# version (MIT licence, still in beta). It's checked before Phase 7.
  - The fallback is a small format of our own.
- **Story characters:** today's characters are built and animated in code. Characters who talk and gesture in a story need rigged, animated models. Phase 7 decides with you how they're made: in code, or modelled in Blender (by me with scripts, or by an artist).
- **Text:** all text (UI, signs, dialogue) goes through one table from the start, so subtitles and translations are possible later.
- **Accessibility:** puzzles that rely on colour also get symbols, for colour-blind players. Plus key remapping, subtitles, and options to reduce motion.

## 5. Moving the content across

Instead of redrawing the whole island by hand, I'll run the web version in the test browser I already use and export what it builds:

| What | How | Result |
|---|---|---|
| Puzzles and progression | Already data in the web version (`pm-progression`) | JSON in `data/` |
| Layout | World positions of every panel, gate, path, wall, cable, building, prop, plant, rock, tower, receiver, creature route and sound source | JSON in `data/` |
| Ground | The island's height and surface sampled on a fine grid | Heightmap and surface images |
| Static models | three.js's glTF exporter: one file per kind of prop and per building, with vertex colours | glTF in `assets/` |
| Painted textures | The textures the web version paints at load (signs, portraits, the hall ceiling) saved as images | PNG in `assets/` |
| Sounds | The web version synthesises its sounds; each is rendered offline to a file with the browser's offline audio engine | WAV/OGG in `assets/` |
| Puzzle rules | The old rules engine generates thousands of test cases (puzzle, line, right or wrong). The new C# engine must agree with every one | Golden tests in `tests/` |

**Can't be exported, so it's rebuilt:**
- shaders: water, sky, rings, beams
- animations and charge sequences
- all behaviour

If an exported model turns out awkward to work with, it's rebuilt with a C# generator tool or in Blender.

## 6. How the game is built and tested

**In my cloud sessions:**

| Check | How |
|---|---|
| Setup | Each session starts with Godot (.NET), its export templates, the .NET SDK and a software graphics driver already installed, by a setup script you approve once |
| Unit tests | Core runs under `dotnet test` in seconds: puzzle rules, progression, power, saves, later quests |
| Engine tests | GdUnit4Net runs scene tests in headless Godot: walking through gates, solving panels by script, towers charging |
| Screenshots | Godot renders scripted camera views with a software Vulkan driver, so I check what things look like, as I do now with the web version. Proved in Phase 0; if it can't be done, you run a screenshot script on your PC instead |
| Budgets | Tools count draw calls, triangles and shadow casters per place and fail the build if a place is over |
| Builds | GitHub Actions runs the tests and builds Windows, Linux and macOS versions on every push, as downloadable zips |

**On your PC:**
- **Playtesting.** Download the latest build zip from GitHub, unzip it and run it. There's nothing to install.
- **Performance.** A benchmark mode flies a fixed route through the busiest views and writes a results file: frame times, CPU and GPU time, and draw calls. You send me the file. My cloud machine has no graphics card, so real performance numbers can only come from your PC.
- **Optional:** install the Godot editor (.NET version) to look around the scenes or use the puzzle editor.

**Continuity.** Every session of mine starts fresh, so the repository carries everything a session needs:
- **`CLAUDE.md`:** how to build, test and check.
- **`docs/architecture.md`.**
- **`docs/parity.md`:** a checklist of everything v43 does, ticked off as it's rebuilt.
- **`docs/decisions/`:** why each big choice was made.
- **A status section in the README.**

**Each session works like a short sprint:**
1. **Goal:** one item from the phase's backlog.
2. **Work:** on a branch.
3. **Checks:** tests, screenshots and budget checks.
4. **Build:** a fresh build from GitHub Actions.
5. **Summary:** what changed, what to playtest, what's next.

**Definition of done for any feature:**
- code, tests and content in place
- inside its budgets
- screenshots checked
- the parity checklist and docs updated
- builds green on all three platforms

## 7. The phases

| Phase | What | Size |
|---|---|---|
| 0 | Groundwork: repository, environment, skeleton, builds, exporters, the performance proof, the vision interview | S–M |
| 1 | Foundations: game services, player, look and day, UI, saves and settings, debug tools | M |
| 2 | Puzzles: the rules engine, all puzzles, panels in 3D, power | M–L |
| 3 | The island: every place, paths, cables, gates, the hill, caves and finale area | XL |
| 4 | Towers: the shared charge and all nine sequences; the game can be finished | L |
| 5 | Life and sound: creatures, characters, ambience, music | L |
| 6 | Parity and polish: everything v43 does, at 144 fps; version 1.0 of the rebuild | M |
| 7 | The other 50%: story and quests, new places and puzzle types | ongoing |
| 8 | Release, whenever you want it: stores, signing, installers | M |

### Phase 0: Groundwork

1. **Repository.** Create the new private repository `prime-meridian` (needs your OK).
2. **Cloud environment.** Allow the downloads Godot and .NET need, and add the setup script. You approve the prompt when it appears.
3. **Skeleton.**
   - the Godot project and the C# solution
   - Core and its tests
   - Git LFS
   - `CLAUDE.md` and the docs
4. **Automatic builds.** GitHub Actions runs the tests and builds Windows, Linux and macOS versions on every push.
5. **Exporters.** Prove the content export from the web version on the Welcome Garden.
6. **Performance proof.**
   - **The test:** the real Welcome Garden plus plants at today's density, built the new way, with the benchmark mode.
   - **You run it on your PC.** It must hold 144 fps with time to spare.
   - **If it doesn't, we change the approach now,** before anything else is built on it.
7. **Screenshots.** Rendering screenshots in the cloud, working.
8. **Vision interview.** I ask you about the other 50% and write `docs/design/vision.md`:
   - story and characters
   - quests
   - new places and puzzle ideas
   - anything else you have in mind
9. **Parity checklist.** `docs/parity.md`: everything v43 does, listed.

**Done when:** a build runs on your PC, the benchmark passes, and tests run on every push.
**You:** approve the repository and the environment change, run the benchmark, and do the interview.

### Phase 1: Foundations

1. **Game services:**
   - events and world flags
   - progression, ported with the same areas, puzzles, needs, opens and doors as v43
   - saves: slots, autosave, versioned files
   - settings
   - input: keyboard and mouse plus gamepad, all remappable
   - background scene loading and audio buses
2. **Player:**
   - walk, run and look, with collisions on stairs and slopes
   - head bob toggle, field of view and mouse sensitivity
   - sitting on benches
3. **Look and day:**
   - sky, sun, moon and stars, and the hour-long day
   - fog, tone mapping, glow and ambient occlusion
   - a first version of the sea and water
   - matched side by side against screenshots of v43
4. **UI:**
   - main menu, pause and help
   - settings: presets plus individual options, V-Sync, frame cap, resolution, window mode
   - the HUD: place card, progress, clock
   - pop-up messages
5. **Debug:** console, teleports, the performance overlay, and the benchmark route.

**Done when:** you can walk round a stand-in island through a whole day, with menus, settings and saves working.
**You:** playtest the build and comment on how it feels and looks.

### Phase 2: Puzzles

1. **The rules engine in Core:**
   - the grid and the line rules
   - every rule type that the 81 puzzles and the five challenges use
   - the validator and a solver
2. **Golden tests.** Generated from the web version: the C# engine must agree with the old one on every case.
3. **Panels in 3D:**
   - drawing the grid and the line
   - solving mode, where the camera moves to the panel
   - tracing with mouse or gamepad, from the start circle to the end cap
   - effects and sounds for right and wrong
   - "Solve current", and step back
4. **All puzzle data imported and checked:**
   - every puzzle solvable
   - ids unique
   - what each puzzle needs and opens is consistent
5. **Power in Core:** which panels are live, and what the lanterns show.
6. **Puzzle editor plugin:** can start here or later.

**Done when:** a test gallery holds every panel in the game, each solvable, with all tests passing.
**You:** try the gallery and check the panels feel right to solve.

### Phase 3: The island

1. **Exporters on the whole web version:** layout, ground, models, textures and sounds.
2. **World builder:**
   - terrain and coast, the sea, rivers and springs, ponds
   - paths, walls and hedges, gates, cave mouths
   - Meridian Hill, the caves and the cavern
   - scattered plants as MultiMesh
   - collisions
3. **Vertical slice first.** The Welcome Garden is finished completely and you review it before the rest is built:
   - look, panels, cables, gate, lantern
   - sounds and budgets
4. **Then the nine places, one by one,** each with its panels, cables and gates working and inside its budget.
5. **The finale area:**
   - the barrier and the five challenges
   - the lift with its mirrored walls and hatch
   - the launch pad, the rocket and the finish

**Done when:** the whole island is walkable, every puzzle, cable and gate works, and the benchmark passes in every place.
**You:** review the vertical slice, then each place as it lands.

### Phase 4: Towers

1. **The shared tower:**
   - powered by the last panel
   - a 20-second charge with climbing rings and hum
   - firing, and the beam to its receiver
   - receivers that match their towers
2. **The nine sequences:**

   | Place | Sequence |
   |---|---|
   | Windmill Hill | sails and wind streaks |
   | Place Value Castle | the sigil slides down |
   | Adding Garden | six orbiting balls, cycling colours |
   | Times Table Village | the roof opens, the tower rises, ribbons |
   | Odd and Even Pond | waterfalls from the rings |
   | Snowflake Hollow | snowflake flight, auroras, floor pattern |
   | Glasshouse Gardens | roots, grass, vines, the twin leaf in the wind |
   | Match Maker Market | bell-tower storeys, the rising mirror hall |
   | Number Bond Beach | the lighthouse storm, lightning, rainbow |
3. **The finale opens.** All nine beams bring down the barrier.

**Done when:** the game can be played from the boat to the rocket.
**You:** play it through.

### Phase 5: Life and sound

1. **Creatures:**
   - pets that wander and wave
   - ducks, fish, otters, kingfishers and their chicks, seagulls
   - the polar bear cub and its friend
   - bees and butterflies
2. **Characters:**
   - the fisherman, farmers, beekeepers, sellers and kiosk keepers
   - the mayor, the king and his guard, the princess and her maid, the archer, the lifeguard
   - skaters, the snowball fight, the jetski and the skimboarders
3. **Sound:**
   - everything placed in 3D: walls muffle, caves echo
   - ambience for each place
   - music
4. **Story groundwork:** a talk prompt and simple lines for characters, using the dialogue system chosen here or in Phase 7.

**Done when:** the island is as alive as v43.

### Phase 6: Parity and polish

1. **Parity:** every line of `docs/parity.md` ticked off.
2. **Playthroughs and bug fixing:** full playthroughs, scripted and by you, then fixes.
3. **Performance on your PC:**
   - the benchmark route, at 144 fps in the busiest views
   - memory and load times
4. **Accessibility:**
   - symbols alongside colours on puzzles
   - key remapping and subtitles
   - motion options
5. **Version 1.0 of the rebuild.**

**Done when:** everything v43 does, the rebuild does, at 144 fps on your PC.

### Phase 7: The other 50%

Built in the order the vision document sets:
- **Story and quest systems:**
  - world flags (from Phase 1) and quests with a quest log
  - dialogue and cutscenes
  - items and collectibles, rewards
  - characters' daily routines
- **New places and puzzle types:** each one a milestone with its own build.

### Phase 8: Release

Whenever you want to put it out:
- **Store:** itch.io and/or Steam. Steam adds achievements and cloud saves, through a C# Steamworks library.
- **Installers and signing:**
  - installers for each platform
  - code signing for Windows
  - signing and notarisation for macOS
- **Store pages:** a trailer and screenshots.
- **After launch:** crash reports and an update process.

## 8. Performance targets and budgets

| Measure | Target |
|---|---|
| Frame rate on your PC (Ryzen 7 5800X, RTX 3090, Ultra) | A steady 144 fps: every frame under 6.9 ms, aiming for 5 ms |
| Main thread (game logic) | 2 ms or less |
| Render thread (Godot preparing the frame) | 3 ms or less |
| GPU | 5 ms or less at your resolution |
| Draw calls in the busiest view | 600 or fewer, each far cheaper than now (today: about 1,500) |
| Objects updated per frame | Only the ones that move |
| Memory allocated per frame during play | Close to none |
| Load time to play | 10 s or less from an SSD |
| Lowest PC to support (to confirm with you) | Suggestion: 60 fps at 1080p on Low, on a GTX 1060-class PC |

Each place also gets its own budget for draw calls, triangles and shadow casters, set in Phase 0 from the performance proof. The tools enforce it.

## 9. Repository, branches, versions and builds

- **A new private repository, `prime-meridian`.** This one is your GitHub profile repository: its root README is your profile page. A game with large asset files belongs in its own repository, with Git LFS and its own automatic builds. The web version stays here as the reference.
- **Branches:**
  - `main` always builds.
  - My work goes on `claude/...` branches.
  - You merge them on GitHub, or ask me to open pull requests for you to review.
- **Versions:**
  - 0.x during the rebuild (0.1 at the end of Phase 0, up to 0.9).
  - 1.0 when parity is reached.
  - New versions after that for each batch of new content.
- **Large files:** models, textures and sounds are stored with Git LFS. Content that tools generate can be regenerated rather than stored where that's cheaper.
- **Builds:** GitHub Actions builds every push to `main`, keeps the last builds downloadable, and attaches tagged versions to GitHub releases.
- **Licences:**
  - Godot's MIT notice goes in the credits.
  - Fonts and any third-party libraries are bundled with their licences.

## 10. Risks

| Risk | What it would mean | How we handle it |
|---|---|---|
| Godot won't render screenshots in my cloud machine | I can't check visuals myself | Software Vulkan under a virtual display, tried in Phase 0; fallback: a screenshot script you run |
| The performance target is missed | Costly rework later | The Phase 0 proof on your PC, at real density, before anything else is built |
| Some exported models are awkward | Extra modelling work | Rebuild those few with a C# generator or in Blender |
| C# costs crossing into the engine, or garbage-collector pauses | Hitches | Budgets, profiling, structs and reuse, batched engine calls |
| New ideas creep in during the port | Parity never arrives | The parity checklist; new features wait for Phase 7, except systems the port needs anyway |
| Downloads blocked in my cloud machine | No engine in a session | Pinned versions, the setup script, and the automatic builds on GitHub |
| Yarn Spinner for Godot is still in beta | Dialogue tool may change | Checked before Phase 7; fallback to our own small format |
| Git LFS storage fills up | Storage costs | Keep big source files out; regenerate generated content |

## 11. Costs

- **Free:**
  - Godot and .NET
  - a private GitHub repository
  - GitHub Actions within the free monthly minutes
  - Git LFS within the free storage
- **Only at release, and only if you want them:**
  - a Windows code-signing certificate (so Windows doesn't warn players)
  - the Apple Developer Program, $99 a year (so macOS doesn't block the game)
  - Steam Direct, $100 per game (paid once)

## 12. How big the job is

These are rough guesses. A "session" is one working conversation like this one.

| Phase | Size | Sessions |
|---|---|---|
| 0 Groundwork | S–M | 3–6 |
| 1 Foundations | M | 5–8 |
| 2 Puzzles | M–L | 6–12 |
| 3 The island | XL | 15–30 |
| 4 Towers | L | 8–15 |
| 5 Life and sound | L | 8–15 |
| 6 Parity and polish | M | 4–8 |
| **To parity (1.0)** | | **about 50–95** |

After Phase 2, several sessions can run at once on different places or towers, each on its own branch, which shortens the calendar time a lot. Phase 7 is open-ended: it's the other half of the game.

## 13. What I need from you

1. **A yes to the new private repository `prime-meridian`** (or another name).
2. **Approval of the cloud environment change** when I propose it: the hosts Godot and .NET are downloaded from, and the setup script.
3. **The resolution you play at, and the lowest PC to support.** My suggestion for the lowest: 60 fps at 1080p on Low, on a GTX 1060-class PC.
4. **The Phase 0 benchmark:** run it and send me the result file.
5. **Time for the vision interview** about the other 50% of the game.
6. **The v43 artifact:** keep it online as it is, or have me delete it.

## 14. Glossary

- **Draw call:** one request from the CPU to the graphics card to draw one thing.
- **Merging (static batching):** joining many objects that never move into one mesh, so they cost one draw call.
- **Instancing / MultiMesh:** drawing thousands of copies of one model (grass, trees) in a single draw call, each with its own position, size and colour.
- **LOD (level of detail):** simpler versions of a model used when it's far away.
- **Visibility range:** Godot's way of swapping or hiding things by distance, including replacing a whole far-off place with one cheap stand-in.
- **Occlusion culling:** not drawing things hidden behind other things, like the far side of Meridian Hill.
- **Render thread:** a CPU thread that only prepares frames for the graphics card, running alongside the game's main thread.
- **Garbage collector:** the part of C# (and JavaScript) that frees memory that's no longer used. It can pause the game briefly, so fast code avoids creating garbage.
- **Headless:** running Godot without a window, for tests and builds.
- **GitHub Actions:** GitHub's automatic build service; it runs the tests and makes downloadable builds on every push.
- **Git LFS:** Git's add-on for storing large files such as models and sounds.
- **glTF:** a standard file format for 3D models, read by Godot, Blender and most tools.
- **Golden test:** a test that checks the new code gives exactly the same answers as the old code on a large set of recorded cases.
- **Vertical slice:** one small part of the game finished completely (here, the Welcome Garden) to prove the look, feel and performance before building the rest.
- **Parity:** the rebuild does everything the web version did.
