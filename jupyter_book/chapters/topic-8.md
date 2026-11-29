---
title: "Topic 8 Survival Analysis"
authors:
  - Liam Dougherty
date: 2025-12-01
---

*Edited by Rob Treharne on 29 November 2026.*

## Files for this Week

This chapter uses the `lung` and `colon` datasets that come with the **survival** package, so you do not need to download anything to run the code.

If you would like to look at the data outside R, you can download copies:

- <a href="/data/topic-8-survival-analysis/lung.csv?download=1">Lung cancer data (lung.csv)</a>
- <a href="/data/topic-8-survival-analysis/colon.csv?download=1">Colon cancer data (colon.csv)</a>

## Introduction

Watch the introductory video before working through the workshop material.

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; margin-bottom: 2rem;">
  <iframe src="https://liverpool.cloud.panopto.eu/Panopto/Pages/Embed.aspx?id=bd93a4e7-b41e-4fb7-be53-b5110102cf88&amp;autoplay=false&amp;offerviewer=true&amp;showtitle=true&amp;showbrand=true&amp;captions=true&amp;interactivity=all" style="border: 1px solid #464646; position: absolute; top: 0; left: 0; width: 100%; height: 100%; box-sizing: border-box;" allowfullscreen allow="autoplay" aria-label="Panopto Embedded Video Player" aria-description="Introduction to survival analysis"></iframe>
</div>

## Time-to-event data

In this chapter we will look at a special type of data called *time-to-event* data. Here, each data point represents the time from the start of the study period until some event of interest was observed, usually from a longitudinal study where samples or subjects are observed regularly over time. This type of data is common in clinical studies, where patients are assessed regularly (e.g. once a week) until some event is observed (e.g. death, onset of disease, relapse).

There are two common features that make this type of data unusual:

1. The rate at which the event occurs is often not constant. For example, the risk of death after heart surgery is highest immediately post-op, decreases as the patient recovers, then rises slowly again as the patient ages. So important features of the response may not be captured in a single metric like a mean or median.
2. The event might not be observed in all samples or subjects during the observation period. This is very common in clinical studies, where the study period might end without all patients dying. It could also happen because the sample or subject drops out of the study for reasons other than death, or is otherwise lost to follow-up. These data are said to be **censored**. We know the event had not happened by the time we last saw the subject, so that time is an underestimate of the true time to the event.

Instead, we can analyse this type of data using **survival analysis**. Survival analysis uses two related ideas:

- The **survival function** estimates the probability that the event of interest has not yet occurred (e.g. a patient is still alive) at each time point.
- The **hazard** is the rate at which the event happens at a particular moment, among those who have not yet experienced it. It can change over time.

## Survival analysis in R

The core survival analysis functions are in the **survival** package. This package comes bundled with your basic R installation, so you probably don't need to install it. But you will need to load it, like any other package, when you want to use it. We also want to load the **survminer** package, which provides much nicer Kaplan-Meier plots out of the box than base graphics. Make sure both packages are installed before you load them.

```r
#install.packages("survminer") # Only needed if you haven't already installed it
library(survminer)
library(survival)
```

The core functions in the survival package are not very intuitive. Before you can make a survival curve, you need to create a "survival object" using `Surv()`. You then use the `survfit()` function to create a survival curve which you can plot, or another function to perform statistical tests using the `Surv()` object.

We are going to use the built-in lung cancer dataset that ships with the survival package. You can get more information about the dataset by running `?lung`, then clicking on the `lung {survival}` link in RStudio. The help tells us there are 10 variables in this data:

```r
?lung
```

| Variable | Description |
|---|---|
| `inst` | Institution code |
| `time` | Survival time in days |
| `status` | Censoring status: 1 = censored, 2 = dead |
| `age` | Age in years |
| `sex` | Male = 1, Female = 2 |
| `ph.ecog` | ECOG performance score as rated by the physician. 0 = asymptomatic, 1 = symptomatic but completely ambulatory, 2 = in bed less than 50% of the day, 3 = in bed more than 50% of the day but not bedbound, 4 = bedbound |
| `ph.karno` | Karnofsky performance score (bad = 0, good = 100) rated by physician |
| `pat.karno` | Karnofsky performance score as rated by patient |
| `meal.cal` | Calories consumed at meals |
| `wt.loss` | Weight loss in last six months (pounds) |

You can access the data just by running `lung`, as if you had read in a dataset and called it `lung`. You can operate on it just like any other data frame.

```r
head(lung)
```

:::{dropdown} Show expected output
    ##   inst time status age sex ph.ecog ph.karno pat.karno meal.cal wt.loss
    ## 1    3  306      2  74   1       1       90       100     1175      NA
    ## 2    3  455      2  68   1       0       90        90     1225      15
    ## 3    3 1010      1  56   1       0       90        90       NA      15
    ## 4    5  210      2  57   1       1       90        60     1150      11
    ## 5    1  883      2  60   1       0      100        90       NA       0
    ## 6   12 1022      1  74   1       1       50        80      513       0
