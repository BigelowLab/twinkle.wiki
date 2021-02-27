Points and Polygons
================

A common task is associating a set of points with various polygons: to
which polygon feature does a point belong?

### An example using provided tools

Here we show how to use the `match_points_to_polygons()` function.
First, we gather raster data, points and make a multi-record set of
polygons.

``` r
library(dplyr)
library(sf)
library(stars)
library(twinkle)

v <- volcano_multi(what = "bands")
pts <- volcano_points(x = v)
y1 <- volcano_polygon()
y2 <- st_rotate(y1, pi/4)
y3 <- st_translate(y1, c(-250, 120))
poly <- dplyr::bind_rows(y1, y2, y3) # make them one object, one polygon per record.
```

Matches between one set of objects and another can have at least 3
forms… you chose depending upon your application. Keep in mind that each
point can belong to zero or more of the polygons. That makes keeping a
record a bit tricky.

-   A **logical matrix** that has n-point rows and n-polygon columns.
    Where TRUE a polygon (columns) contains the point (rows).

-   A sparsely populated **ragged list** of vectors of point indices for
    each of n-polygon vectors. A polygon that contains no points will be
    empty (length 0), otherwise each element is a vector of point
    indices each polygon contains.

-   A **string** representation for each point. A string is the
    concatenation of the polygon indices that contain the point. Points
    that belong to no polygon are assined `NA`.

First the matrix form. Column and row names are added for illustrative
purposes.

``` r
m1 <- match_points_to_polygons(pts, poly, form = 'matrix')
colnames(m1) <- paste("poly", seq_len(ncol(m1)))
rownames(m1) <- paste("point", seq_len(nrow(m1)))
head(m1)
```

    ##         poly 1 poly 2 poly 3
    ## point 1  FALSE  FALSE  FALSE
    ## point 2  FALSE  FALSE  FALSE
    ## point 3  FALSE  FALSE  FALSE
    ## point 4  FALSE  FALSE  FALSE
    ## point 5  FALSE  FALSE   TRUE
    ## point 6  FALSE  FALSE   TRUE

Next the sparse ragged list. There is one element for each polygon. In
this case every polygon contains some points.

``` r
m2 <- match_points_to_polygons(pts, poly, form = 'sparse')
m2
```

    ## Sparse geometry binary predicate list of length 3, where the predicate was `contains'
    ##  1: 10, 16, 31, 45, 48, 56, 62, 73, 84, 87
    ##  2: 10, 11, 23, 29, 31, 37, 48, 51, 56, 62, ...
    ##  3: 5, 6, 11, 15, 17, 51, 65, 69, 70, 76

Finally, we can make a string representation with is the concatenation
of polygon indices. A point that is contained only by polygon 2 will
have the value “2”, while a point that belongs to all three polygons
will be labeled “1,2,3”.

``` r
m3 <- match_points_to_polygons(pts, poly, form = 'string')
head(m3, 20)
```

    ##  [1] NA    NA    NA    NA    "3"   "3"   NA    NA    NA    "1,2" "2,3" NA   
    ## [13] NA    NA    "3"   "1"   "3"   NA    NA    NA

We’ll add the `string` form a column to the `pts` object,and then use it
to plot.

``` r
pts <- dplyr::mutate(pts, polygon = m3)

plot(v[,,,1], axes = TRUE, reset = FALSE)

plot(sf::st_geometry(pts), color = 'pink', add = TRUE, pch = 19, cex = 0.5)

plot(y1, col = NA, border = 'purple', add = TRUE)
plot(sf::st_geometry(pts %>% dplyr::filter(grepl("1", polygon))), 
     pch = 1, col = 'purple', add = TRUE)

plot(y2, col = NA, border = 'orange', add = TRUE)
plot(sf::st_geometry(pts %>% dplyr::filter(grepl("2", polygon))), 
     pch = 2, col = 'orange', add = TRUE, cex = 1.5)

plot(y3, col = NA, border = 'cornflowerblue', add = TRUE)
plot(sf::st_geometry(pts %>% dplyr::filter(grepl("3", polygon))), 
     pch = 0, col = 'cornflowerblue', add = TRUE, cex = 1.5)
```

![](points_polygons_files/figure-gfm/wrappers_plot-1.png)<!-- -->

