# Prime Meridian

> **Retired.** This web version is no longer developed; v43 is its last version. Prime Meridian is being rebuilt as a PC game in Godot 4 and C#: see [docs/rebuild/plan.md](docs/rebuild/plan.md). This code stays here as the reference for the port.

A 3D walking maths puzzle game for the browser, set on a round island. You land by boat on the south coast and solve the four teaching panels of the Welcome Garden. Its gate then opens onto a ring of nine places around Meridian Hill, and from there you can play them in any order.

Each place teaches one rule with 8 line-drawing panels, from very easy to hard. If one place is too tricky, walk to another; your progress in each is kept.

| Place | Rule |
|---|---|
| Welcome Garden (start) | Drawing a line, cable power, stars and clouds (no maths) |
| Place Value Castle | Ordering numbers |
| Windmill Hill | Counting in steps |
| Adding Garden | Adding up |
| Times Table Village | Times tables |
| Odd and Even Pond | Odd and even numbers |
| Snowflake Hollow | Taking away |
| Glasshouse Gardens | Doubles and halves |
| Match Maker Market | Adding, taking away, times |
| Number Bond Beach | Number bonds |
| The Five Challenges (finale) | Five advanced challenges, one rule at its hardest each, in the caves under Meridian Hill |

## How it fits together

