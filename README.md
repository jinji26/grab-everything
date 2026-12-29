# Grab Everything

A cozy first-person tidying game for phones. Walk through a messy house, grab the clutter, and put every color back in its own row. Finish a room, get paid, and spend it on upgrades.

**Play:** https://jinji26.github.io/grab-everything/

- Maple Street: bedroom, bathroom, kitchen, living room, garage
- Sunny Side Mall, once the house is finished: clothes, toy, candy, sports and music shops
- Paper Lantern Books, once the mall is finished: kids, comics, cooking, travel and mystery sections
- Holiday House, once the bookstore is finished: Christmas, Halloween, Easter, July 4th, St. Patrick's, Valentine's, Thanksgiving and New Year's
- Wonder Hall Museum, once Holiday House is finished: dinosaur, Egyptian, ocean, space and knights' halls, with 429 to 489 things each
- Endless House, open as soon as you reach the museum: rooms the game makes up by itself. Room 1 has about 160 things, each new room has more, and from room 20 on they have about 1,000. A room number gives the same room on every phone
- Upgrades earned only by playing: more slots, radar, magnet, auto put-away, Cannon arm, big bag
- No ads, no timers, no payments
- Progress saves on your device. Settings has a save code for moving to another phone.

## Full screen

- **iPhone:** open the link in Safari, tap Share, then Add to Home Screen, and play from the new icon.
- **Android:** tap Play and it goes full screen. You can also install it from the browser menu.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole game: data at the top of the script, then the engine |
| `m/` | Shapes and colors for the scanned items |
| `t/` | Floor, wall and material textures |
| `i/` | Title screen pictures |
| `lib/` | Three.js r159 |

To add a place, copy a block in `HOUSES` near the top of the script and change its rooms.

The Endless House is built from two lists, `PLACE` (kitchen, castle, submarine...) and `LOOK` (Spooky, Candy, Royal...). `goalOf` sets how many things each room number has. Raise `MADE` by one after changing any of them. A room someone is halfway through keeps its old plan in their save.

## Credits

- Item scans and surface photos: [Poly Haven](https://polyhaven.com), CC0
- 3D engine: [Three.js](https://threejs.org), MIT license (see `lib/three-LICENSE.txt`)
- Fonts: Lilita One and Outfit, from Google Fonts
