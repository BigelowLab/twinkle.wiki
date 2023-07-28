Masking
================

So you have a raster and a polygon, and you want to make all of the
pixels outside of the polgoon NA. How do you do it?

``` r
library(stars)
```

    ## Loading required package: abind

    ## Loading required package: sf

    ## Linking to GEOS 3.7.2, GDAL 3.0.4, PROJ 6.3.2; sf_use_s2() is TRUE

``` r
library(sf)
library(twinkle)
x = read_stars(system.file("tif/L7_ETMs.tif", package = "stars")) 
m = cbind(c(290000, 295000, 292500, 290000),
          c(9113000, 9115000, 9118000, 9113000))
p = st_sfc( st_polygon(list(m)) ) |> 
  st_set_crs(31985)
m = mask_stars(x, p)

# a little helper function for plotting
plot_p = function() plot(p, add = TRUE, border = 'orange')

z = c(x,m, along = 'band')

plot(z, hook = plot_p, mfrow = c(2,6))
```

    ## downsample set to 1

![](masking_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->

You can also invert the selection…

``` r
minvert = mask_stars(x, p, invert = TRUE)
z = c(x,minvert, along = 'band')
plot(z, hook = plot_p, mfrow = c(2,6))
```

    ## downsample set to 1

![](masking_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->
