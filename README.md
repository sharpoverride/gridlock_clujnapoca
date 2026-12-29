# GRIDLOCK '02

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
| Y | Hack what you look at: open a car, kill a passing car's engine, turn the lights green (hold: green for you only), raise or lower road blockers |
| 9 | Take out the phone, then press 1 for a small car, 2 for a big car (a Ford Edge), 3 for a scooter, 4 for a motorcycle or 5 for Sergei the drone. Cars and bikes are parked nearby with a green mark on the map |
| 8 | Call Sergei the drone, then press 8, E or F to hop on. Hold 8 to send him home. Aboard: J or left click fires the guns, K or right click fires a grenade, E hops off |
| Walk through a door | Go inside St. Michael's Church, the National Theatre, City Hall, the railway station, the County Library and the Lott Parking office |
| M | Open the city map |
| Z | Replay the last trick, stunt or crash |
| Tab | Show all controls |
| Esc | Pause |

Progress is saved in `~/Library/Application Support/GRIDLOCK 02/save.txt`.

## Credits

Cluj-Napoca is made from map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). Heights come from [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) by Mapzen: Europe terrain data produced using Copernicus data and information funded by the European Union - EU-DEM layers; SRTM terrain data courtesy of the U.S. Geological Survey. Heights, roofs, monuments and fronts in the middle of Cluj come from the map and models of Coastal Seven.