:::

We are interested in three columns: `time`, `status` and `sex`. The `status` column contains the censoring status of each observation, and is required to create a survival object and to do any survival analyses. Importantly, the `Surv()` function will accept any of:

- `TRUE`/`FALSE`, where `TRUE` is an event and `FALSE` is censored
- 1/0, where 1 is an event and 0 is censored
- 2/1, where 2 is an event and 1 is censored

In this case we have the last option, which is the least common. Typically you will see 1 = event, 0 = censored.

## The survival function

First we create a survival object using the `Surv()` function.

```r
s <- Surv(lung$time, lung$status)
```

Here, the first argument specifies which column has the time-to-event data, and the second specifies which column has the censoring status. `Surv()` will automatically check whether you are using 0/1 or 1/2 to represent censored and dead.

If we display the new object:

```r
s
```

:::{dropdown} Show expected output
    ##   [1]  306   455  1010+  210   883  1022+  310   361   218   166   170   654
    ##  [13]  728    71   567   144   613   707    61    88   301    81   624   371
    ##  [25]  394   520   574   118   390    12   473    26   533   107    53   122
    ##  [37]  814   965+   93   731   460   153   433   145   583    95   303   519
    ##  [49]  643   765   735   189    53   246   689    65     5   132   687   345
    ##  [61]  444   223   175    60   163    65   208   821+  428   230   840+  305
    ##  [73]   11   132   226   426   705   363    11   176   791    95   196+  167
    ##  [85]  806+  284   641   147   740+  163   655   239    88   245   588+   30
    ##  [97]  179   310   477   166   559+  450   364   107   177   156   529+   11
    ## [109]  429   351    15   181   283   201   524    13   212   524   288   363
    ## [121]  442   199   550    54   558   207    92    60   551+  543+  293   202
    ## [133]  353   511+  267   511+  371   387   457   337   201   404+  222    62
    ## [145]  458+  356+  353   163    31   340   229   444+  315+  182   156   329
    ## [157]  364+  291   179   376+  384+  268   292+  142   413+  266+  194   320
    ## [169]  181   285   301+  348   197   382+  303+  296+  180   186   145   269+
    ## [181]  300+  284+  350   272+  292+  332+  285   259+  110   286   270    81
    ## [193]  131   225+  269   225+  243+  279+  276+  135    79    59   240+  202+
    ## [205]  235+  105   224+  239   237+  173+  252+  221+  185+   92+   13   222+
    ## [217]  192+  183   211+  175+  197+  203+  116   188+  191+  105+  174+  177+
:::

We can see that the object is a special type of vector that tells you both how long each subject was tracked for, and whether the event occurred or the observation was censored (shown by the `+`).

Now let's fit a survival curve with the `survfit()` function. Here we create a simple curve that doesn't consider any different groupings, so we specify just an intercept (`~1`) in the formula that `survfit()` expects.

We can run `Surv()` separately, as we just did. From here on, though, we will nest the `Surv()` call within the `survfit()` call to save a line of code, and use the `data =` argument to specify which data we are using.

