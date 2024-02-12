# Drawing Elements

## Trapezoids

The most efficient way to build up a picture is often to use trapezoids (British trapezium).  The coordinates given in the ampersand command

```bas
&trap at x0,x1,y0 to x2,x3,y1
```

are defined as in the following figure:

![trapezoids](trap.png)

Degenerate trapezoids (two or more vertices overlapping) are used to form triangles:

![triangles](triangle.png)

One of the sides must always be horizontal.  As an example,

```bas
&trap at 50,50,10 to 40,60,20
```

produces an isoceles triangle.  Juxtaposing triangles allows other shapes to be formed, e.g., a vertically oriented trapezoid:

![vertical](vert.png)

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