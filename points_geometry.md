Geometry
================

## Triangulation of a set of points

It can be useful to compute a simple Delaunay triangulation. Here you
get to chose one of two methods. The default it to use the
[geometry::delaunayn()](https://davidcsterratt.github.io/geometry/)
package. The method produces a table with POLYGON geometry per row. The
other option uses \[sf:st\_triangulate()\] whcih yields a single
GEOMETRYCOLLECTION. Using the default allows you to compute some simple
values (such as mean of values at vertices, *etc*).

``` r
pts <- sf::read_sf(system.file("datasets/penbay-points.gpkg", package = 'twinkle'))
mesh <- points_to_mesh(pts, method = 'geometry')
sst <- stars::read_stars(system.file("datasets/20140601-20140630-sst.tif", package = "twinkle"))
plot(sst[,,,1],
     main = "sst 2014-01-01",
     reset = FALSE,
     add.geom = list(sf::st_geometry(pts), col = 'blue', pch = 19))
plot(sf::st_geometry(mesh), add = TRUE, border = 'orange')
```

![](points_geometry_files/figure-gfm/points_to_mesh-1.png)<!-- -->

## Convex hull of a set of points

The convex hull is the shape that enclose the extreme extents of a
collection of points. Think of it as rubber band stretched around the
points.

``` r
pts <- sf::read_sf(system.file("datasets/penbay-points.gpkg", package = 'twinkle'))
    chull <- points_to_convexhull(pts)
```

    ## although coordinates are longitude/latitude, st_union assumes that they are planar

``` r
    sst <- stars::read_stars(system.file("datasets/20140601-20140630-sst.tif", package = "twinkle"))
    plot(sst[,,,1],
      main = "sst 2014-01-01",
      reset = FALSE,
      add.geom = list(sf::st_geometry(pts), col = 'blue', pch = 19))
    plot(sf::st_geometry(chull), add = TRUE, border = 'orange')
```

![](points_geometry_files/figure-gfm/convex_hull-1.png)<!-- -->