```r
sfit <- survfit(Surv(time, status) ~ 1, data = lung)
sfit
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ 1, data = lung)
    ##
    ##        n events median 0.95LCL 0.95UCL
    ## [1,] 228    165    310     285     363
:::

Calling the new object gives a very brief summary: the number of subjects, the number of events, and the median survival time across the whole sample, with its 95% confidence interval.

It is more useful to run `summary()` on the object. This shows a **life table**:

```r
summary(sfit)
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ 1, data = lung)
    ##
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##     5    228       1   0.9956 0.00438       0.9871        1.000
    ##    11    227       3   0.9825 0.00869       0.9656        1.000
    ##    12    224       1   0.9781 0.00970       0.9592        0.997
    ##    13    223       2   0.9693 0.01142       0.9472        0.992
    ##    15    221       1   0.9649 0.01219       0.9413        0.989
    ##    26    220       1   0.9605 0.01290       0.9356        0.986
    ##    30    219       1   0.9561 0.01356       0.9299        0.983
    ##    31    218       1   0.9518 0.01419       0.9243        0.980
    ##    53    217       2   0.9430 0.01536       0.9134        0.974
    ##    54    215       1   0.9386 0.01590       0.9079        0.970
    ##    59    214       1   0.9342 0.01642       0.9026        0.967
    ##    60    213       2   0.9254 0.01740       0.8920        0.960
    ##    61    211       1   0.9211 0.01786       0.8867        0.957
    ##    62    210       1   0.9167 0.01830       0.8815        0.953
    ##    65    209       2   0.9079 0.01915       0.8711        0.946
    ##    71    207       1   0.9035 0.01955       0.8660        0.943
    ##    79    206       1   0.8991 0.01995       0.8609        0.939
    ##    81    205       2   0.8904 0.02069       0.8507        0.932
    ##    88    203       2   0.8816 0.02140       0.8406        0.925
    ##    92    201       1   0.8772 0.02174       0.8356        0.921
    ##    93    199       1   0.8728 0.02207       0.8306        0.917
    ##    95    198       2   0.8640 0.02271       0.8206        0.910
    ##   105    196       1   0.8596 0.02302       0.8156        0.906
    ##   107    194       2   0.8507 0.02362       0.8056        0.898
    ##   110    192       1   0.8463 0.02391       0.8007        0.894
    ##   116    191       1   0.8418 0.02419       0.7957        0.891
    ##   118    190       1   0.8374 0.02446       0.7908        0.887
    ##   122    189       1   0.8330 0.02473       0.7859        0.883
    ##   131    188       1   0.8285 0.02500       0.7810        0.879
    ##   132    187       2   0.8197 0.02550       0.7712        0.871
    ##   135    185       1   0.8153 0.02575       0.7663        0.867
    ##   142    184       1   0.8108 0.02598       0.7615        0.863
    ##   144    183       1   0.8064 0.02622       0.7566        0.859
    ##   145    182       2   0.7975 0.02667       0.7469        0.852
    ##   147    180       1   0.7931 0.02688       0.7421        0.848
    ##   153    179       1   0.7887 0.02710       0.7373        0.844
    ##   156    178       2   0.7798 0.02751       0.7277        0.836
    ##   163    176       3   0.7665 0.02809       0.7134        0.824
    ##   166    173       2   0.7577 0.02845       0.7039        0.816
    ##   167    171       1   0.7532 0.02863       0.6991        0.811
    ##   170    170       1   0.7488 0.02880       0.6944        0.807
    ##   175    167       1   0.7443 0.02898       0.6896        0.803
    ##   176    165       1   0.7398 0.02915       0.6848        0.799
    ##   177    164       1   0.7353 0.02932       0.6800        0.795
    ##   179    162       2   0.7262 0.02965       0.6704        0.787
    ##   180    160       1   0.7217 0.02981       0.6655        0.783
    ##   181    159       2   0.7126 0.03012       0.6559        0.774
    ##   182    157       1   0.7081 0.03027       0.6511        0.770
    ##   183    156       1   0.7035 0.03041       0.6464        0.766
    ##   186    154       1   0.6989 0.03056       0.6416        0.761
    ##   189    152       1   0.6943 0.03070       0.6367        0.757
    ##   194    149       1   0.6897 0.03085       0.6318        0.753
    ##   197    147       1   0.6850 0.03099       0.6269        0.749
    ##   199    145       1   0.6803 0.03113       0.6219        0.744
    ##   201    144       2   0.6708 0.03141       0.6120        0.735
    ##   202    142       1   0.6661 0.03154       0.6071        0.731
    ##   207    139       1   0.6613 0.03168       0.6020        0.726
    ##   208    138       1   0.6565 0.03181       0.5970        0.722
    ##   210    137       1   0.6517 0.03194       0.5920        0.717
    ##   212    135       1   0.6469 0.03206       0.5870        0.713
    ##   218    134       1   0.6421 0.03218       0.5820        0.708
    ##   222    132       1   0.6372 0.03231       0.5769        0.704
    ##   223    130       1   0.6323 0.03243       0.5718        0.699
    ##   226    126       1   0.6273 0.03256       0.5666        0.694
    ##   229    125       1   0.6223 0.03268       0.5614        0.690
    ##   230    124       1   0.6172 0.03280       0.5562        0.685
    ##   239    121       2   0.6070 0.03304       0.5456        0.675
    ##   245    117       1   0.6019 0.03316       0.5402        0.670
    ##   246    116       1   0.5967 0.03328       0.5349        0.666
    ##   267    112       1   0.5913 0.03341       0.5294        0.661
    ##   268    111       1   0.5860 0.03353       0.5239        0.656
    ##   269    110       1   0.5807 0.03364       0.5184        0.651
    ##   270    108       1   0.5753 0.03376       0.5128        0.645
    ##   283    104       1   0.5698 0.03388       0.5071        0.640
    ##   284    103       1   0.5642 0.03400       0.5014        0.635
    ##   285    101       2   0.5531 0.03424       0.4899        0.624
    ##   286     99       1   0.5475 0.03434       0.4841        0.619
    ##   288     98       1   0.5419 0.03444       0.4784        0.614
    ##   291     97       1   0.5363 0.03454       0.4727        0.608
    ##   293     94       1   0.5306 0.03464       0.4669        0.603
    ##   301     91       1   0.5248 0.03475       0.4609        0.597
    ##   303     89       1   0.5189 0.03485       0.4549        0.592
    ##   305     87       1   0.5129 0.03496       0.4488        0.586
    ##   306     86       1   0.5070 0.03506       0.4427        0.581
    ##   310     85       2   0.4950 0.03523       0.4306        0.569
    ##   320     82       1   0.4890 0.03532       0.4244        0.563
    ##   329     81       1   0.4830 0.03539       0.4183        0.558
    ##   337     79       1   0.4768 0.03547       0.4121        0.552
    ##   340     78       1   0.4707 0.03554       0.4060        0.546
    ##   345     77       1   0.4646 0.03560       0.3998        0.540
    ##   348     76       1   0.4585 0.03565       0.3937        0.534
    ##   350     75       1   0.4524 0.03569       0.3876        0.528
    ##   351     74       1   0.4463 0.03573       0.3815        0.522
    ##   353     73       2   0.4340 0.03578       0.3693        0.510
    ##   361     70       1   0.4278 0.03581       0.3631        0.504
    ##   363     69       2   0.4154 0.03583       0.3508        0.492
    ##   364     67       1   0.4092 0.03582       0.3447        0.486
    ##   371     65       2   0.3966 0.03581       0.3323        0.473
    ##   387     60       1   0.3900 0.03582       0.3258        0.467
    ##   390     59       1   0.3834 0.03582       0.3193        0.460
    ##   394     58       1   0.3768 0.03580       0.3128        0.454
    ##   426     55       1   0.3700 0.03580       0.3060        0.447
    ##   428     54       1   0.3631 0.03579       0.2993        0.440
    ##   429     53       1   0.3563 0.03576       0.2926        0.434
    ##   433     52       1   0.3494 0.03573       0.2860        0.427
    ##   442     51       1   0.3426 0.03568       0.2793        0.420
    ##   444     50       1   0.3357 0.03561       0.2727        0.413
    ##   450     48       1   0.3287 0.03555       0.2659        0.406
    ##   455     47       1   0.3217 0.03548       0.2592        0.399
    ##   457     46       1   0.3147 0.03539       0.2525        0.392
    ##   460     44       1   0.3076 0.03530       0.2456        0.385
    ##   473     43       1   0.3004 0.03520       0.2388        0.378
    ##   477     42       1   0.2933 0.03508       0.2320        0.371
    ##   519     39       1   0.2857 0.03498       0.2248        0.363
    ##   520     38       1   0.2782 0.03485       0.2177        0.356
    ##   524     37       2   0.2632 0.03455       0.2035        0.340
    ##   533     34       1   0.2554 0.03439       0.1962        0.333
    ##   550     32       1   0.2475 0.03423       0.1887        0.325
    ##   558     30       1   0.2392 0.03407       0.1810        0.316
    ##   567     28       1   0.2307 0.03391       0.1729        0.308
    ##   574     27       1   0.2221 0.03371       0.1650        0.299
    ##   583     26       1   0.2136 0.03348       0.1571        0.290
    ##   613     24       1   0.2047 0.03325       0.1489        0.281
    ##   624     23       1   0.1958 0.03297       0.1407        0.272
    ##   641     22       1   0.1869 0.03265       0.1327        0.263
    ##   643     21       1   0.1780 0.03229       0.1247        0.254
    ##   654     20       1   0.1691 0.03188       0.1169        0.245
    ##   655     19       1   0.1602 0.03142       0.1091        0.235
    ##   687     18       1   0.1513 0.03090       0.1014        0.226
    ##   689     17       1   0.1424 0.03034       0.0938        0.216
    ##   705     16       1   0.1335 0.02972       0.0863        0.207
    ##   707     15       1   0.1246 0.02904       0.0789        0.197
    ##   728     14       1   0.1157 0.02830       0.0716        0.187
    ##   731     13       1   0.1068 0.02749       0.0645        0.177
    ##   735     12       1   0.0979 0.02660       0.0575        0.167
    ##   765     10       1   0.0881 0.02568       0.0498        0.156
    ##   791      9       1   0.0783 0.02462       0.0423        0.145
    ##   814      7       1   0.0671 0.02351       0.0338        0.133
    ##   883      4       1   0.0503 0.02285       0.0207        0.123
