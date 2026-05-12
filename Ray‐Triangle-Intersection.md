# Ray-Triangle Intersection
It is time for the basis of this whole project: the Ray-Triangle Intersection test.

There are several algorithms for calculating the intersection of a ray and triangle in the dimensions. I will be using one of the more common implementations, namely the [Möller Trumbore algorithm](https://en.wikipedia.org/wiki/M%C3%B6ller%E2%80%93Trumbore_intersection_algorithm).

# Theory

## Ray

A ray can be defined by its origin `O` and direction `D`.

All points on the ray are then parametrized by `P = O + t * D` where `t` is a parameter `[0, inf)`.

## Triangle

A triangle can be defined by its corners, `A`, `B`, and `C`.

This also gives us its edges.

We can consider the triangle as a subset of the infinite plane it lies on.

That plane is spanned by two of the triangle's edge vectors, for example `B - A` and `C - A`.

The theoretical plane would then be parametrized by `P = A + u * (B - A) + v * (C - A)` where `u` and `v` are parameters `[-inf, inf]`.

In fact, using these edges as our basis, we can see it as a sort of weighted sum of the corners, relative to `A`.

With this definition, it turns out only values of `u` and `v` in `[0, 1]` are reasonable. Furthermore, the condition `u + v = 1` must be true for any point in the triangle.

This is what is called [barycentric coordinates](https://en.wikipedia.org/wiki/Barycentric_coordinate_system).

## Intersection

We now have two equations for the hit point, `P`. Setting them equal yields

`O + t * D = A + u * (B - A) + v * (C - A)`.

Which, after moving all constants to the right and unknowns to the left yields

 `t * (-D) + u * (B - A) + v * (C - A) = O - A`

This is a system of three equations and three unknowns, `t`, `u`, and `v`.

It can be restated as a matrix equation

```
[   |      |       |    ] [t] = [    |    ]
[ (-D)  (B - A) (C - A) ] [u] = [ (O - A) ]
[   |      |       |    ] [v] = [    |    ]
```

Which can be solved as a typical linear system `Ax = b`.

## Implementation

The real Möller Trumbore algorithm does not solve this equation using a general 3x3 method, instead it uses a more computationally efficient approach that allows reusing some results, avoiding unnecessary adds, multiplys, and divides:

![Möller Trumbore](https://henryzxu.github.io/pathtracing-p1/images/Screen%20Shot%202019-03-12%20at%209.00.06%20PM.png)

Many thanks to [henryzxu's blog post](https://henryzxu.github.io/pathtracing-p1/) for the explanation and image.