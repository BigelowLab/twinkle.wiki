Points and Polygons
================

### Load some data

*\[Note warnings and messages about applying planar functions on
longitude/latitude coordinates have been suppressed.\]*

``` r
library(dplyr)
library(sf)
library(stars)
library(twinkle)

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