:::

It is worth trying to understand this table. By default there is one row for each time at which at least one event happened:

- `time` is the time of the event.
- `n.event` is the number of events at that time (e.g. several patients might die on the same day).
- `n.risk` is the number of subjects still at risk just before that time. It goes down as subjects experience the event *or* are censored.
- `survival` is the estimated probability of surviving beyond that time.

Censored observations do not get their own rows, but you can see their effect when `n.risk` falls by more than the number of events in the row above.

One question we may want to ask is: what is the survival probability at a specific time point? You can estimate this roughly by reading the value in the `survival` column for the last row at or before the time you want. Or you can give the time directly using the `times` argument. For example, to estimate survival after one year:

```r
summary(survfit(Surv(time, status) ~ 1, data = lung), times = 365)
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ 1, data = lung)
    ##
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##   365     65     121    0.409  0.0358        0.345        0.486
:::

This tells us that the estimated probability of surviving beyond 365 days is 40.9% (95% confidence interval 34.5% to 48.6%).

Alternatively, you can specify the times that you want the life table to display, using a sequence of numbers made with the `seq()` function. You give the minimum, the maximum and the size of the increments. First, check the range of times in the dataset:

```r
range(lung$time)
```

:::{dropdown} Show expected output
    ## [1]    5 1022
:::

Then use `seq()` to display the survival probability at regular intervals. In general this is a much nicer way to view the life table.

```r
summary(sfit, times = seq(0, 1100, 100))
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ 1, data = lung)
    ##
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##     0    228       0   1.0000  0.0000       1.0000        1.000
    ##   100    196      31   0.8640  0.0227       0.8206        0.910
    ##   200    144      41   0.6803  0.0311       0.6219        0.744
    ##   300     92      29   0.5306  0.0346       0.4669        0.603
    ##   400     57      25   0.3768  0.0358       0.3128        0.454
    ##   500     41      12   0.2933  0.0351       0.2320        0.371
    ##   600     24      10   0.2136  0.0335       0.1571        0.290
    ##   700     16       8   0.1424  0.0303       0.0938        0.216
    ##   800      8       7   0.0783  0.0246       0.0423        0.145
    ##   900      3       2   0.0503  0.0228       0.0207        0.123
    ##  1000      2       0   0.0503  0.0228       0.0207        0.123
