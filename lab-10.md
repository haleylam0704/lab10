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

Linear model with m_bty predicting score by bty_avg

``` r
m_bty <- lm(score ~ bty_avg, data = evals)
summary(m_bty)
```

    ## 
    ## Call:
    ## lm(formula = score ~ bty_avg, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.9246 -0.3690  0.1420  0.3977  0.9309 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  3.88034    0.07614   50.96  < 2e-16 ***
    ## bty_avg      0.06664    0.01629    4.09 5.08e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5348 on 461 degrees of freedom
    ## Multiple R-squared:  0.03502,    Adjusted R-squared:  0.03293 
    ## F-statistic: 16.73 on 1 and 461 DF,  p-value: 5.083e-05

A one point increase in beauty rating increases evaluation by .067
points on evaluation.

## Exercise 5

This plot adds the line of best fit.

``` r
ggplot(evals, aes(x = bty_avg, y = score)) +
  geom_jitter() +
  geom_smooth(method = "lm", color = "orange", se = FALSE) +
  labs(
    title = "Evaluation Score vs. Beauty Rating",
    x = "Average Beauty Rating",
    y = "Score"
  ) +
  theme_minimal()
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](lab-10_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

## Exercise 6

Scores change by 0.067 for each unit increase in beauty point rating.
The intercept (3.88) represents the evaluation score for someone with a
beauty rating of 0. This isn’t too meaningful here, since nobody has a
score of 0. R-squared = 0.035. Beauty ratings explain 3.5% of the
variance in evaluation score. This souds like beauty rating is not a big
deal in its relationship with score, since 96% of variance in score is
unexplained by beauty. The certainty around the line (that we turned
off) would likely be quite close to the line itself, given the large N
in the dataset. But if we look at the scatterplot and the R-squared
(amongst other statstics), this positive slope might not mean much
(while the shading and the line might lead us to believe it is
meaningful).

## Exercise 7 (Part 3 \#1)

The reference group here is females (since male = 1). The coefficient
for the “gendermale” variable shows that males are rated 0.142 rating
points higher than females. Predicted for female = 4.09 (i.e., the
intercept). Predicted for male = 4.151. Take a look at the model output.
What’s the reference level? What do the coefficients tell you about how
evaluation scores differ between male and female professors? Write the
predicted mean evaluation score for each gender.

## Exercise 8

``` r
evals <- evals %>%
  mutate(
    rank_relevel = relevel(as.factor(rank), ref = "tenure track"), 
    tenure_eligible = if_else(rank == "teaching", "no", "yes")
  )

rank_1 <- lm(score ~ rank, data = evals)
rank_2 <- lm(score ~ rank_relevel, data = evals)
rank_3 <- lm(score ~ tenure_eligible, data = evals)

tidy(rank_1)
```

    ## # A tibble: 3 × 5
    ##   term             estimate std.error statistic   p.value
    ##   <chr>               <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)         4.28     0.0537     79.9  1.02e-271
    ## 2 ranktenure track   -0.130    0.0748     -1.73 8.37e-  2
    ## 3 ranktenured        -0.145    0.0636     -2.28 2.28e-  2

``` r
tidy(rank_2)
```

    ## # A tibble: 3 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)            4.15      0.0521    79.7   2.58e-271
    ## 2 rank_relevelteaching   0.130     0.0748     1.73  8.37e-  2
    ## 3 rank_releveltenured   -0.0155    0.0623    -0.249 8.04e-  1

``` r
tidy(rank_3)
```

    ## # A tibble: 2 × 5
    ##   term               estimate std.error statistic   p.value
    ##   <chr>                 <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           4.28     0.0536     79.9  2.72e-272
    ## 2 tenure_eligibleyes   -0.141    0.0607     -2.32 2.10e-  2

## Exercise 9

Model 1 used the rank variable, which we did not define a reference
group for. It defaulted to using “teaching” as the reference group. It
shows that those in tenure track or in tenured positions both get lower
scores than teaching faculty (which makes sense!).

The only difference with model 2 was that the reference group is now
“tenure track” professors. The results show that teaching professors get
higher ratings than tenure track professors (b = 0.130), and that
tenured professors get lower ratings than tenure track professors (b =
-0.0155).

Model 3 was a slightly different question, which asked whether those
eligible for tenure (i.e., those who are tenured and those who are on
the tenure track; or those who aren’t teaching faculty), on average,
differ in their scores from teaching faculty. Results showed that those
eligible for tenure score lower than teaching faculty (b = -0.141).

## Exercise 10

``` r
summary(rank_1)
```

    ## 
    ## Call:
    ## lm(formula = score ~ rank, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.8546 -0.3391  0.1157  0.4305  0.8609 
    ## 
    ## Coefficients:
    ##                  Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)       4.28431    0.05365  79.853   <2e-16 ***
    ## ranktenure track -0.12968    0.07482  -1.733   0.0837 .  
    ## ranktenured      -0.14518    0.06355  -2.284   0.0228 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5419 on 460 degrees of freedom
    ## Multiple R-squared:  0.01163,    Adjusted R-squared:  0.007332 
    ## F-statistic: 2.706 on 2 and 460 DF,  p-value: 0.06786

``` r
summary(rank_3)
```

    ## 
    ## Call:
    ## lm(formula = score ~ tenure_eligible, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.8438 -0.3438  0.1157  0.4360  0.8562 
    ## 
    ## Coefficients:
    ##                    Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)          4.2843     0.0536  79.934   <2e-16 ***
    ## tenure_eligibleyes  -0.1406     0.0607  -2.315    0.021 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5413 on 461 degrees of freedom
    ## Multiple R-squared:  0.0115, Adjusted R-squared:  0.009352 
    ## F-statistic: 5.361 on 1 and 461 DF,  p-value: 0.02103

R-squared values ranged from 0.0115 to 0.01163. This shows that rank
doesn’t explain much (less than 2% of variance in evaluation scores).

## Exercise 11-14 (Part 3)

``` r
model_bty <- lm(score ~ bty_avg, data = evals)

