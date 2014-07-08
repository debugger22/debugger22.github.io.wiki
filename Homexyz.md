# ---------------------


This week I completed `refraction_angle`. Now it also works with `Ray3D` and `Plane`. This function calculates transmitted vector after refraction. `medium1` and `medium2` can be `Medium` or any sympifiable object. If`incident` is an object of `Ray3D`, `normal` also has to be an instance of `Ray3D` in order to get the output as a `Ray3D`. If plane of separation is not provided and normal is an instance of `Ray3D`, normal will be assumed to be intersecting incident ray at the plane of separation. This will not be the case when `normal` is a `Matrix` or any other sequence.
If `incident` is an instance of `Ray3D` and `plane` has not been provided and `normal` is not `Ray3D`, output will be a `Matrix`. It is dependent on `Plane` so I haven't added tests for it.

Here's the link to the PR https://github.com/sympy/sympy/pull/7626

This week I also worked on making spherical mirrors in SymPy. There were few issues that I faced while working on this. One of them was to find the extreme points of the curve(aperture). It's an amalgamation of 2D and 3D geometry.