:::

When you use `times`, `n.event` counts all the events since the previous time shown.

## Kaplan-Meier plots

Now that we have fitted a survival curve to the data, it is easy to visualise it with a **Kaplan-Meier plot**. Instead of using `summary()`, use `plot()`.

```r
sfit <- survfit(Surv(time, status) ~ 1, data = lung)
plot(sfit)
```

<img src="assets/topic-8/km-base.png" width="672" alt="Base R Kaplan-Meier curve for the lung data with dashed 95% confidence limits" />

The plot shows time on the x axis and the estimated survival probability on the y axis. The solid line is the Kaplan-Meier estimate of the survival function. This is a **step function**: the curve is horizontal over periods where no event occurs, then drops vertically at each time an event occurs. If several events occur at the same time, the curve drops by a larger amount. Censoring does not make the curve drop, although it reduces the number at risk and so affects the size of later steps. The dashed lines show the upper and lower 95% confidence limits for the survival probability.

There are lots of ways to modify the plot produced by base R's `plot()` function (see `?plot.survfit`). We are not going into more detail here, because the **survminer** package provides a function called `ggsurvplot()` that makes it much easier to produce publication-ready survival plots. If you are familiar with `ggplot2` syntax, it is also easy to modify.

```r
library(survminer)
ggsurvplot(sfit)
```

<img src="assets/topic-8/km-ggsurvplot.png" width="672" alt="Kaplan-Meier curve for the lung data drawn with ggsurvplot, with a shaded confidence interval" />

This plot is more informative by default. It adds clearer axis labels and a legend, shades the 95% confidence interval, marks censored observations with a `+`, and colour codes different groups when there are any. You can easily add a table underneath showing the number of subjects still at risk at different times:

```r
ggsurvplot(sfit,
           risk.table = TRUE, # Add risk table
           risk.table.col = "strata", # Change risk table color by groups
           xlab = "Time (days)",
           ylab = "Proportion surviving",
           legend = "none",
           ggtheme = theme_classic())
```

<img src="assets/topic-8/km-risk-table.png" width="672" alt="Kaplan-Meier curve for the lung data with a table of the number at risk underneath" />

## Comparing two curves

So far we have looked at how to make the survival function itself. An important use of survival analysis is to test whether two or more groups differ in their survival. The `lung` data contain observations for men and women, so one question we can ask is: does survival differ between the sexes?

Sex is coded in the data as Male = 1 and Female = 2. This is hard to remember, so first let's rename the categories. A quick way to do this is with the **dplyr** package:

```r
# install.packages("dplyr") # Install the package if needed
library(dplyr)

lung <- lung # Make a copy of the lung data set as a new object
lung$sex <- factor(lung$sex) # Make sex a factor
lung$sex <- recode_factor(lung$sex, "1" = "Male", "2" = "Female") # Rename categories
```

We can then compare survival between the sexes by replacing the intercept (`~1`) with `sex` as a categorical factor. `survfit()` will now estimate two survival functions, one for males and one for females.