### A from-scratch example with Penobscot Bay example

Here we show a way to access the point-polygon associations without
using a wrapper function.

``` r
sst <- stars::read_stars(system.file("datasets/20140601-20140630-sst.tif", 
                                     package = "twinkle"))
pts <- sf::read_sf(system.file("datasets/penbay-points.gpkg", 
                               package = 'twinkle'))

# make a convex hull around the points, but shrink it so we have some 
# points outside.  See https://cran.r-project.org/web/packages/sf/vignettes/sf3.html
chull <-  points_to_convexhull(pts)
cntrd <- sf::st_centroid(chull)
chull <- (chull - cntrd) * .75 + cntrd
chull <- sf::st_sf(id = "chull", geom = chull)  %>%
  sf::st_set_crs("WGS84")

# now read in the provided polygon and 
# merge it with the shrunken convex hull from above
polys <- sf::read_sf(system.file("datasets/penbay-polygons.gpkg", 
                               package = 'twinkle')) %>%
  dplyr::mutate(id = "poly") %>%
  dplyr::relocate(geom, .after = dplyr::last_col()) %>%
  dplyr::bind_rows( chull )

plot(sst[,,,1], reset = F, axes = TRUE,
     add.geom = list(polys, col = NA, border = "orange"))
plot(sf::st_geometry(pts), pch = 1, col = "pink", add = TRUE)
```

![](points_polygons_files/figure-gfm/load_packages-1.png)<!-- -->

### How are the points associated with the polygons?

You have some choices with `st_intersects`, `st_intersection`,
`st_contains`, and others yikes! We need want to know which **polygons**
a point belongs to… which may be from 0 to 2 in this case. I suggest
that you play with each so see which works for your needs. In the end we
want to add a column to the pts table that is called ‘polygon’ which
could have the values "“,”poly“,”chull" or “poly+chull”.

Let’s try `st_intersects` (but `st_contains` works well) and swap the
argument orders to compare.

``` r
i1 <- idx <- sf::st_intersects(polys, pts)
# Sparse geometry binary predicate list of length 2, where the predicate was `intersects'
#  1: 1, 3, 7, 9, 17, 23, 35, 45, 55, 59, ...
#  2: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, ...
 
i2 <- sf::st_intersects(pts, polys)
# Sparse geometry binary predicate list of length 100, where the predicate was `intersects'
# first 10 elements:
#  1: 1, 2
#  2: 2
#  3: 1, 2
#  4: 2
#  5: 2
#  6: 2
#  7: 1, 2
#  8: 2
#  9: 1, 2
#  10: 2
```

In each case, we get a list or indices - either one element for each
polygon with indices of points contained, or one element for each point
with indices for each polygon. We can mine that information to come up
with our polygon labels. But there is an alternative that might be less
laborious.

``` r
# first - get the results as a matrix (rows are points, columns are polys, TRUE means "in")
i3 <- sf::st_intersects(pts, polys, sparse = FALSE)
# head(i3)
#       [,1] [,2]
# [1,]  TRUE TRUE
# [2,] FALSE TRUE
# [3,]  TRUE TRUE
# [4,] FALSE TRUE
# [5,] FALSE TRUE
# [6,] FALSE TRUE

# this looks clunky, but it is quite fast
poly_only <- i3[,1] & !i3[,2]
chull_only <- !i3[,1] & i3[,2]
both <- i3[,1] & i3[,2]

# now construct the polygons vector
poly_names <- rep("", nrow(i3))
poly_names[poly_only] <- "poly"
poly_names[chull_only] <- "chull"
poly_names[both] <- "poly+chull"

pts <- pts %>%
  dplyr::mutate(polygon = poly_names)


plot(sst[,,,1], reset = F, axes = TRUE,
     add.geom = list(polys, col = NA, border = "orange"))
plot(sf::st_geometry(pts %>% dplyr::filter(polygon == "poly+chull")), pch = 19, col = "blue", add = TRUE)
plot(sf::st_geometry(pts %>% dplyr::filter(polygon == "chull")), pch = 19, col = "olivedrab", add = TRUE)
plot(sf::st_geometry(pts %>% dplyr::filter(polygon == "")), pch = 1, col = "pink", add = TRUE)
```

![](points_polygons_files/figure-gfm/points_poly_label-1.png)<!-- -->
