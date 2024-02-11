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