```r
sfit_sex <- survfit(Surv(time, status) ~ sex, data = lung)
sfit_sex
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ sex, data = lung)
    ##
    ##              n events median 0.95LCL 0.95UCL
    ## sex=Male   138    112    270     212     310
    ## sex=Female  90     53    426     348     550
:::

We can also produce a life table separately for males and females:

```r
summary(sfit_sex, times = seq(0, 1000, 100))
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ sex, data = lung)
    ##
    ##                 sex=Male
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##     0    138       0   1.0000  0.0000       1.0000        1.000
    ##   100    114      24   0.8261  0.0323       0.7652        0.892
    ##   200     78      30   0.6073  0.0417       0.5309        0.695
    ##   300     49      20   0.4411  0.0439       0.3629        0.536
    ##   400     31      15   0.2977  0.0425       0.2250        0.394
    ##   500     20       7   0.2232  0.0402       0.1569        0.318
    ##   600     13       7   0.1451  0.0353       0.0900        0.234
    ##   700      8       5   0.0893  0.0293       0.0470        0.170
    ##   800      6       2   0.0670  0.0259       0.0314        0.143
    ##   900      2       2   0.0357  0.0216       0.0109        0.117
    ##  1000      2       0   0.0357  0.0216       0.0109        0.117
    ##
    ##                 sex=Female
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##     0     90       0   1.0000  0.0000       1.0000        1.000
    ##   100     82       7   0.9221  0.0283       0.8683        0.979
    ##   200     66      11   0.7946  0.0432       0.7142        0.884
    ##   300     43       9   0.6742  0.0523       0.5791        0.785
    ##   400     26      10   0.5089  0.0603       0.4035        0.642
    ##   500     21       5   0.4110  0.0626       0.3050        0.554
    ##   600     11       3   0.3433  0.0634       0.2390        0.493
    ##   700      8       3   0.2496  0.0652       0.1496        0.417
    ##   800      2       5   0.0832  0.0499       0.0257        0.270
    ##   900      1       0   0.0832  0.0499       0.0257        0.270
:::

From these tables we can see that males tend to have worse survival than females. For example, the estimated probability of surviving beyond 500 days is about half as high for males (0.22) as for females (0.41).

This difference is also clear when we plot the curves:

```r
library(survminer)
ggsurvplot(sfit_sex, conf.int = TRUE)
```

<img src="assets/topic-8/km-lung-sex.png" width="672" alt="Kaplan-Meier curves for male and female lung cancer patients" />

From the plot, the estimated survival probability for males is lower than for females until around 750 days. Towards the end of the study very few patients remain, so the estimates there are uncertain. Looking at whether confidence intervals overlap is only a rough guide, so we need a formal test.

## Cox proportional hazards model

We can test for a difference in survival between males and females using a **Cox proportional hazards** (Cox PH) regression model. This models how the hazard depends on one or more explanatory variables.

The model assumes **proportional hazards**: the hazard in one group is a constant multiple of the hazard in the other group throughout the study. It does not need to assume any particular shape for how the underlying hazard changes over time, so it is described as *semi-parametric*.

The Cox model uses a *z* statistic to test each coefficient. We can see the *z* score and *p*-value for this comparison using `summary()`.

```r
sfit_sex2 <- coxph(Surv(time, status) ~ sex, data = lung)
summary(sfit_sex2)
```

:::{dropdown} Show expected output
    ## Call:
    ## coxph(formula = Surv(time, status) ~ sex, data = lung)
    ##
    ##   n= 228, number of events= 165
    ##
    ##              coef exp(coef) se(coef)      z Pr(>|z|)
    ## sexFemale -0.5310    0.5880   0.1672 -3.176  0.00149 **
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ##
    ##           exp(coef) exp(-coef) lower .95 upper .95
    ## sexFemale     0.588      1.701    0.4237     0.816
    ##
    ## Concordance= 0.579  (se = 0.021 )
    ## Likelihood ratio test= 10.63  on 1 df,   p=0.001
    ## Wald test            = 10.09  on 1 df,   p=0.001
    ## Score (logrank) test = 10.33  on 1 df,   p=0.001
:::

The *p*-value of 0.0015 gives strong evidence that the hazard of death differs between males and females.

### Interpreting the hazard ratio

How can we tell which sex has lower survival? We can see in the figure above that male survival is lower than female survival. We can also tell from the model output if we know where to look.

The `exp(coef)` value (0.588) is the **hazard ratio**: the hazard in the named group divided by the hazard in the reference group.

- A hazard ratio of 1 means the hazards are equal.
- A value less than 1 means the named group has a lower hazard than the reference group.
- A value greater than 1 means the named group has a higher hazard than the reference group.

To interpret the number, we need to know which level is the reference. Here, males are the reference level, because that category came first when we renamed the levels. You can check this in the output: it says `sexFemale`, and in R output the reference level is the one *not* mentioned.

