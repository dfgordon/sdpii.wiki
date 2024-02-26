# Pictures

A picture in DHRLIB is a sequence of drawing commands encoded as a bitstream.
Conditional assembly controls availability of some picture related commands.

Command | `_builder=0` | `_builder=1`
----|----|----
`&DRAW` | &#x2714; | &#x2714;
`&REC` |  | &#x2714;
`&STOP` |  | &#x2714;
`&END` |  | &#x2714;
`&SEEKG` | &#x2714; | &#x2714;
`&SEEKP` |  | &#x2714;
`&TELLG` | &#x2714; | &#x2714;
`&TELLP` |  | &#x2714;

## Basic Recording

You can record a sequence of drawing commands for later rendering as follows.

1. Issue `&SEEKP(<addr>,0)`
2. Issue `&REC` to start recording
3. Issue any of the basic drawing commands
5. Issue `&END` to write the end of drawing marker
4. Issue `&STOP` to stop recording
5. (WIP) Issue `&TELLP(<end>,<bit>,<count>)` to get the statistics

Here,

* `<addr>` is the address where the drawing is stored
* `<end>` is a real variable that receives the ending address
* `<bit>` is a real variable that receives the ending bit offset
* `<count>` receives the number of commands in the drawing, not counting the end-of-drawing marker

## Basic Playback

Basic playback is as follows:

1. Issue `&SEEKG(<addr>,0)`
2. Issue `&DRAW AT <x>,<y>`

Here, `<addr>` is an expression with the address of the drawing, while `<x>` and `<y>` are expressions with horizontal and vertical offsets.
You can also playback a subset of the drawing commands:

1. Issue `&SEEKG(<addr>,<skip>)`
2. (WIP) Issue `&DRAW <count> AT <x>,<y>`

Here, `<skip>` is an expression with the number of commands to skip from the beginning, and `<count>` is the number of commands to draw.

## Overwrite Tail (WIP)

The following replaces commands 100 and beyond of the drawing at $6000, with commands 50-150 of the drawing at $7000.

```bas
BLOAD PIC1,A$6000
BLOAD PIC2,A$7000

&SEEKG(7*4096,50)
&SEEKP(6*4096,100)
&REC: &DRAW 100 AT 0,0: &END: &STOP
```

## Inserting (WIP)

The following inserts the drawing at $7000 at position 50 in the drawing at $6000.  It uses scratch space at $8000.

```bas
BLOAD PIC1,A$6000
BLOAD PIC2,A$7000

REM first copy tail to scratch

SEEKG(6*4096,50)
SEEKP(8*4096,0)
&REC: &DRAW AT 0,0: &END: &STOP

REM now copy both segments in turn

&SEEKP(6*4096,50): &REC

&SEEKG(7*4096,0)
&DRAW AT 0,0

&SEEKG(8*4096,0)
&DRAW AT 0,0

&END: &STOP
```

## Tips

* The `&DRAW` command is stateful, specifically cursor, color and mode comprise a state.
   * generally the state should be set first in any drawing
   * splicing in a way that interrupts cursor state will lead to unexpected results
* When translating a color drawing horizontally, best results are obtained by using increments of 28.
* `&DRAW` is not recursive.  Issuing `&DRAW` while recording merely copies all the commands from one drawing into another.
