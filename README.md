# GRIDLOCK CLUJ-NAPOCA

Cluj-Napoca, fall 2002. You start on your skateboard in front of the Matthias Corvinus statue in Piața Unirii. The city is the real one, from Calea Florești to the roads towards Apahida, at full scale. There are twelve jobs to play through and a whole city to explore between them.

<p align="center">
  <a href="piata-unirii.jpg"><img src="piata-unirii.jpg" width="49%" alt="Skating toward the Matthias Corvinus statue in Piața Unirii"></a>
  <a href="bulevardul-eroilor.jpg"><img src="bulevardul-eroilor.jpg" width="49%" alt="Driving a Ford Edge down Bulevardul Eroilor"></a>
</p>

This is the game from Bijan Bowen’s Claude Opus 5.6 test, which was set in New York. This version takes place only in Cluj-Napoca. The entire game lives in [`gridlock.cpp`](gridlock.cpp). It generates the streets, vehicles, people, sound effects and music at startup. The streets and houses of Cluj-Napoca are packed at the end of the file.

## Run it on macOS

You’ll need Apple’s Command Line Tools. If you don’t have them, run `xcode-select --install` in Terminal first.

Choose **Code → Download ZIP**, unzip the folder, then open Terminal in the folder containing `gridlock.cpp` and run

```sh
clang++ -std=c++17 -O2 gridlock.cpp -o gridlock \
  -framework Cocoa -framework Metal -framework QuartzCore \
  -framework CoreText -framework CoreGraphics -framework AudioToolbox
./gridlock
```

The game uses macOS frameworks and needs no extra assets or libraries.

## First ride

Press **G** to grab your skateboard, **W** to push and **Space** to ollie. Land a trick or wreck a car, then hit **Z** to watch the replay.

| Key | Action |
| --- | --- |
| WASD or arrow keys | Move or steer |
| Mouse | Look around |
| F | Get in or out of a vehicle |
| G | Get on or off the skateboard |
| Space | Jump, ollie, hop or use the handbrake |
| Shift | Sprint, manual or wheelie |
| E | Talk, buy something or answer the phone |
| Y | Hack what you look at: open a car, kill a passing car's engine, turn the lights green (hold: green for you only), raise or lower road blockers. On foot this reaches 18 m for cars, 20 m for blockers and 30 m for lights. At the wheel and on the drone it reaches 55, 75 and 110 m |
| Y held on a car, with W A S D | Move that car away from you, left, back or right on the screen, parked or driving |
| 9 | Take out the phone, then press 1 for a small car, 2 for a big car (a Ford Edge), 3 for a scooter, 4 for a motorcycle, 5 for Sarge the drone or 6 for a helicopter. Cars and bikes are parked nearby with a green mark on the map. The helicopter lands on open ground near you in about half a minute and waits 90 seconds. A flight costs $30 and ends where it picked you up |
| 8 | Call Sarge the drone, then press 8, E or F to hop on. He stays where he lands until you press 8 again. Hold 8 to send him home. Aboard: J or left click fires the guns, K or right click fires a grenade, E hops off |
| Walk through a door | Go inside St. Michael's Church, the National Theatre, City Hall, the railway station, the County Library, the Lott Parking office and Strada Mihai Eminescu 2, which has a hacker den in the basement |
| E at a bed | Sleep six hours, heal and save. There is a bed at the start, one in the den and one in each of ten shipping containers around the city, all marked green on the map. The police must have lost you first |
| E at a helipad | Pay $30 for a helicopter tour of the city. One pad is on the airport apron beside the terminal (about six minutes). The other is on the roof of ICHAT, the institute above Calea Mănăștur: take the lift from the street door. Both are on the map as HELICOPTER TOUR. Aboard: the mouse looks around, C changes the camera, E ends the tour early |
| 0 | Hands free (holster weapon) |
| 1 / 2 / 3 | Equip bat, pistol or SMG |
| M | Open the city map |
| Z | Replay the last trick, stunt or crash |
| Tab | Show all controls |
| Esc | Pause |

Progress is saved in `~/Library/Application Support/GRIDLOCK 02/save.txt`.

## Enhancements (`enhancements` branch)

- **HDRI Image-Based Lighting:** Dynamic equirectangular `RGBA16F` HDRI map baked on the GPU with full mipmaps for specular reflections and diffuse irradiance. Optionally drop a custom Radiance `.hdr` file named `env.hdr` next to the binary (or in `~/Library/Application Support/GRIDLOCK 02/env.hdr`) to override the skybox and IBL lighting.
- **PCSS Soft Shadows:** Contact-hardening shadows with 8-tap blocker search, 16-tap Interleaved Gradient Noise Vogel-disk PCF, and cloud-responsive penumbra width across shadow cascades.
- **Dual-Scale Ambient Occlusion:** Horizon-based AO combining micro contact occlusion (`0.6 m`) and macro architectural cavities (`2.6 m`), symmetric 5×5 bilateral Gaussian blur, and multi-bounce color preservation.
- **Water & GPU Atmosphere:** 4-wave directional Gerstner displacement and analytic normals with crest foam on rivers/lakes, chromatic fountain caustics + shallow-water bank caustics, and 3,000 GPU-generated ambient particles (sunlit dust motes by day, pulsing fireflies at dusk/night).
- **SSGI, Fresnel Rim & Live Color Grading:** 1-bounce screen-space color bleeding (`GI bounce`), day/night character Fresnel rim lighting, and live **Exposure**, **Contrast**, **Color grade** (`Natural / Warm / Cool / Film / Vivid`), and **GI bounce** controls directly in **Options**.
- **Game Feel & Controls:** 130 ms coyote time + 120 ms jump buffer on foot, brief impact hit-stop on heavy melee hits, crashes and bails, and remapped weapon keys (`0` hands free, `1`/`2`/`3` bat/pistol/SMG).
- **Character Visuals & Animation:** Upgraded hero outfit (layered hoodie with sculpted hood, cuffs, stripes and back graphic), micro-pore skin relief with dual-band/backlit SSS, woven fabric bump + grazing velvet sheen, silky directional hair highlights, glossy eyes with catchlights, extended pedestrian/driver LOD ranges, camera-driven head & upper-body look-at, organic idle weight-shift and breathing, slope-aligned foot pitch, landing balance arm spread, and turn shoulder-lead / sprint-braking inertia.

## Credits

Cluj-Napoca is made from map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). Heights come from [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) by Mapzen: Europe terrain data produced using Copernicus data and information funded by the European Union - EU-DEM layers; SRTM terrain data courtesy of the U.S. Geological Survey. Heights, roofs, monuments and fronts in the middle of Cluj come from the map and models of Coastal Seven.
