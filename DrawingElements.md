# Drawing Elements

## Trapezoids

Due to the way the Apple II screen buffer works, a horizontally oriented trapezoid can be rendered efficiently.  For this reason, trapezoids are central in DHRLIB.  The coordinates given in the ampersand command

```bas
&trap at x0,x1,y0 to x2,x3,y1
```

are defined as in the following figure:

![trapezoids](trap.png)

It is important to understand that degenerate trapezoids are allowed, i.e., vertices are allowed to overlap.  This allows formation of primitive triangles:

![triangles](triangle.png)

Primitive triangles can be juxtaposed to form arbitrary triangles or other shapes:

![vertical](vert.png)

Continuing the process, any shape can be tessellated.

## Brushes

There are 8 brushes of roughly circular shape.  The bounding rectangles are as follows:

Brush | Horizontal | Vertical
------|------------|---------
0 | 1 | 1
1 | 4 | 3
2 | 8 | 4
3 | 12 | 5
4 | 18 | 8
5 | 24 | 10
6 | 36 | 15
7 | 48 | 20

The brushes are defined by a table stored within `DHRLIB`.  Brushes can be rendered somewhat more efficiently than a trapezoid, but this is offset by the greater number of strokes typically needed to achieve a given effect.