model_bty_gen <- lm(score ~ bty_avg + gender, data = evals)

summary(model_bty)
```

    ## 
    ## Call:
    ## lm(formula = score ~ bty_avg, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.9246 -0.3690  0.1420  0.3977  0.9309 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  3.88034    0.07614   50.96  < 2e-16 ***
    ## bty_avg      0.06664    0.01629    4.09 5.08e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5348 on 461 degrees of freedom
    ## Multiple R-squared:  0.03502,    Adjusted R-squared:  0.03293 
    ## F-statistic: 16.73 on 1 and 461 DF,  p-value: 5.083e-05

``` r
summary(model_bty_gen)
```

    ## 
    ## Call:
    ## lm(formula = score ~ bty_avg + gender, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.8305 -0.3625  0.1055  0.4213  0.9314 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  3.74734    0.08466  44.266  < 2e-16 ***
    ## bty_avg      0.07416    0.01625   4.563 6.48e-06 ***
    ## gendermale   0.17239    0.05022   3.433 0.000652 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5287 on 460 degrees of freedom
    ## Multiple R-squared:  0.05912,    Adjusted R-squared:  0.05503 
    ## F-statistic: 14.45 on 2 and 460 DF,  p-value: 8.177e-07

Strangely, the beauty coefficient increased slightly, from 0.067 to
0.074. For two professors with the same beauty rating, gender still does
shift the predicted score (b = 0.1724). The change in R-squared is
0.024, which is not a lot.

``` r
model_bty_rank <- lm(score ~ bty_avg + rank, data = evals)

