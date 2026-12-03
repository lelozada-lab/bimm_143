# Class 7: Machine Learning 1
Leslie Lozada TSN: 200321990

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionality reduction**.

## K-means

The main function in “base R” for K-means clusterring is called
`kmeans()`

Before we go too deep let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this we
can use the `rnorm()`function:

``` r
rnorm(10)
```

     [1] -0.63137550 -0.12241748 -1.16682805  0.18851588  0.51185090 -0.08526523
     [7] -0.00569012 -1.36798426  0.04309900  0.10863899

``` r
hist(rnorm(10000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c(rnorm(30, mean=-3), rnorm(30, mean=+3)) 

x <- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -2.6908163  2.2986129
     [2,] -4.9177233  1.6013184
     [3,] -3.4183498  1.8404211
     [4,] -3.0811596  2.2536542
     [5,] -3.7588441  2.1787007
     [6,] -4.0279193  4.2189433
     [7,] -1.9223600  2.1773704
     [8,] -1.4009299  2.6003690
     [9,] -3.8470594  2.2210892
    [10,] -3.3299536  1.2665293
    [11,] -1.8875073  3.2636408
    [12,] -2.3765593  3.2749219
    [13,] -4.9805450  3.6461604
    [14,] -3.4337224  3.7451822
    [15,] -5.8989108  3.4600437
    [16,] -2.1056351  2.9143862
    [17,] -4.4272830  2.9679802
    [18,] -2.0530723  2.8820890
    [19,] -3.6169000  3.3212116
    [20,] -3.5457474  4.1167658
    [21,] -1.6781028  1.6833907
    [22,] -2.3384256  3.2593071
    [23,] -1.2224595  3.0969602
    [24,] -3.6674837  3.3566048
    [25,] -2.1417606  2.5276074
    [26,] -3.0455990  3.2994991
    [27,] -3.0196567  2.8584700
    [28,] -2.1669949  3.5925939
    [29,] -3.0853254  3.0486748
    [30,] -0.4954577  2.9635670
    [31,]  2.9635670 -0.4954577
    [32,]  3.0486748 -3.0853254
    [33,]  3.5925939 -2.1669949
    [34,]  2.8584700 -3.0196567
    [35,]  3.2994991 -3.0455990
    [36,]  2.5276074 -2.1417606
    [37,]  3.3566048 -3.6674837
    [38,]  3.0969602 -1.2224595
    [39,]  3.2593071 -2.3384256
    [40,]  1.6833907 -1.6781028
    [41,]  4.1167658 -3.5457474
    [42,]  3.3212116 -3.6169000
    [43,]  2.8820890 -2.0530723
    [44,]  2.9679802 -4.4272830
    [45,]  2.9143862 -2.1056351
    [46,]  3.4600437 -5.8989108
    [47,]  3.7451822 -3.4337224
    [48,]  3.6461604 -4.9805450
    [49,]  3.2749219 -2.3765593
    [50,]  3.2636408 -1.8875073
    [51,]  1.2665293 -3.3299536
    [52,]  2.2210892 -3.8470594
    [53,]  2.6003690 -1.4009299
    [54,]  2.1773704 -1.9223600
    [55,]  4.2189433 -4.0279193
    [56,]  2.1787007 -3.7588441
    [57,]  2.2536542 -3.0811596
    [58,]  1.8404211 -3.4183498
    [59,]  1.6013184 -4.9177233
    [60,]  2.2986129 -2.6908163

``` r
plot(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers =2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.986075  2.864536
    2  2.864536 -2.986075

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 57.91719 57.91719
     (between_SS / total_SS =  89.9 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `k$size` etc. to access each component
result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details clustering
> membership?

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1 -2.986075  2.864536
    2  2.864536 -2.986075

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=c("pink", "purple"))
```

![](class07_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
plot(x, col=k$cluster) + 
  points(k$centers, col="purple", pch=15)
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

    integer(0)

> Q. Run ’kmeans\` again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k4 <- kmeans(x, centers = 4)

plot(x, col=k4$cluster) + 
  points(k4$centers, col="purple", pch=15) 
```

![](class07_files/figure-commonmark/unnamed-chunk-11-1.png)

    integer(0)

> **N.B.** You need to tell K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and pick the best
one:

``` r
ans <- NULL 

for(i in 1:10) {
  #cat(i, "\n")
  km <- kmeans(x, centers = i)
  ans <- c(ans, km$tot.withinss)
}
```

``` r
plot(ans, typ="o", xlab="Number of Clusters", ylab="Total Sum of Square Distance")
```

![](class07_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function in “base” R for hierarchical clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`.

``` r
d <- dist(x)

hc <- hclust(d)

hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](class07_files/figure-commonmark/unnamed-chunk-15-1.png)

Once we have our `hclust()` object (“tree” or “cluster dendogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
grp <- cutree(hc, k=4)
```

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e. colored by cluster membership from cutting the tree)?

``` r
grp <- cutree(hc, h=8)
```

## Principal Component Analysis (PCA)

PCA is a dimensionality reduction technique method that is popular for
revealing patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

The data frame has 17 rows and 4 columns. The function nrow(x) gives the
number of rows, while ncol(x) gives the number of columns.

> Q2. Which approach to solving the ‘row-names problem’ mentioned above
> do you prefer and why? Is one approach more robust than another under
> certain circumstances?

- The second method is preferred because it is more simple and requires
  less code. It automatically assigns the first column as row names when
  importing the data. This approach is more reliable when we know the
  first column contains row names. However, the first approach is useful
  when we need to inspect the data before making changes.

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q3: Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-22-1.png)

Some plots:

``` r
library(tidyr)

# Convert data to long format for ggplot with `pivot_longer()`
x_long <- x |> 
          tibble::rownames_to_column("Food") |> 
          pivot_longer(cols = -Food, 
                       names_to = "Country", 
                       values_to = "Consumption")

dim(x_long)
```

    [1] 68  3

``` r
# Create grouped bar plot
library(ggplot2)
```

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q4. Changing what optional argument in the above ggplot() code results
> in a stacked barplot figure?

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "stack") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)

- Changing the position argument in geom_col() from “dodge” to “stack”
  creates a stacked bar plot instead of placing the bars side by side.

### Pairs plots and heatmaps

> Q5. We can use the pairs() function to generate all pairwise plots for
> our countries. Can you make sense of the following code and resulting
> figure? What does it mean if a given point lies on the diagonal for a
> given plot?

One plot that can be useful for small datasets is a `pairs()` plot.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-27-1.png)

- The pairs() function creates scatterplots comparing food consumption
  between the four countries. The plots show a positive relationship,
  meaning that food types with higher consumption in one country
  generally have higher consumption in another. If a point lies on the
  diagonal line, it means that the two countries have equal consumption
  values for that food type.

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

Another useful visualization approach:

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](class07_files/figure-commonmark/unnamed-chunk-28-1.png)

> Q6. Based on the pairs and heatmap figures, which countries cluster
> together and what does this suggest about their food consumption
> patterns? Can you easily tell what the main differences between N.
> Ireland and the other countries of the UK in terms of this data-set?

- England and Wales have the most similar food consumption patterns,
  with Scotland also being fairly similar. Northern Ireland is the most
  different. It appears to consume less of some foods, like alcoholic
  drinks and fresh vegetables, but more fresh potatoes. However, it is
  difficult to tell all the differences just from the graphs.

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

## PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca <- prcomp(t(x))
```

We can see how well out PCA results are doing in terms of the *variance
captured* form the origional data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is out main result. We can use it to make a result
figure often called a PCA plot (or score-plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
# Create a data frame for plotting
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
library(ggplot2)

df <- as.data.frame(pca$x)
df$Country <- rownames(df)

ggplot(df) +
  aes(x = PC1, y = PC2, label = Country) +
  geom_point(color = "grey") +
  geom_text(aes(color = Country), vjust = -0.5) +
  scale_color_manual(values = c(
    "England" = "orange",
    "Wales" = "red",
    "Scotland" = "blue",
    "N.Ireland" = "darkgreen"
  )) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-34-1.png)

## Digging Deeper (variable loadings)

A “loadings” plot can show us how the origional dimensions contribute to
our new PC axis. This is detailed in the `pca$rotation` component of our
result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) + 
  aes(PC1, row.names(pca$rotation))+ 
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 maninly tell us about?

``` r
ggplot(pca$rotation) +
  aes(x = PC2,
      y = reorder(rownames(pca$rotation), PC2)) +
  geom_col(fill = "steelblue") +
  xlab("PC2") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](class07_files/figure-commonmark/unnamed-chunk-37-1.png)

- The two main food groups are fresh potatoes and soft drinks. PC2
  mainly shows the differences in consumption of these foods between
  countries, especially how Scotland differs from the others.
