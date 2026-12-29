# DWG Wire Hider

A removable 3D-printed conduit that hides the LED and power cables on a [**Dune Weaver Gold (DWG)**](https://duneweaver.com/products/dwg) kinetic art sand table.

<p align="center">
  <img src="images/DWG%20Wire%20Hider.png" alt="DWG Wire Hider model" width="45%">
  &nbsp;
  <img src="images/build/Wiring%20Cover%20-%20Finished%20View.jpeg" alt="Wire hider installed on the table" width="40%">
</p>

Here's a wire-hiding conduit for @Tuan's great Dune Weaver Gold (DWG) project. It was inspired by [ChetT16's idea](https://discord.com/channels/864079106424832021/1458677745205641248/1464581811458936925) ([picture](images/Original%20ChetT16%20Cable%20Hider.png)). Besides adding click-in fingers so it's easy to put on and take off, I wanted to hide both the LED cables and the power cable to the MKS board, so that I could run the power cable down the inside of one of the TORSJÖ table legs.

## What it does

- **LED branch:** covers the LED wires and connector from the top LED slot in the outer ring, down the wall and under the table, to the LED cable inlet (the rectangular cutout) in the electronics housing.
- **Power branch:** carries the 12 V power cable from the round power inlet on the housing out to the nearby table leg. The "wings" at the end of this branch wrap lightly around the leg.  The cable can go down inside the leg.
- **Click-in fingers:** thin fingers with rounded nubs clip into the top slot and the housing cutout. The conduit clicks on and pulls off again by hand, with no tools and nothing to glue.

## Files

| File | What it is |
|---|---|
| [`models/DWG LED + Power Cable Conduit.stl`](models/DWG%20LED%20%2B%20Power%20Cable%20Conduit.stl) | The part, already oriented for printing |
| [`models/DWG LED + Power Cable Conduit.3mf`](models/DWG%20LED%20%2B%20Power%20Cable%20Conduit.3mf) | PrusaSlicer project (Original Prusa MK4S, PLA, organic supports) |
| `images/` | Renders, the slicer preview and the print statistics |
| `images/build/` | Build photos |
| `video/` | How to cut the slots in the table leg |

## Printing

![Sliced Wire-Hider](images/Sliced%20Wire-Hider.png)

- **Material:** PLA, but PETG would be fine, too.
- **Settings:** your slicer's default settings, except that **supports must be on**. Organic/tree supports work well. Allow supports everywhere, not only from the build plate, since some of them start on the part itself.
- **Orientation:** print it as it comes in the STL, standing upright, as shown in the slicer picture above.  I did not have success with other orientations.
- The 3MF file is the PrusaSlicer project I used (0.20 mm STRUCTURAL profile on an MK4S). If you have a similar printer, you can open it and print.

### Filament and print time

<img src="images/Filament%20and%20Time%20Statistics.png" alt="Filament and time statistics" width="300">

On my MK4S it takes about **48 g of PLA (about 16 m)** and roughly **3 h 36 min** in normal mode. Your numbers will vary with printer and settings.

## Construction notes

- **Widen the LED wire gap (the top LED slot in the outer ring) to 1 cm.** The stock slot is about 6 mm wide, and the fingers are spaced for a wider slot so the LED wires fit between them. Leave the boss-side (left, seen from outside) edge where it is and widen the slot toward the right. Keep the new edge parallel to the existing sides, and cut it the full depth of the existing slot. The fingers are drawn for a slot of 10–10.3 mm. Don't go much past that, or the click will get loose.
- If you leave the extra red/white power leads on the LED strip unused, trim them short and insulate each one separately so they fit inside the conduit.

## Using the wire-hider

0. You'll want to have already screwed in the Ikea table's legs with the DWG top housing in place in order to figure out where to cut a slot in the leg that will match with where the wire-hider's power cable exit (I'm using the TORSJO table, fwiw).  Cut out slots in that leg just large enough to guide the cable through  You don't want to take away any more material than necessary.  See <img src="images/build/Cut-down%20Power%20Plug.jpeg" alt="Cut-down power plug and slotted table leg" width="60%">
1. Have the legs on (and power cord slots oriented) and all of the DWG housing in place before installing the conduit.
2. Run the LED wires through the top LED slot and into the electronics housing.  Most of the wires taht come with typical LED strips are short enough that you'll want to connect an additional cable using a JST connector.  That wire should be in place in the conduit before snapping it in.
3. Lay the power cable into the power branch.
4. Click the conduit's bottom fingers into the LED cable inlet on the lower DWG housing (it's easier to do that first).  Then, click in the top LED cable fingers. The wings go around the table leg.
5. To remove it, pull it straight off. The fingers release in either direction.

### Running the power cable down the table leg

I wanted the power cable to go down inside the table leg so it's less noticeable and out of the way. To do that, I drilled a couple of holes in the leg and joined them into slots with a Dremel cutting wheel. Then I carved the power plug down so it could be threaded through those slots.  Obviously, make the slots in the leg as small as possible to get the cable in there -- you don't want to comprise the leg itself.  I started the slot using a hole-punch to make a divot, and then a couple progressively-larger drill bits up to the desired width of the slot.

[![Cutting the table leg slots](video/Cutting%20Table%20Leg%20Slots.gif)](video/Cutting%20Table%20Leg%20Slots.mp4)

*Click the animation for the full video (`video/Cutting Table Leg Slots.mp4`).*

<img src="images/build/Cut-down%20Power%20Plug.jpeg" alt="Cut-down power plug and slotted table leg" width="60%">

- Wear eye protection when using a cutting wheel, and clamp the leg so it can't move.
- When you carve down the plug, trim only the plastic housing around it. Don't cut into the cable's insulation or expose any metal.
- Deburr the edges of the slots so they can't cut into the cable over time.

## More build photos

<p>
  <img src="images/build/IMG_8121.jpeg" width="23%">
  <img src="images/build/IMG_8131.jpeg" width="23%">
  <img src="images/build/IMG_8133.jpeg" width="23%">
  <img src="images/build/IMG_8137.jpeg" width="23%">
</p>

The first photo shows the table before the wire hider, with the LED wires and power cable hanging loose.

## Credits

- [Dune Weaver](https://github.com/tuanchris/dune-weaver) by @Tuan
- The original cable-hider idea is by ChetT16 on the Dune Weaver Discord.
- This project was refined using Claude AI.

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