- **Gates:** each place has two gates on the loop path that runs round the island. A spoke path leads from each place to a cave mouth in the cliffs of Meridian Hill. Each cave mouth is dressed in the style of the walk the path comes from.
- **Lanterns:** a lantern by each gate shows dark (not started), amber (under way) or green (complete).
- **Cables:** a place's yellow cables run from its first panel to the next and on round the place. No cable runs into the first panel. Every stretch of cable runs square to the place, never on a slant, no cable crosses another, and each leaves its panel in one straight line. They lie along piers, bridges and islands. Where a cable has to cross open water, it climbs a post on the bank and hangs across to a post on the far side. At Odd and Even Pond that happens once: the cable runs along the back of the second panel to the corner of the pier, is strung from a post there straight across the water to a post on the tip of the island, then runs along the grass to the third panel. At the castle the span slopes down to the foot of the curtain wall, below the banners and well clear of the gatehouse towers, and the cable goes through the wall along the floor and on across the courtyard. At Match Maker Market the cable from the second panel to the third goes under the hall: in through its stone podium on one side and out the other. At Number Bond Beach the last cable runs to a post on the shore and out over the sea on two poles to the lighthouse. Cables also go round soft ground such as pumpkin patches. The glow that runs along a powered cable follows it up its posts, across its spans and down walls.
- **Paths:** a panel away from the walkway gets a straight side path with a round end at the panel. Every junction, including the spoke paths to the hill, has rounded corners. A path that runs onto a bridge or into a round plaza carries straight on under the boards or into the plaza. All the paths of each part of the island are laid as one seamless surface with smooth edges, so there are no seams, cracks or notches where they meet.
- **Finishing a place:** the yellow cable from its last panel runs to the place's laser tower, which stands a few steps away (at the beach, out on the rocks in the sea). Each tower is built in its place's style. It charges for twenty seconds, with a hum and rings of light climbing it, then fires a beam of its colour to its receiver at the foot of the hill's cliff, between two cave mouths. The receivers match their towers. Each place's hill-side wall is unbroken: the way to the hill is the spoke path. Some towers move as they charge:
  - **Windmill Hill:** the tower stands right behind the last panel, between the pumpkin field and the place's end wall, in a timber trestle whose legs rest on stone footings. Its sails sit high on a mast above and behind the lens, facing the same way as the windmills in the fields and turning the same way. They start turning as it charges and speed up until they whirl. Streaks of wind blow through them, a few at first and more and more as it charges.
  - **Place Value Castle:** the great sigil on the keep blocks the steel-grey beam. It slides silently down the keep wall out of the way. The castle's last panel faces the keep, so you watch the sigil come down. The castle's walls run unbroken from tower to tower all the way round. The courtyard meets the sea behind an unbroken stone sea wall, and the moat runs from the sea to the castle's hill-side wall, which runs straight across its end.
  - **Adding Garden:** the six coloured balls at the tower's foot (yellow, blue, red, green, purple and pink) float up one after another over the whole charge and orbit it. They spread out between its first and last rings, each at its own height and distance, and two go the other way round. Its beam, lens and sparks go round the six ball colours, a second each, melting from one into the next.
  - **Times Table Village:** the tower waits underground inside the house, right behind the last panel on its wall. A section of the roof above it lifts and slides along the roof to the panel's right, then the tower rises through the gap. Its four coloured ribbons appear as they clear the roof and orbit above it, never touching the house.
  - **Odd and Even Pond:** the tower stands on a small raised platform in the middle of the Even Pond, clear of the ducks and fish. Water pours from each ring as it lights, from the bottom up, and falls into the pond with the sound of a fountain. The last panel stands with its back to the pond, facing the tower.
  - **Snowflake Hollow:** the little snowflake on the tower floats off and spirals up round the tower in one smooth flight. Once it is clear above the lens it closes in, arriving over the middle of the tower just as it reaches the top, then grows into a big glowing ice snowflake like the one in the igloo. Auroras gather round the tower, and a snowflake pattern spreads across the snow from its foot.
  - **Glasshouse Gardens:** great dead grey roots spread about 4.5 m round the tower's foot over bare, cracked earth with no grass on it, and four vines with big curled dead leaves hang inside its glass. A huge brown twin leaf grows from a seed husk in the middle of the glass roof, its stem bent right over and its two leaves, veined, cupped and rolled under at the edges as they dry, wilting over the lens, one hanging right in front of it. As it charges, the roots come alive first, from their ends in towards the tower, with green shoots opening along them, and grass grows back over the earth from the outside in. Then the vines turn green and burst into big, detailed leaves and flowers from the bottom up. Last, the twin leaf slowly straightens up, lifting its leaves high over the roof, then turns green and opens them out to either side, clearing the lens just before the beam fires. Nothing of it touches the tower on the way. Once it is alive, the wind up there takes hold of the leaves: each flaps and twists on its stalk as the gusts come and go, its blade bending along its length, twisting more towards the tip, with ripples running along its edges.
  - **Match Maker Market:** the tower stands hidden inside the market's clock tower. Its walls are dressed stone, in courses the height of its corner stones. As it charges, the bell swings softly and tolls every two seconds, and the belfry and roof rise off the clock. Beneath them come up two new open storeys like the belfry, one after the other, each with stone piers at the corners and an arch on each side, and the laser tower rises inside them, its lens in the upper storey and its pillar in the lower. It is fully revealed for the last three seconds, and the beam fires out through an arch. Match Maker Hall rises with it. The hall is marble on a stone podium, with sixteen fluted columns on moulded bases standing in from the edge of its floor and a coffered ceiling. Its second panel stands outside on the left, and its third outside on the right, in front of the fourth on the tower. As the tower charges:
    - the podium lifts the floor to the height of the tower's second storey, and the stair in front, as wide as the path, grows a step at a time, so it gets longer, never steeper
    - mirror walls in gilt frames rise out of the floor between the columns, all round but the doorway; inside, the hall repeats itself away into the glass
    - the columns grow until the hall is twice as tall
    - the chandelier grows to more than twice its size: to its tier of eight candles it adds a tier of six above and twelve below, and strings and drops of crystal
    - the globe's little stand sinks away and a grand carved one grows up in its place, and the globe spins up, grows to more than twice its size and comes round painted in detail, with the prime meridian in gold
    - everything on the floor rides up with it, the podium and the stair are solid stone down to the ground at every height, and you can climb the stair while it grows
  - **Number Bond Beach:** the laser tower is the lighthouse, out on its rocks in the sea at the far end of the beach: striped red and white, with a gallery, a lantern with a ribbed glass lens, and a lightning rod on its red cap.
    - **Before:** its lamp is out (at night it only sputters), a sea mist hangs round it, and its foghorn sounds now and then when you're near.
    - **During:** the foghorn sounds twice and the mist blows away to the shore. A storm cloud gathers over the lighthouse, the sky darkens, rain sweeps in, and the sea breaks white on the rocks. The lamp lights and its two beams sweep round, faster and faster. Lightning strikes the rod and the sea, more and more often, with thunder rolling in after each flash, and pink rings race out across the water. In the last few seconds the beams slow to a stop, one pointing at the receiver, and turn pink.
    - **Firing:** a last great strike hits the rod, there is a flash, and a ring of light rushes out over the sea.
    - **After:** the storm clears, the cloud breaks up and the sun comes back. By day a double rainbow stands over the sea; at night the lighthouse's beams sweep slowly round.