summary(model_bty_rank)
```

    ## 
    ## Call:
    ## lm(formula = score ~ bty_avg + rank, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.8713 -0.3642  0.1489  0.4103  0.9525 
    ## 
    ## Coefficients:
    ##                  Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)       3.98155    0.09078  43.860  < 2e-16 ***
    ## bty_avg           0.06783    0.01655   4.098 4.92e-05 ***
    ## ranktenure track -0.16070    0.07395  -2.173   0.0303 *  
    ## ranktenured      -0.12623    0.06266  -2.014   0.0445 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5328 on 459 degrees of freedom
    ## Multiple R-squared:  0.04652,    Adjusted R-squared:  0.04029 
    ## F-statistic: 7.465 on 3 and 459 DF,  p-value: 6.88e-05

Given that two people have the same beauty score, a tenured professor is
predicted to score 0.13 points lower than a teaching faculty.

As an aside, I was interested to see whether there was an interaction
between beauty and gender (i.e., does the benefit from beauty differ by
gender?)

``` r
ggplot(evals, aes(x = bty_avg, y = score, color = gender)) +
  geom_jitter() +
  geom_smooth(method = "lm", se = FALSE) +
  labs(
    title = "Interaction of Beauty and Gender on Evaluation Scores",
    x = "Average Beauty Rating",
    y = "Evaluation Score",
    color = "Gender"
  ) +
  theme_minimal()
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](lab-10_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

Interesting and unexpected! The ‘beauty bonus’ seems to matter more for
males professors more than female professors?

## Exercise 15-16 (Part 5)

Although I think that theoretically, all variables can be associated
with score, I’ll pick \# of profs.

``` r
model_worst <- lm(score ~ cls_profs, data = evals)

summary(model_worst)
```

    ## 
    ## Call:
    ## lm(formula = score ~ cls_profs, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.8554 -0.3846  0.1154  0.4154  0.8446 
    ## 
    ## Coefficients:
    ##                 Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)      4.18464    0.03111 134.493   <2e-16 ***
    ## cls_profssingle -0.02923    0.05343  -0.547    0.585    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5443 on 461 degrees of freedom
    ## Multiple R-squared:  0.0006486,  Adjusted R-squared:  -0.001519 
    ## F-statistic: 0.2992 on 1 and 461 DF,  p-value: 0.5847

## Exercise 17-18

We should not include the cls_did_eval variable, because it would create
multicollinearity issues with variables like cls_perc_eval and
cls_students (cls_perc_eval is redundant with both those variables).

``` r
model_full <- lm(score ~ rank + ethnicity + gender + language + age + 
             cls_perc_eval + cls_students + cls_level + 
             cls_profs + cls_credits + bty_avg, data = evals)

summary(model_full)
```

    ## 
    ## Call:
    ## lm(formula = score ~ rank + ethnicity + gender + language + age + 
    ##     cls_perc_eval + cls_students + cls_level + cls_profs + cls_credits + 
    ##     bty_avg, data = evals)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -1.84482 -0.31367  0.08559  0.35732  1.10105 
    ## 
    ## Coefficients:
    ##                         Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)            3.5305036  0.2408200  14.660  < 2e-16 ***
    ## ranktenure track      -0.1070121  0.0820250  -1.305 0.192687    
    ## ranktenured           -0.0450371  0.0652185  -0.691 0.490199    
    ## ethnicitynot minority  0.1869649  0.0775329   2.411 0.016290 *  
    ## gendermale             0.1786166  0.0515346   3.466 0.000579 ***
    ## languagenon-english   -0.1268254  0.1080358  -1.174 0.241048    
    ## age                   -0.0066498  0.0030830  -2.157 0.031542 *  
    ## cls_perc_eval          0.0056996  0.0015514   3.674 0.000268 ***
    ## cls_students           0.0004455  0.0003585   1.243 0.214596    
    ## cls_levelupper         0.0187105  0.0555833   0.337 0.736560    
    ## cls_profssingle       -0.0085751  0.0513527  -0.167 0.867458    
    ## cls_creditsone credit  0.5087427  0.1170130   4.348  1.7e-05 ***
    ## bty_avg                0.0612651  0.0166755   3.674 0.000268 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.504 on 450 degrees of freedom
    ## Multiple R-squared:  0.1635, Adjusted R-squared:  0.1412 
    ## F-statistic: 7.331 on 12 and 450 DF,  p-value: 2.406e-12

## Exercise 19-20

The adjusted R-squared for the full model = .1412. I went all the way
until R-squared decreased. Removing the language variable (although
non-significant) decreased the adjusted R-squared. This is the final
model:

``` r
model_final <- lm(score ~ ethnicity + gender + language + age + 
              cls_perc_eval + cls_credits + bty_avg, data = evals)
summary(model_final)
```

    ## 
    ## Call:
    ## lm(formula = score ~ ethnicity + gender + language + age + cls_perc_eval + 
    ##     cls_credits + bty_avg, data = evals)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.9067 -0.3103  0.0849  0.3712  1.0611 
    ## 
    ## Coefficients:
    ##                        Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)            3.446967   0.203191  16.964  < 2e-16 ***
    ## ethnicitynot minority  0.204710   0.074710   2.740 0.006384 ** 
    ## gendermale             0.184780   0.049889   3.704 0.000238 ***
    ## languagenon-english   -0.161463   0.103213  -1.564 0.118427    
    ## age                   -0.005008   0.002606  -1.922 0.055289 .  
    ## cls_perc_eval          0.005094   0.001438   3.543 0.000436 ***
    ## cls_creditsone credit  0.515065   0.104860   4.912 1.26e-06 ***
    ## bty_avg                0.064996   0.016327   3.981 7.99e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.503 on 455 degrees of freedom
    ## Multiple R-squared:  0.1576, Adjusted R-squared:  0.1446 
    ## F-statistic: 12.16 on 7 and 455 DF,  p-value: 2.879e-14

A one-unit increase in percentage who filled out the evaluation is
associated with a 0.005 increase in score for the professor. A
one-credit course is associated with a 0.52 score above a non-one-credit
(3-credit?) course.

## Exercise 21-22

Based on the model, a ‘perfect’ professor at UT Austin would look
something like: 1) not a minority 2) male 3) young 4) attractive
professor.

It would be overgeneralizing if we were to conclude this about all
professors. We’d have to know the sample of UT Austin students, who
might look for very different things compared to students elsewhere. A
UT Austin school system might also have different ways of sending out or
requiring or encouraging evaluations than other universities, which
might also affect the scores that students give. Also, there may be
unmeasured confounders that truly ‘cause’ differences in evaluation
scores, if our goal is to find such causes.
