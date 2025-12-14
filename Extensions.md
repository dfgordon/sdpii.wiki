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

* Use this space for code that never reads or writes to the display
    - If the code is in the main text area, precede the ampersand with `S = PEEK(254): POKE 254,0`
    - If the code is in the auxiliary text area, precede the ampersand with `S = PEEK(254): POKE 254,255`
    - In either case follow the ampersand with `POKE 254,S` (can be omitted if DHRLIB state is unimportant)
* Put identical code and data in both main and auxiliary text pages *and*
    - never write to the text pages *or*
    - always write identical data to both main and auxiliary text pages

## Zero Page Usage

DHRLIB, in combination with its dependencies, uses almost all of the main zero page.  The locations that are not used are

$1E, $E3, $EF

On the other hand, DHRLIB does not change the meaning of system (monitor, Applesoft, ProDOS) locations.  This includes graphics locations.  Therefore system locations that are normally considered safe for temporaries remain so under DHRLIB.

Moreover, the following DHRLIB locations are safe for temporaries:

$05, $06, $07, $FA, $FB, $FC, $FD

The auxiliary zero page is not used at all (but remember the upper half is reserved by ProDOS).  