- **All nine beams** bring down the barrier round the five final challenges, in the middle of the cavern under the hill.
- **The five challenges** power the lift with mirrored glass walls. Step in: the door closes, the hatch in the launch pad opens above you, and the lift rises through it. The hatch closes underneath, then the door opens onto the launch pad. The hilltop is twice as high as before, and there's no other way up.
- **The rocket:** press the button on the launch pad, watch the rocket go, and the "You finished" card follows 5 seconds after lift-off.

The island is full of life:
- rivers that rise from springs ringed with stones at the foot of the hill and run out to the sea, their sandy banks ending at the waterline and their water melting into the sea, with fish in them and in the ponds, kingfishers with their chicks, seagulls, and a polar bear cub and its friend
- otters in Otter Stream: some swim, some sit up on the bank, and some float on their backs with their hind feet in the air and their paws folded on their chests, or holding a pebble in both paws
- a maypole in Times Table Village with a pet holding every ribbon, dancing round it
- a great cherry tree in full bloom, its crown full right through the middle, under a tall glass pavilion in the middle of the glasshouse, its petals drifting down onto the floor
- a fisherman, farmers, beekeepers (who greet you together), market sellers, a mayor (with a portrait of them in a carved gold frame on an easel behind their desk), a king, a princess and her maid, an archer and a lifeguard
- ice skaters and a snowball fight
- a jetski and skimboarders at the beach, and two snack kiosks with picnic tables

Every sound comes from where its source really is. Fountains, rivers and animals grow louder as you come closer, and a fountain inside a place's walls can't be heard from outside its gate. Pets with a free paw wave when you come up to them. One day on the island lasts one real hour, with sunrise, sunset, a starry night and moonlight.

## Play

Open `index.html` in a modern browser. It is a single self-contained file that loads three.js (r128) from cdnjs and fonts from Google Fonts, so it needs an internet connection.

Progress is saved in the browser (localStorage, save version 8). A save from Number Grove, the game's earlier, linear version, is carried over automatically.

## Controls

- **Walk:** W A S D (Shift to run), or left thumb on a tablet
- **Look:** mouse or arrow keys, or drag on a tablet
- **Solve:** click a panel, click to start the line at the big circle, trace, click at the rounded end
- **Solve current:** the button in the corner solves the next panel with power for you
- **Step back:** Esc, right-click, or the Step back button
- **Sit:** look at a bench or a picnic-table seat and press E or click
- **Menu:** M or the Menu button. Places lets you visit any open place, the Meridian Caves, or the launch pad once the lift has power.

## Quality and performance

Ultra, High and Low quality levels trade post-processing and shadow detail for speed. The game also:
- draws at most about 60 frames a second on fast (120–240 Hz) screens. Settings → Limit frame rate turns this off.
- renders at no more than 1.5 pixels per screen pixel, and smooths edges with FXAA instead of a multisampled canvas
- redraws the sun's shadow map every other frame
- lowers its resolution a little when the frame rate drops, and raises it again when there is room
- swaps in lighter versions of animals, props, buildings and plants when they are far away, and leaves small things out
- skips places that are out of view

**Performance overlay:** press **F3** or **`**, click the fps counter, or open `index.html?perf`. It shows:
- frames per second and time per frame
- CPU and GPU time per frame. GPU time is measured where the browser allows it, and estimated otherwise (marked "est.")
- which GPU is drawing the game. If the browser has fallen back to software rendering on the CPU, this line turns red and a message says how to turn hardware acceleration back on
- draw calls (with the shadow pass's share) and triangles
- render resolution, and the screen's refresh rate

See [docs/performance.md](docs/performance.md) for the audit behind these and the measured results.

## For developers

- **Progression data:** areas, puzzles, what each needs and what it opens, and doors all live in the `pm-progression` data block at the top of `index.html`.
- **Debug tools:** open `index.html?debug` for a debug panel and the performance overlay. In the console, `GAME.debug` has `tp`, `solve`, `solveArea`, `state`, `validate` and `reset`.
- **Design and test notes:** [docs/redesign](docs/redesign):
  - the audit
  - the design
  - the playtest report, with the final area table and map, and how to add a puzzle or area
