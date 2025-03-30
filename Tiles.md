# Tiles

Tiles are used for text and maps.  Tiles are dimensioned in units of cells.  Each cell is 14x8 pixels.

* standard size fonts are 1x1 cells, or 14x8 pixels
* standard map tiles are 2x2 cells, or 28x16 pixels

Conditional assembly controls availability of some tile related commands.

Command | `_pics=1` | `_pics=2` | `_pics=3`
----|----|----|----
`&SCROLL` | &#x2714; | &#x2714; | &#x2714;
`&AUX` |  | &#x2714; | &#x2714;
`&TILE` |  | &#x2714; | &#x2714;
`&PRINT` |  | &#x2714; | &#x2714;
`&CLEAR` |  | &#x2714; | &#x2714;
`&BANK` |  |  | &#x2714;
`&MAP` |  |  | &#x2714;

## Pixel Storage

The tile pixels are stored just as they are in the screen buffer.  In particular, the high bit is not used.  As a result, there is a 12.5% waste factor in the tile storage.  This is tolerated in exchange for faster screen transfers.  This also explains why cells are a multiple of seven pixels.

## File Format

The tiler program `TILE` allows you to create tile sets.  Starting with v0.1.0, the format of the file is

Offset | Value | Bytes
-------|-------|-------
0 | H = horizontal cells | 1
1 | V = vertical cells | 1
2 | tile 1 auxiliary page | H⨉V⨉8
2+H⨉V⨉8 | tile 1 main page | H⨉V⨉8
2+2⨉H⨉V⨉8 | tile 2 auxiliary page | H⨉V⨉8
2+3⨉H⨉V⨉8 | tile 2 main page | H⨉V⨉8
etc. | |

The page data consists of the screen bytes for the tile in reverse memory order.  The number of tiles can be worked out using `N = (L-2)/(H*V*16)`, where `L` is the length of the file.

The v0.0.0 tiles can be converted using `scripts/dev/upgradeTiles.py`.  This requires Python and a2kit.

## Text

Standard text is rendered using tiles by means of the `&print` ampersand.  As of this writing `&print` is specialized for 1x1 tiles.  The `&tile` ampersand can also be used to display a font glyph, and works for any size tile.

A font is nothing more than a 1x1 tile set.  See the `&aux` ampersand for how to stash a font in auxiliary memory for use by `&print`.

## Map

The mapper program `MAP` allows you to create an uncompressed map composed of tiles.  Only 2⨉2 tiles are allowed in maps.  The `&map` ampersand can display a sub-region of the map.  DHRLIB does not deal with map compression.  The idea is that higher level code will extract a submap from a large, possibly compressed map, in its own way.  The submap can then be passed to DHRLIB for rendering.  The uncompressed map format is as follows:

Offset | Value | Bytes
-------|-------|-------
0 | H = horizontal tiles | 1
1 | V = vertical tiles | 1
2 | N = north terrain | 1
3 | S = south terrain | 1
4 | E = east terrain | 1
5 | W = west terrain | 1
6 | interior terrain | H*V

The N,S,E,W values are the tile to display if the viewing window is outside the map data in the given direction.
The interior terrain is stored as a sequence of rows, with one byte per tile.  The byte value identifies the tile.

See the `&bank` ampersand for how to stash a tile set in bank switched memory for use by `&map`.

## Multi-level Maps

The `MAP` program provides for multi-level maps.  The format is nothing more than the concatenation of single-level maps (including header).  `MAP` assumes every level has the same dimensions, although nothing in `DHRLIB` requires this.  In fact, there is no notion of multi-level maps in `DHRLIB` at all.  To change levels you simply change the map pointer.

## Scrolling

There is a `&scroll` ampersand that can scroll an arbitrary screen window.  It operates on cells.  It is *not* recommended to use this for map scrolling.  Maps are scrolled by simply repainting the map window.  While it is possible to make this operation faster and smoother by copying screen cells, the added complexity has, so far, not been worth it.