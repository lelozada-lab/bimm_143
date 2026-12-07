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

     [1]  0.77111526  0.06609475 -0.20506623 -0.91995643 -1.42692960  0.39671607
     [7]  1.78223120  2.10737573  1.09375886  1.61421110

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
     [1,] -3.7075193  3.4072834
     [2,] -2.9242000  3.8756110
     [3,] -3.1846866  2.5234036
     [4,] -3.5765165  3.8334993
     [5,] -6.6877634  1.8456819
     [6,] -2.5722087  2.3809718
     [7,] -3.4285891  3.2607346
     [8,] -3.1362391  3.1469105
     [9,] -4.0811150  2.8277703
    [10,] -2.1541510  1.2773270
    [11,] -0.7306305  2.0665179
    [12,] -2.6912870  2.3073727
    [13,] -4.0246197  3.3575915
    [14,] -2.2270764  2.6415850
    [15,] -2.0946996  2.2658620
    [16,] -3.6586305  1.3919576
    [17,] -3.0903059  4.1928563
    [18,] -2.4031645  2.1539896
    [19,] -3.7726200  4.7329098
    [20,] -4.7133299  1.6395922
    [21,] -2.8452992  3.1583715
    [22,] -1.9584246  3.0684850
    [23,] -4.0043608  2.2608985
    [24,] -3.4036816  3.5639597
    [25,] -4.2774264  3.3286696
    [26,] -3.2507892  1.9492290
    [27,] -1.9800658  2.3170177
    [28,] -3.3270446  3.0469174
    [29,] -3.0129710  3.4366024
    [30,] -3.7798522  1.5938694
    [31,]  1.5938694 -3.7798522
    [32,]  3.4366024 -3.0129710
    [33,]  3.0469174 -3.3270446
    [34,]  2.3170177 -1.9800658
    [35,]  1.9492290 -3.2507892
    [36,]  3.3286696 -4.2774264
    [37,]  3.5639597 -3.4036816
    [38,]  2.2608985 -4.0043608
    [39,]  3.0684850 -1.9584246
    [40,]  3.1583715 -2.8452992
    [41,]  1.6395922 -4.7133299
    [42,]  4.7329098 -3.7726200
    [43,]  2.1539896 -2.4031645
    [44,]  4.1928563 -3.0903059
    [45,]  1.3919576 -3.6586305
    [46,]  2.2658620 -2.0946996
    [47,]  2.6415850 -2.2270764
    [48,]  3.3575915 -4.0246197
    [49,]  2.3073727 -2.6912870
    [50,]  2.0665179 -0.7306305
    [51,]  1.2773270 -2.1541510
    [52,]  2.8277703 -4.0811150
    [53,]  3.1469105 -3.1362391
    [54,]  3.2607346 -3.4285891
    [55,]  2.3809718 -2.5722087
    [56,]  1.8456819 -6.6877634
    [57,]  3.8334993 -3.5765165
    [58,]  2.5234036 -3.1846866
    [59,]  3.8756110 -2.9242000
    [60,]  3.4072834 -3.7075193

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
    1  2.761782 -3.223309
    2 -3.223309  2.761782

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 54.44123 54.44123
     (between_SS / total_SS =  90.8 %)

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

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1  2.761782 -3.223309
    2 -3.223309  2.761782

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
