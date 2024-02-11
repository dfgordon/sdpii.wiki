## Ampersands

To try the ampersand library in immediate mode, just boot the floppy. You should get the FP prompt with the ampersands and a font preloaded.  Try this:
```bas
&dhr
&hcolor = 11
&trap at 10,50,10 to 20,30,50
&hcolor = 1,1,2,2
&stroke #7 at 500,100
&print "Hello World!" at 1,1
```
The (232) pointer is shared by `&PRINT`, `&TILE`, and `&DRAW`, so be sure to reset it as needed.

### Graphics

* `& dhr` - initialize DHR
* `& mode=aexpr` - plotting mode, 0=normal, 128=xor
* `& hcolor = aexpr[,aexpr,aexpr,aexpr]` - set a color or dither pattern
* `& hplot aexpr,aexpr [{to aexpr,aexpr}]` - same as HGR equivalent
* `& stroke #aexpr at aexpr,aexpr` - brush stroke, brushes are built in
* `& tile #aexpr at aexpr,aexpr` - render tile at column,row; tiles must be loaded at (232)
* `& print sexpr at aexpr,aexpr` - print string to DHR screen at column,row; font must be loaded at (232)
* `& trap at x0,x1,y0 to x2,x3,y1` - fill trapezoid defined by upper and lower segments (coords can be aexpr)
* `& draw at aexpr,aexpr` - draw binary encoded picture, picture must be loaded at (232)

### Utility

* `& bit (aexpr,real)` - test bit aexpr, real variable is tested and receives result
* `& inistk` - initialize internal stack (istack)
* `& stkptr > real` - copy istack pointer to real variable
* `& psh < aexpr` - push value of expression onto istack
* `& pul > real` - pull byte from istack and store in real variable


