Lab 10 - Grading the professor
================
Haley Lam
3/28/2026

Here is a link to the [lab
instructions](https://datascience4psych.github.io/DataScience4Psych/lab10.html).

## Load Packages and Data

``` r
library(tidyverse) 
library(tidymodels)
library(openintro)
```

## Exercise 1

``` r
data(evals)
summary(evals)
```

    ##    course_id        prof_id          score                 rank    
    ##  Min.   :  1.0   Min.   : 1.00   Min.   :2.300   teaching    :102  
    ##  1st Qu.:116.5   1st Qu.:20.00   1st Qu.:3.800   tenure track:108  
    ##  Median :232.0   Median :43.00   Median :4.300   tenured     :253  
    ##  Mean   :232.0   Mean   :45.15   Mean   :4.175                     
    ##  3rd Qu.:347.5   3rd Qu.:70.50   3rd Qu.:4.600                     
    ##  Max.   :463.0   Max.   :94.00   Max.   :5.000                     
    ##         ethnicity      gender           language        age       
    ##  minority    : 64   female:195   english    :435   Min.   :29.00  
    ##  not minority:399   male  :268   non-english: 28   1st Qu.:42.00  
    ##                                                    Median :48.00  
    ##                                                    Mean   :48.37  
    ##                                                    3rd Qu.:57.00  
    ##                                                    Max.   :73.00  
    ##  cls_perc_eval     cls_did_eval     cls_students    cls_level      cls_profs  
    ##  Min.   : 10.42   Min.   :  5.00   Min.   :  8.00   lower:157   multiple:306  
    ##  1st Qu.: 62.70   1st Qu.: 15.00   1st Qu.: 19.00   upper:306   single  :157  
    ##  Median : 76.92   Median : 23.00   Median : 29.00                             
    ##  Mean   : 74.43   Mean   : 36.62   Mean   : 55.18                             
    ##  3rd Qu.: 87.25   3rd Qu.: 40.00   3rd Qu.: 60.00                             
    ##  Max.   :100.00   Max.   :380.00   Max.   :581.00                             
    ##        cls_credits   bty_f1lower     bty_f1upper     bty_f2upper    
    ##  multi credit:436   Min.   :1.000   Min.   :1.000   Min.   : 1.000  
    ##  one credit  : 27   1st Qu.:2.000   1st Qu.:4.000   1st Qu.: 4.000  
    ##                     Median :4.000   Median :5.000   Median : 5.000  
    ##                     Mean   :3.963   Mean   :5.019   Mean   : 5.214  
    ##                     3rd Qu.:5.000   3rd Qu.:7.000   3rd Qu.: 6.000  
    ##                     Max.   :8.000   Max.   :9.000   Max.   :10.000  
    ##   bty_m1lower     bty_m1upper     bty_m2upper       bty_avg     
    ##  Min.   :1.000   Min.   :1.000   Min.   :1.000   Min.   :1.667  
    ##  1st Qu.:2.000   1st Qu.:3.000   1st Qu.:4.000   1st Qu.:3.167  
    ##  Median :3.000   Median :4.000   Median :5.000   Median :4.333  
    ##  Mean   :3.413   Mean   :4.147   Mean   :4.752   Mean   :4.418  
    ##  3rd Qu.:5.000   3rd Qu.:5.000   3rd Qu.:6.000   3rd Qu.:5.500  
    ##  Max.   :7.000   Max.   :9.000   Max.   :9.000   Max.   :8.167  
    ##       pic_outfit        pic_color  
    ##  formal    : 77   black&white: 78  
    ##  not formal:386   color      :385  
    ##                                    
    ##                                    
    ##                                    
    ## 

Based on this simple summary, we can see that average rating are quite
high (Mean = 4) and that it’s slightly left-skewed (mean \< median).

``` r
ggplot(evals, aes(x = score)) +
  geom_histogram(binwidth = 0.2, fill = "steelblue", color = "black") +
  labs(title = "Professor Evaluation Scores",
       x = "Score",
       y = "Count")
```

![](lab-10_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->

The plot confirms the previous two observations.

## Exercise 2

``` r
ggplot(evals, aes(x = bty_avg, y = score)) +
  geom_point() +
  labs(
    title = "Professor Score vs. Beauty Rating",
    x = "Average Beauty Rating",
    y = "Evaluation Score"
  ) +
  theme_minimal()
```

![](lab-10_files/figure-gfm/exercise2_code-1.png)<!-- -->

Based on this scatterplot, I believe there’s a slight positive
correlation. Those who were rated lower had a lower average beauty
rating.

## Exercise 3

``` r
ggplot(evals, aes(x = bty_avg, y = score)) +
  geom_jitter() +
  labs(
    title = "Professor Score vs. Beauty Rating",
    x = "Average Beauty Rating",
    y = "Evaluation Score"
  ) +
  theme_minimal()
```

![](lab-10_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

Wow! Jittering reveals that there are many more datapoints, and that
many are stacked upon each other (i.e., have the same average beauty
rating and evaluation score). Without this, it might be misleading by
showing much less data points that we actually have in the dataset.

## Exercise 4

## Hint

For Exercise 12, the `relevel()` function can be helpful!
