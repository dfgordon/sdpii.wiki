# Extensions

There is a way to hook an extension library into DHRLIB, so that the extension doesn't need its own ampersand vector or dispatcher.  The extension library has to provide a table of the form

```asm
extension   ASC 'CMD1',00
            DA  myRoutine1
            ASC 'CMD2',00
            DA  myRoutine2
*           ...other routines
            HEX 00
```

From BASIC issue `& ext = <address of extension>` to hook this library in.  You can unhook it with `& ext = 0`.

## Syntax Rules

The DHRLIB dispatcher is written to be small, so if some commands are left-substrings of others, order matters.  The command that is the substring has to come second.

The DHRLIB dispatcher will try the extension ampersands first.  Therefore the extension commands cannot be left-substrings of any native commands.  The reverse is OK.

As a corollary, if the ampersand is triggered by a token, it cannot be a token that is already used by DHRLIB, or else the DHRLIB command will be shadowed.

The DHRLIB syntax convention is to prefer BASIC-style syntax, falling back to function-like syntax only where the former becomes unwieldy.  Quoted commands, i.e., those which contain a token as a substring, are never used.

## Maintaining Aux State

DHRLIB maintains the state of the main/auxiliary display switch ("aux state") in zero page location 254.  Ampersands that either affect the aux state or disturb location 254 are supposed to return by first putting the aux state in 254 and then restoring the state of the caller.  Then when the next ampersand is dispatched, DHRLIB can restore its own state.

Extensions are free to manipulate the aux state, but should follow the above convention in order to avoid disturbing the DHRLIB drawing state.

## Using Text Pages for Code

Extensions may want to use either the main or auxiliary text pages for code.  When DHRLIB switches between main and auxiliary display memory, the text pages are also perforce switched.  To run code in the switched areas the following methods can be considered.

* Use this space for code that never switches the display
    - DHGR text is OK because `gout` restores the state of the caller
    - If the code is in the main text area, precede the ampersand with `S = PEEK(254): POKE 254,0`
    - If the code is in the auxiliary text area, precede the ampersand with `S = PEEK(254): POKE 254,255`
    - In either case follow the ampersand with `POKE 254,S` (can be omitted if DHRLIB state is unimportant)
* Put identical code and data in both main and auxiliary text pages *and*
    - never write to the text pages *or*
    - always write identical data to both main and auxiliary text pages

There is also the problem that the monitor and/or firmware may be using "screen holes" either as temporary or even permanent storage.  Whether this can be worked around is still being investigated.

## Zero Page Usage

DHRLIB, in combination with its dependencies, uses almost all of the main zero page.  The locations that are not used are

$1E, $E3, $EF

On the other hand, DHRLIB does not change the meaning of system (monitor, Applesoft, ProDOS) locations.  This includes graphics locations.  Therefore system locations that are normally considered safe for temporaries remain so under DHRLIB.

Moreover, the following DHRLIB locations are safe for temporaries:

$05, $06, $07, $FA, $FB, $FC, $FD

The auxiliary zero page is not used at all (but remember the upper half is reserved by ProDOS).

## Compressed Maps

`DHRLIB` deliberately specifies no particular compression scheme, but the `&map` ampersand works in a way that can be integrated with an expander that is provided externally.

### Expanding the Full Map

If the user wants to take the approach of expanding the whole map all at once (probably in place), then there is no particular difficulty.  Just expand the map and work with it as usual.

### Expanding Submaps

If the user wants to expand submaps in real time to conserve memory, `DHRLIB` provides a structure to ease the process.

The main thing to understand is that you will be factoring the `&map` ampersand into two operations, in between which you insert your submap expansion.  The first `&map` call will create a provisional submap at location $200 (input buffer), which will have the correct header, and also the correct "ghost tiles" (visible tiles outside the map's domain).  All the user's submap expansion has to do is copy interior tiles to locations offset from $206.  No special action is needed to account for denizens, just copy the data.  Then the second `&map` call will render the submap, denizens and all.

One issue to be careful of is the provisional submap will gather interior cells from areas in memory that are projected forward based on where the tile *would be* if the map were already expanded.  This causes no harm unless the projected addresses encompass the I/O area ($C000-$D000), in which case it might be a very bad business indeed.  So always check that the full expanded map would not extend into this area.

### Compressing Submaps

If something changes in a detached submap and it needs to be copied back to a compressed map, there is no particular code in `DHRLIB` to help with this, but knowledge of the detached submap header format may be useful:

Offset | Value | Bytes | Notes
-------|-------|-------|------
0 | submap horizontal tiles | 1 |
1 | submap vertical tiles | 1 |
2 | address of first tile | 2 | used to find denizens
4 | main map horizontal tiles | 1 |
5 | main map vertical tiles | 1 |

The tricky thing here is the address of the first tile.  This is the address where that tile *would be* if the map were expanded.  This allows the denizen search to succeed even with a compressed map.

### Tips

* Find the auxiliary buffer and denizen buffer by counting backwards from the end, then it will work whether the map is compressed or not
* If you need to expand submaps for multi-level maps, it might be useful to build a table of level-addresses during initialization
* The compressed data can take any form, but the header formats have to be adhered to for this system to work

