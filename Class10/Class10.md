# Class 9: Candy Mini-Project
Leslie Lozada TSN: 200321990

## Background

FiveThirtyEight, sometimes rendered as just 538, is an American website
that focuses mostly on opinion poll analysis, politics, economics, and
sports blogging. They recently ran a rather large poll to determine
which candy their readers like best.

## Importing Candy Data

Let’s get the data from the FiveThirtyEight GitHub repo.

``` r
candy_file <- "candy-data.csv"

candy = read.csv(candy_file, row.names=1)
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

### What is in the dataset?

The dataset includes all sorts of information about different kinds of
candy. We will take a whirlwind tour of this dataset and in the process
answer the questions.

> Q1. How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

### What’s your favorite candy?

One of the most interesting variables in the dataset is `winpercent`. We
can find the `winpercent` value for Twix by using its name to access the
corresponding row of the dataset.

``` r
candy["Twix", ]$winpercent
```

    [1] 81.64291

An alternate way to do this is with the help of the `dplyr` package that
we have seen previously:

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

         winpercent
    Twix   81.64291

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
candy["Almond Joy", ]$winpercent
```

    [1] 50.34755

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

**Side-note: the skimr::skim() function**

There is a useful `skim()` function in the **skimr** package that can
help give you a quick overview of a given dataset. Let’s install this
package and try it on our candy data.

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

Yes, winpercent. It is on a 0-100 scale, while the other columns are on
a 0-1 scale.

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

A zero means the candy does not have chocolate. A one means the candy
does have chocolate.

## Exploratory Analysis

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent)
```

![](Class10_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
library(ggplot2)
```

``` r
ggplot(candy) + 
  aes(winpercent) +
  geom_histogram(fill="green") + 
  theme_minimal()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class10_files/figure-commonmark/unnamed-chunk-12-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

Not quite. It is slightly right skewed with a longer tail toward higher
win percentages.

> Q10. Is the center of the distribution above or below 50%?

``` r
mean(candy$winpercent)
```

    [1] 50.31676

``` r
median(candy$winpercent)
```

    [1] 47.82975

The center is slightly below 50 % with a median of 47.83 % and mean
slightly above 50 % at 50.32 %.

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
chocolate <- candy$winpercent[candy$chocolate == 1]
fruity <- candy$winpercent[candy$fruity == 1]

mean(chocolate)
```

    [1] 60.92153

``` r
mean(fruity)
```

    [1] 44.11974

Chocolate candy ranks higher on average at approximately 60.92%,
compared with 44.12% for fruit candy.

> Q12. Is this difference statistically significant?

``` r
choc.inds <- candy$chocolate ==1 
choc.win <- candy[choc.inds,]$winpercent

summary(choc.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

``` r
fruit.inds <- candy$fruity ==1 
fruit.win <- candy[fruit.inds,]$winpercent

