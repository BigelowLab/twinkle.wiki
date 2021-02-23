Random Points
================

A common need in distribution modeling is to randomly sample a
multi-dimensional regular grid. Random sampling is required when using
presence-only models (like
[maxent](https://biodiversityinformatics.amnh.org/open_source/maxent/)).
You may need to avoid missing data, presence points, or confine your
search to a polygon.

`twinkle` provides the `random_points()` function to generate random
points. Let’s load the three Penobscot Bay datasets, and associated
points and polygons.

### Load some data

We load all of the data, but we’ll actually just take the first 2 days
of the month to keep things simple.

``` r
suppressPackageStartupMessages(
  { library(stars)
    library(sf)
    library(twinkle)
  }
)

x <- list(
  stars::read_stars(system.file("datasets/20140601-20140630-sst.tif", 
                                     package = "twinkle"))[,,,1:2],
  stars::read_stars(system.file("datasets/20140601-20140630-sst_slope.tif", 
                                       package = "twinkle"))[,,,1:2],
  stars::read_stars(system.file("datasets/20140601-20140630-sst_cum.tif", 
                                       package = "twinkle"))[,,,1:2] ) %>%
  bind_stars(along = 1, nms = c("sst", "slope", "cum"))



points <- sf::read_sf(system.file("datasets/penbay-points.gpkg", package = 'twinkle')) %>%
  dplyr::filter(layer %in% (1:2))

poly <- sf::read_sf(system.file("datasets/penbay-polygons.gpkg", package = 'twinkle'))
```

### Just sample everywhere

First we can simply sample everywhere. We’l show the points draped over
just the bands for the first attribute (in this case ‘sst’).

``` r
rnd_pts <- random_points(x)
plot(x[1,,,], reset = FALSE, key.pos = NULL,
     main = paste("sst", 1:2),
     add.geom = list(sf::st_geometry(rnd_pts), col = 'orange', pch = 19))
```

![](random_points_files/figure-gfm/sample_everywhere-1.png)<!-- -->

Let’s look at the contents of the random points (see below). In addition
to the data values (sst, slope and cum) at each point, we also retrieve
some simple navigation information about each point.

-   *geometry* in this case 2d POINT at cell centers,
-   *index* a three dimensional index to the col/row/band location,
-   *cell* a 2 dimensional index to each cell within a band,
-   *col/row* row and column indices,
-   *band* the band index number (not the band value).

<!-- -->

    rnd_pts
    # Simple feature collection with 100 features and 8 fields
    # geometry type:  POINT
    # dimension:      XY
    # bbox:           xmin: -69.19 ymin: 43.79 xmax: -68.49 ymax: 44.5
    # geographic CRS: WGS 84
    # # A tibble: 100 x 9
    #    index  cell   col   row  band   sst      slope    cum       geometry
    #    <int> <dbl> <dbl> <dbl> <dbl> <dbl>      <dbl>  <dbl>    <POINT [°]>
    #  1  5709   597    29     9     2  282.  0.0000266 42333. (-68.91 44.42)
    #  2  5430   318    34     5     2  282. NA         42328. (-68.86 44.46)
    #  3  9859  4747    61    67     2  282.  0.0000340 42573. (-68.59 43.84)
    #  4  4933  4933    34    70     1  282.  0.0000100 42226. (-68.86 43.81)
    #  5  1388  1388    39    20     1   NA  NA            NA  (-68.81 44.31)
    #  6  6913  1801    26    26     2  283.  0.0000151 42356. (-68.94 44.25)
    #  7  8046  2934    23    42     2  283.  0.0000215 42385. (-68.97 44.09)
    #  8  2612  2612    56    37     1  283.  0.0000492 42130. (-68.64 44.14)
    #  9 10146  5034    64    71     2  282.  0.0000348 42599.  (-68.56 43.8)
    # 10  6421  1309    31    19     2  283.  0.0000232 42350. (-68.89 44.32)
    # # … with 90 more rows

### Sample but avoid missing data

``` r
rnd_pts <- random_points(x, na.rm = TRUE)
plot(x[1,,,], reset = FALSE, key.pos = NULL,
     main = paste("sst", 1:2),
     add.geom = list(sf::st_geometry(rnd_pts), col = 'orange', pch = 19))
```

![](random_points_files/figure-gfm/sample_NA-1.png)<!-- -->

### Sample within a polygon

We suppress messages only because we get this
`although coordinates are longitude/latitude, st_contains assumes that they are planar`
At this scale it probably doesn’t matter.

``` r
suppressMessages(rnd_pts <- random_points(x, n = 50, polygon = poly))
plot(x[1,,,], key.pos = NULL,
     main = paste("sst", 1:2),
     add.geom = list(sf::st_geometry(rnd_pts), col = 'orange', pch = 19))
```

![](random_points_files/figure-gfm/sample_poly-1.png)<!-- -->

### Avoid specified points

``` r
avoid_pts <- random_points(x, n = 200, polygon = poly) %>%
  dplyr::mutate(color = "orange")
```

    ## although coordinates are longitude/latitude, st_contains assumes that they are planar

``` r
pts <- random_points(x, n = 100, points = avoid_pts) %>%
  dplyr::mutate(color = "blue") %>%
  dplyr::bind_rows(avoid_pts)
```

    ## although coordinates are longitude/latitude, st_intersects assumes that they are planar

    ## although coordinates are longitude/latitude, st_intersects assumes that they are planar

``` r
plot(x[1,,,], key.pos = NULL,
     main = paste("sst", 1:2),
     add.geom = list(sf::st_geometry(pts), col = pts$color, pch = 19))
```

![](random_points_files/figure-gfm/sample_avoid-1.png)<!-- -->

### Complex limits

You can specify a combination of polygons, pts, and `na.rm`. The order
of operation is…

-   select n\*m points at random either at large or within `polygon` if
    provided,

-   remove NAs if `na.rm = TRUE`,

-   avoid specified points is `!is.null(points)`