The hazard ratio of 0.588 is less than 1, so females have a lower hazard of death than males. In other words, at any given time during the study, the hazard of death for a female is estimated to be 0.588 times that for a male (95% confidence interval 0.42 to 0.82). This is a ratio of rates. It does *not* mean that a female is 0.588 times as likely as a male to die by the end of the study.

We can also express this from the male perspective using the `exp(-coef)` value of 1.701. This is the same comparison the other way round: the hazard of death for males is estimated to be 1.701 times that for females.

So to summarise:

- `exp(coef)` is the hazard ratio for the named category relative to the reference category.
- `exp(-coef)` is the hazard ratio for the reference category relative to the named category.

### Optional: checking proportional hazards

You can check the proportional hazards assumption with `cox.zph()`.

```r
cox.zph(sfit_sex2)
```

:::{dropdown} Show expected output
    ##        chisq df     p
    ## sex     2.86  1 0.091
    ## GLOBAL  2.86  1 0.091
:::

A small *p*-value would suggest that the hazard ratio changes over time. Here *p* = 0.091, so there is no strong evidence against the assumption.

## Knowledge Check

Try to answer each question before opening the answer.

**1.** A patient is still alive when a five-year study ends. How is this observation recorded?

:::{dropdown} Show answer
It is censored. We know the patient survived for at least as long as they were followed, but not when the event will happen.
:::

**2.** What makes a Kaplan-Meier curve step downwards?

:::{dropdown} Show answer
An event. Censored observations reduce the number at risk but do not make the curve drop.
:::

**3.** A Cox model comparing a treatment with a control (the reference) reports `exp(coef) = 0.70`. What does this mean?

:::{dropdown} Show answer
At any given time, the estimated hazard of the event in the treatment group is 0.70 times the hazard in the control group, which is 30% lower. Check the confidence interval and *p*-value to see how strong the evidence is.
:::

**4.** In `Surv(time, status)`, what do the two arguments represent?

:::{dropdown} Show answer
`time` is how long each subject was followed. `status` records whether that follow-up ended with the event or with censoring.
:::

## Exercise: Colon cancer

For this exercise you will need the `colon` data in the survival package. This dataset has survival and recurrence information on 929 people from a clinical trial of colon cancer chemotherapy. There are two rows per person, indicated by the event type (`etype`) variable: `etype == 1` indicates that the row corresponds to recurrence and `etype == 2` indicates death. You will have to think about which of these you need for the survival analysis.

1. Look at the help for `?colon`. How are `sex` and `status` coded? How is this different from the `lung` data?
2. The dataset contains time-to-event data for two events: recurrence of cancer, and death. For this question we focus on death. Create a survival curve showing the change in the probability of survival over time, separately for males and females. Run `summary()` on this object, showing time points 0, 500, 1000, 1500, 2000, 2500 and 3000. Do males or females appear to survive better over this period?
3. Plot a Kaplan-Meier curve for both sexes. Using an appropriate statistical test, determine whether there is a significant difference in survival between males and females. What is the hazard ratio of death for females compared with males?

## Workshop Walkthrough Video

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; margin-bottom: 2rem;">
  <iframe src="https://liverpool.cloud.panopto.eu/Panopto/Pages/Embed.aspx?id=eda6e3d7-8b61-40ec-a0f6-b511010dbbae&amp;autoplay=false&amp;offerviewer=true&amp;showtitle=true&amp;showbrand=true&amp;captions=true&amp;interactivity=all" style="border: 1px solid #464646; position: absolute; top: 0; left: 0; width: 100%; height: 100%; box-sizing: border-box;" allowfullscreen allow="autoplay" aria-label="Panopto Embedded Video Player" aria-description="Topic 8 workshop walkthrough"></iframe>
</div>

## Exercise solutions

Watch this video after making your own attempt at the exercise.

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; margin-bottom: 2rem;">
  <iframe src="https://liverpool.cloud.panopto.eu/Panopto/Pages/Embed.aspx?id=f9685bb2-109e-464d-ba76-b5110111f349&amp;autoplay=false&amp;offerviewer=true&amp;showtitle=true&amp;showbrand=true&amp;captions=true&amp;interactivity=all" style="border: 1px solid #464646; position: absolute; top: 0; left: 0; width: 100%; height: 100%; box-sizing: border-box;" allowfullscreen allow="autoplay" aria-label="Panopto Embedded Video Player" aria-description="Topic 8 exercise answers"></iframe>
</div>

### Question 1: How the data are coded

```r
# Load the packages and read the help page for the data.
library(survival)
library(survminer)
?colon
```

In `colon`, `sex` is coded 1 = male and 0 = female. `status` is coded 0/1, rather than 1/2 as in the `lung` data. We have to assume that 0 = censored and 1 = event, because this is what the survival package expects. Ideally we would have better annotated data!

