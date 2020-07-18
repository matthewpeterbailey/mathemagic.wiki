Determine whether 2 straight line segments have an intersection, at which point this intersection lies and whether it lies on each line. 

## Input
```
mathemagic.intersect(line1StartPoint, line1EndPoint, line2StartPoint, line2EndPoint)

// e.g. Line segments intersect
mathemagic.intersect({ x: -1, y: -1 }, { x: 1, y: 1 }, { x: -1, y: 1 }, { x: 1, y: -1 })

```

## Output
```
{
  atPoint: {
     x: number,
     y: number
  };
  onLine1: boolean,
  onLine2: boolean,
  intersects: boolean
}

// e.g. Line segments intersect
{
  atPoint: { x: 0, y: 0 },
  onLine1: true,
  onLine2: true,
  intersects: true,
}

```

**atPoint:** the point at which an intersection occurs (or would occur if the straight lines were infinitely long)

**onLine1:** does the intersect lie on the line 1 line segment

**onLine2:** does the intersect lie on the line 2 line segment

**intersects:** if the intersection points lies on both line segments then the line segments intersect


## Other examples
##### Line segments do not intersect but the intersect would lie on a segment if the lines were infinitely long
```
mathemagic.intersect({ x: -1, y: -1 }, { x: -0.5, y: -0.5 }, { x: -1, y: 1 }, { x: 1, y: -1 })

// result
{
  atPoint: { x: 0, y: 0 },
  onLine1: false,
  onLine2: true,
  intersects: false,
}
```
---
##### Line segments do not intersect but the lines would intersect if they were infinitely long, the intersect does not lie on either segment
```
mathemagic.intersect({ x: -1, y: -1 }, { x: -0.5, y: -0.5 }, { x: -1, y: 1 }, { x: -0.5, y: 0.5 })

// result
{
  atPoint: { x: 0, y: 0 },
  onLine1: false,
  onLine2: false,
  intersects: false,
}
```
---
##### Line segments do not intersect but the lines would intersect if lengthened, although the intersect does not lie on either segment (parallel lines)
```
mathemagic.intersect({ x: -1, y: -1 }, { x: -1, y: 1 }, { x: 1, y: -1 }, { x: 1, y: 1 })

// result
{
  atPoint: { x: NaN, y: NaN },
  onLine1: false,
  onLine2: false,
  intersects: false,
}
```