summary(fruit.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

``` r
t.test(choc.win, fruit.win)
```

        Welch Two Sample t-test

    data:  choc.win and fruit.win
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

The difference is statistically significant because the p-value is
2.871e-08, which is smaller than 0.05.

## Overall Candy Ratings

Let’s use the base R `order()` function together with `head()` to sort
the whole data set by a variable/column of interest.

``` r
head(candy[order(candy$sugarpercent),], n=5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    One dime                   0      0       0              0      0
    One quarter                0      0       0              0      0
    Reese's Miniatures         1      0       0              1      0
    Chiclets                   0      1       0              0      0
    Lemonhead                  0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    One dime                          0    0   0        0        0.011        0.116
    One quarter                       0    0   0        0        0.011        0.511
    Reese's Miniatures                0    0   0        0        0.034        0.279
    Chiclets                          0    0   0        1        0.046        0.325
    Lemonhead                         0    1   0        0        0.046        0.104
                       winpercent
    One dime             32.26109
    One quarter          46.11650
    Reese's Miniatures   81.86626
    Chiclets             24.52499
    Lemonhead            39.14106

> Q13. What are the five least liked candy types in this set?

The five least liked candies are One dime, One quarter, Resse’s
Miniatures, Chiclets, and Lemonheads.

> Q14. What are the top 5 all time favorite candy types out of this set?

``` r
head(candy[order(candy$winpercent, decreasing = TRUE), ], n = 5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

The most liked candies are Reese’s Peanut Butter cup, Reese’s
Miniatures, Twix, Kit Kat, and Snickers.

To examine more of the dataset in this vain we can make a barplot to
visualize the overall rankings.

> Q15. Make a first barplot of candy ranking based on `winpercent`
> values.

``` r
ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col() +
  theme(
    axis.text.y = element_text(hjust = 1, size = 3)
    )
```

![](Class10_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q16. This is quite ugly, use the `reorder()` function to get the bars
> sorted by `winpercent`?

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col() +
  theme(
    axis.text.y = element_text(hjust = 1, size = 3)
    )
```

![](Class10_files/figure-commonmark/unnamed-chunk-22-1.png)

### Time to add some useful color

Let’s setup a color vector (that signifies candy type) that we can then
use for some future plots.

``` r
my_cols=rep("skyblue", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "pink"
my_cols[as.logical(candy$bars)] = "lavender"
my_cols[as.logical(candy$fruity)] = "lightgreen"
```

Now let’s try our barplot with these colors. Note that we use
`fill=my_cols` for `geom_col()`. Experiment to see what happens if you
use `col=mycols`.

``` r
ggplot(candy) + 
  aes(x = winpercent, y = reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("") + 
  theme(
    axis.text.y = element_text(hjust = 1, size = 4)
    )
```

![](Class10_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q17. What is the worst ranked chocolate candy?

``` r
choc <- candy[candy$chocolate == 1, ]
rownames(choc)[which.min(choc$winpercent)]
```

    [1] "Sixlets"

> Q18. What is the best ranked fruity candy?

``` r
fruit <- candy[candy$fruity == 1, ]
rownames(fruit)[which.max(fruit$winpercent)]
```

    [1] "Starburst"

## Taking a look at pricepercent

``` r
library(ggrepel)

# How about a plot of win vs price
ggplot(candy) +
  aes(winpercent, pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](Class10_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q19. Which candy type is the highest ranked in terms of `winpercent`
> for the least money - i.e. offers the most bang for your buck?

Reese’s Miniatures

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
expensive <- head(
  candy[order(candy$pricepercent, decreasing = TRUE), ],
  n = 5
)
```

``` r
# Show their prices and popularity
expensive[, c("pricepercent", "winpercent")]
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

``` r
# the least popular of these five
rownames(expensive)[which.min(expensive$winpercent)]
```

    [1] "Nik L Nip"

The five most expensive candies are Nik L Nip, Nestle Smarties, Ring
pop’s, Hershey’s Krackel, Hershey’s Milk Chocolate. The least popular
candy is Nik L Nip.

## Exploring the correlation structure

``` r
cij <- cor(candy)
```

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
corrplot(cij)
```

![](Class10_files/figure-commonmark/unnamed-chunk-32-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

Chocolate and fruity are strongly negatively correlated.

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

Chocolate, fruity, and bar will likely contribute the most to PC1,
separating chocolate candy bars from fruity candies.

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale = T)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
ggplot(pca$x)+ 
  aes(PC1, PC2, label=rownames(candy))+ 
  geom_point(col=my_cols)+ 
  geom_text_repel(col=my_cols)
```

![](Class10_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
ggplot(pca$rotation)+ 
  aes(PC1, rownames(pca$rotation))+ 
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-35-1.png)

> Q24. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

PC1 picks up fruity, pluribus, and hard in the positive direction, with
fruity having the strongest positive loading. This makes sense because
fruity candies usually come in multiple pieces or are hard. The
correlation matrix demonstrates these relationships.

## Summary

The analyses suggest that chocolate candies, especially bars with
peanuts or almonds, tend to be more popular.

> Q25. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

A “winning” candy appears to be chocolate, often with some sort of nut,
and come in bar form. The visualizations show a higher popularity for
chocolate candies, the correlation matrix showed positive relationships
between these traits and win percentage. PCA emphasizes the separation
between chocolate based and fruity candies.