### Question 2: Survival curves by sex

We are only interested in the death data, so we first subset the data for `etype == 2`. We can then fit a survival curve separately by sex.

```r
# Keep only the rows that record death.
colondeath <- subset(colon, etype == 2)

# Fit separate survival curves for each sex.
sfit_sex <- survfit(Surv(time, status) ~ sex, data = colondeath)
sfit_sex
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ sex, data = colondeath)
    ##
    ##         n events median 0.95LCL 0.95UCL
    ## sex=0 445    215     NA    2077      NA
    ## sex=1 484    237   2542    2052    2910
:::

This gives a separate estimate for each sex. A median of `NA` means that the estimated survival probability for that group never fell to 0.5 or below during follow-up.

It is hard to remember what 0 and 1 mean, so rename the categories. Listing `"1" = "Male"` first also makes males the reference level, as in the `lung` example.

```r
library(dplyr)

colondeath$sex <- factor(colondeath$sex) # First make sex a factor
colondeath$sex <- recode_factor(colondeath$sex, "1" = "Male", "0" = "Female") # Rename categories

# Fit the curves again so that they use the new labels.
sfit_sex <- survfit(Surv(time, status) ~ sex, data = colondeath)
sfit_sex
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ sex, data = colondeath)
    ##
    ##              n events median 0.95LCL 0.95UCL
    ## sex=Male   484    237   2542    2052    2910
    ## sex=Female 445    215     NA    2077      NA
:::

Now look at the requested time points, using `seq()` to create them.

```r
summary(sfit_sex, times = seq(0, 3000, 500))
```

:::{dropdown} Show expected output
    ## Call: survfit(formula = Surv(time, status) ~ sex, data = colondeath)
    ##
    ##                 sex=Male
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##     0    484       0    1.000  0.0000        1.000        1.000
    ##   500    418      65    0.866  0.0155        0.836        0.897
    ##  1000    335      83    0.694  0.0210        0.654        0.736
    ##  1500    287      46    0.598  0.0223        0.556        0.644
    ##  2000    238      25    0.545  0.0227        0.503        0.592
    ##  2500     84      10    0.510  0.0241        0.465        0.559
    ##  3000      7       8    0.403  0.0438        0.326        0.499
    ##
    ##                 sex=Female
    ##  time n.risk n.event survival std.err lower 95% CI upper 95% CI
    ##     0    445       0    1.000  0.0000        1.000        1.000
    ##   500    381      64    0.856  0.0166        0.824        0.889
    ##  1000    306      75    0.688  0.0220        0.646        0.732
    ##  1500    265      40    0.598  0.0232        0.554        0.645
    ##  2000    218      22    0.547  0.0236        0.503        0.596
    ##  2500     89      13    0.508  0.0244        0.463        0.558
    ##  3000     10       1    0.501  0.0249        0.455        0.553
:::

**Interpretation.** Males and females have very similar estimated survival for most of the study. They differ at 3000 days, but very few people are still at risk by then (7 males and 10 females), so those estimates are uncertain.

### Question 3: Plot and test the difference

```r
ggsurvplot(sfit_sex, conf.int = TRUE)
```

<img src="assets/topic-8/km-colon-sex.png" width="672" alt="Kaplan-Meier curves for death in male and female colon cancer patients" />

There is no obvious difference between the two lines for most of the study. The male curve drops further at the end. Is this enough to result in a significant difference? We test it using a Cox proportional hazards model.

```r
coxph_sex <- coxph(Surv(time, status) ~ sex, data = colondeath)
summary(coxph_sex)
```

:::{dropdown} Show expected output
    ## Call:
    ## coxph(formula = Surv(time, status) ~ sex, data = colondeath)
    ##
    ##   n= 929, number of events= 452
    ##
    ##               coef exp(coef) se(coef)      z Pr(>|z|)
    ## sexFemale -0.01332   0.98677  0.09420 -0.141    0.888
    ##
    ##           exp(coef) exp(-coef) lower .95 upper .95
    ## sexFemale    0.9868      1.013    0.8204     1.187
    ##
    ## Concordance= 0.497  (se = 0.012 )
    ## Likelihood ratio test= 0.02  on 1 df,   p=0.9
    ## Wald test            = 0.02  on 1 df,   p=0.9
    ## Score (logrank) test = 0.02  on 1 df,   p=0.9
:::

**Interpretation.** There is no evidence of a difference in the hazard of death between the sexes (*z* = -0.14, *p* = 0.89). The hazard ratio for females compared with males is 0.987 (95% confidence interval 0.82 to 1.19), which is very close to 1. Equivalently, `exp(-coef)` shows that the hazard for males is 1.01 times that for females. These are two ways of reporting the same comparison: one ratio is the inverse of the other.
