---
title: "Mock Exam 1"
---

# Mock Exam 1

This practice paper is for the Cycle 2 PC-based exam. It is formative and does not count towards your module mark.

- **Time allowed:** 3 hours
- **Questions:** answer all three (30 marks in total)
- **Software:** use RStudio for Questions 2 and 3

## Files for this mock

Download the response template and both datasets into your `LIFE707` work folder before you start.

- <a href="/data/mock-1/LIFE707_Mock_Exam_1_response_template.docx?download=1">Response template (Word, .docx)</a>
- <a href="/data/mock-1/pollinator_mass.csv?download=1">Pollinator mass data (pollinator_mass.csv)</a>
- <a href="/data/mock-1/beetle_survival.csv?download=1">Beetle survival data (beetle_survival.csv)</a>

## Question paper

### Question 1: 8 marks

#### 1.1: 4 marks

A conservation biologist prepared this draft figure to compare nestling mass across three woodland types.

![Draft plot](assets/mock-1/question-1.png)

Figure 1: Plot.

Suggest four specific improvements to the figure or caption and explain why each would help interpretation.

#### 1.2: 4 marks

Researchers measured foraging time in the same birds before and after a habitat restoration intervention. Foraging time is continuous.

State an appropriate statistical analysis. Explain why it fits this design and state one assumption that should be checked.

### Question 2: 12 marks

Download <a href="/data/mock-1/pollinator_mass.csv?download=1">pollinator_mass.csv</a>. A field study examined body mass of solitary pollinators.

Table 1: Variables supplied in `pollinator_mass.csv`.

| Variable | Meaning |
| --- | --- |
| `temperature_c` | Air temperature in degrees C |
| `flower_density` | Flower density per survey plot |
| `pesticide_exposure` | Low or high exposure |
| `body_mass_mg` | Pollinator body mass in mg |
| `sample_id` | Identifier for one field measurement |
| `record_type` | Field or calibration record |

Only field records are eligible. Blank readings are unavailable. Your task is to investigate how body mass is associated with temperature, flower density and pesticide exposure.

**Hint:** you will need to use an appropriate transformation.

#### 2.1: 3 marks

Create a clean analysis dataset and decide which analysis to perform. State the cleaning steps, your chosen analysis, the response variable and the model formula. Explain briefly why your analysis and transformation are suitable.

#### 2.2: 4 marks

Summarise the associations supported by your model, including any interactions. Give the direction of each association and a relevant statistical result.

#### 2.3: 3 marks

Produce one clear figure for a key association. Include labelled axes and a concise figure legend.

#### 2.4: 2 marks

Include the R commands used to clean the data, fit the model and produce the figure.

### Question 3: 10 marks

Download <a href="/data/mock-1/beetle_survival.csv?download=1">beetle_survival.csv</a>. A study followed beetles in fragmented and restored habitat for up to 120 days. Some beetles were lost to follow-up before the study ended.

Table 2: Variables supplied in `beetle_survival.csv`.

| Variable | Meaning |
| --- | --- |
| `habitat` | Fragmented or restored |
| `time_days` | Days until death or final follow up |
| `mortality_event` | 1 means death and 0 means censored |

#### 3.1: 4 marks

Plot Kaplan–Meier survival curves for both habitat groups. Label the axes, identify each group and show censored observations.

#### 3.2: 2 marks

Use a Cox proportional hazards model to compare survival between habitats. Report the hazard ratio, its 95% confidence interval and the p-value, and state what they mean.

#### 3.3: 4 marks

Report survival estimates at 40, 80 and 120 days for both habitat groups. State which group has higher survival at 120 days.

## Solutions

:::{danger} STOP: try the whole paper before opening any solution
**Do not look at the solutions until you have attempted all three questions yourself.**

Sit this mock as if it were the real exam: set a 3 hour timer, write your answers in a document, and run your own code in RStudio. Reading a solution first can make a method feel familiar when you could not yet produce it on your own, and you only get one first attempt at each mock.

When you have finished, open the answers below one at a time and compare them with your work.
:::

These are example answers. Other well-justified wording, figures and code can also be correct.

::::{dropdown} Question 1.1: example answer
Any four justified improvements are acceptable. For example:

| Improvement | Why it helps |
| --- | --- |
| Replace the line with a boxplot, or points showing each observation | Woodland types are separate categories, so a line wrongly implies a continuous trend between them. Showing the data also reveals spread and sample size. |
| Label the y axis with the variable and units, such as nestling mass (g) | The reader cannot tell what was measured or on what scale. |
| Replace `a`, `b` and `c` with the woodland type names and label the x axis | The groups can then be identified. |
| Increase the size of the axis text | The category labels are too small to read comfortably. |
| Write an informative caption that states what is shown, the sample size per group and what any error bars or boxes represent | The figure can then be understood without the main text. |
::::

::::{dropdown} Question 1.2: example answer
Use a **paired t-test**. Foraging time is continuous and each bird is measured twice, before and after restoration, so the two measurements are linked within birds.

The assumption to check is that the **differences** between the paired measurements are approximately normally distributed, for example with a histogram or Q-Q plot of the differences.
::::

::::{dropdown} Question 2.1: cleaning and model
**Choosing the analysis:** body mass is a continuous response and there are three explanatory variables: two continuous (temperature and flower density) and one categorical (pesticide exposure). This calls for **multiple linear regression**, using the deletion testing process from [Topic 6: Multiple Regression](topic-6.md).

**1. Read in and clean the data**

```r
library(tidyverse)

pollinator <- read.csv("pollinator_mass.csv", header = TRUE)
summary(pollinator)
```

```r
# Keep field records only, then drop rows with missing values
clean <- pollinator %>%
  filter(record_type == "field") %>%
  drop_na()

# Set pesticide exposure as a factor, with low as the reference level
clean$pesticide_exposure <- factor(clean$pesticide_exposure, levels = c("low", "high"))

nrow(clean)
```

The file has 43 rows. Removing one calibration record and two records with a blank flower density leaves **40 records**.

**2. Decide whether a transformation is needed**

Fit the maximal model to untransformed body mass and check its diagnostic plots.

```r
mod.raw <- lm(body_mass_mg ~ (temperature_c + flower_density + pesticide_exposure)^2,
              data = clean)

par(mfrow = c(2, 2))
plot(mod.raw)
par(mfrow = c(1, 1))

hist(resid(mod.raw))
```

![Diagnostic plots for the maximal model of untransformed body mass](assets/mock-1/solution-q2-diagnostics-raw.png)

*Figure 2: Diagnostic plots for the maximal model of untransformed body mass (n = 40 field records).*

These show clear problems: the spread of the residuals increases with the fitted values, and the largest residuals fall away from the line in the Q-Q plot. Body mass is positive, so a **log transformation** is an appropriate remedy (see [Topic 7](topic-7.md#transforming-the-response-variable)).

**3. Fit the maximal model to log body mass**

Include all three main effects and all two-way interactions between them.

```r
mod.max <- lm(log(body_mass_mg) ~ (temperature_c + flower_density + pesticide_exposure)^2,
              data = clean)
summary(mod.max)
```

:::{dropdown} Show expected output
```text
Call:
lm(formula = log(body_mass_mg) ~ (temperature_c + flower_density + 
    pesticide_exposure)^2, data = clean)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.42766 -0.11098 -0.01755  0.14219  0.47829 

Coefficients:
                                        Estimate Std. Error t value Pr(>|t|)    
(Intercept)                           -0.3011872  0.7680600  -0.392 0.697476    
temperature_c                          0.1339483  0.0397169   3.373 0.001915 ** 
flower_density                         0.0079559  0.0116091   0.685 0.497928    
pesticide_exposurehigh                 1.6923087  0.5551531   3.048 0.004508 ** 
temperature_c:flower_density           0.0004101  0.0006430   0.638 0.528021    
temperature_c:pesticide_exposurehigh  -0.1174911  0.0266131  -4.415 0.000102 ***
flower_density:pesticide_exposurehigh -0.0010174  0.0034289  -0.297 0.768552    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.1932 on 33 degrees of freedom
Multiple R-squared:  0.8393,	Adjusted R-squared:  0.8101 
F-statistic: 28.72 on 6 and 33 DF,  p-value: 9.245e-12
```
:::

Check the diagnostic plots again.

```r
par(mfrow = c(2, 2))
plot(mod.max)
par(mfrow = c(1, 1))
```

![Diagnostic plots for the maximal model of log body mass](assets/mock-1/solution-q2-diagnostics.png)

*Figure 3: Diagnostic plots for the maximal model of log body mass (n = 40 field records).*

The pattern of increasing spread has gone and the residuals follow the Q-Q line much more closely, so proceed with model simplification.

**4. Simplify the model using `drop1`**

Remove the least significant term with p > 0.05, one at a time, using `update`, then run `drop1` again.

```r
drop1(mod.max, test = "F")
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
log(body_mass_mg) ~ (temperature_c + flower_density + pesticide_exposure)^2
                                  Df Sum of Sq    RSS     AIC F value    Pr(>F)    
<none>                                         1.2322 -125.20                      
temperature_c:flower_density       1   0.01519 1.2474 -126.71  0.4068 0.5280215    
temperature_c:pesticide_exposure   1   0.72774 1.9599 -108.64 19.4903 0.0001023 ***
flower_density:pesticide_exposure  1   0.00329 1.2355 -127.10  0.0880 0.7685515    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
:::

`flower_density:pesticide_exposure` has the highest p-value (p = 0.77), so remove it first.

```r
m1.1 <- update(mod.max, .~. - flower_density:pesticide_exposure)
drop1(m1.1, test = "F")
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
log(body_mass_mg) ~ temperature_c + flower_density + pesticide_exposure + 
    temperature_c:flower_density + temperature_c:pesticide_exposure
                                 Df Sum of Sq    RSS     AIC F value   Pr(>F)    
<none>                                        1.2355 -127.10                     
temperature_c:flower_density      1   0.01752 1.2530 -128.53  0.4822   0.4922    
temperature_c:pesticide_exposure  1   0.75075 1.9862 -110.11 20.6607 6.62e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
:::

Next remove `temperature_c:flower_density`, which now has the highest p-value above 0.05 (p = 0.49).

```r
m1.2 <- update(m1.1, .~. - temperature_c:flower_density)
drop1(m1.2, test = "F")
summary(m1.2)
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
log(body_mass_mg) ~ temperature_c + flower_density + pesticide_exposure + 
    temperature_c:pesticide_exposure
                                 Df Sum of Sq    RSS      AIC F value    Pr(>F)    
<none>                                        1.2530 -128.534                      
flower_density                    1   2.75060 4.0036  -84.068  76.834 2.368e-10 ***
temperature_c:pesticide_exposure  1   0.82741 2.0804 -110.253  23.112 2.865e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Call:
lm(formula = log(body_mass_mg) ~ temperature_c + flower_density + 
    pesticide_exposure + temperature_c:pesticide_exposure, data = clean)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.44881 -0.09901 -0.02165  0.12932  0.47569 

Coefficients:
                                      Estimate Std. Error t value Pr(>|t|)    
(Intercept)                          -0.593691   0.372150  -1.595 0.119637    
temperature_c                         0.152089   0.018280   8.320 8.26e-10 ***
flower_density                        0.014422   0.001645   8.765 2.37e-10 ***
pesticide_exposurehigh                1.685209   0.444293   3.793 0.000566 ***
temperature_c:pesticide_exposurehigh -0.118942   0.024741  -4.808 2.87e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.1892 on 35 degrees of freedom
Multiple R-squared:  0.8366,	Adjusted R-squared:  0.8179 
F-statistic: 44.79 on 4 and 35 DF,  p-value: 2.673e-13
```
:::

Both remaining testable terms have p < 0.05, so nothing more can be removed. `m1.2` is the **minimal adequate model**. `temperature_c` and `pesticide_exposure` stay in the model because they are part of the significant interaction.

**Final model:** `log(body_mass_mg) ~ temperature_c + flower_density + pesticide_exposure + temperature_c:pesticide_exposure`
::::

::::{dropdown} Question 2.2: associations
```r
drop1(m1.2, test = "F")
summary(m1.2)

# Back-transform the coefficients from the log scale
exp(coef(m1.2))
```

The model explains about 84% of the variation in log body mass (R² = 0.84; F(4, 35) = 44.8, p < 0.001).

| Association | Direction | Statistical result | Interpretation on the mass scale |
| --- | --- | --- | --- |
| Flower density | Positive | F = 76.8, p < 0.001 | About 16% greater mass per 10 units, holding the other variables constant |
| Temperature × pesticide exposure | The increase in mass with temperature is weaker at high exposure | F = 23.1, p < 0.001 | About 16.4% greater mass per 1 °C at low exposure, but only about 3.4% at high exposure |

Because of the interaction, temperature and pesticide exposure **cannot be interpreted separately**:

- **Temperature:** the slope on the log scale is 0.152 per °C at low exposure and 0.152 - 0.119 = 0.033 per °C at high exposure. The increase with temperature is much weaker at high exposure.
- **Pesticide exposure:** the effect depends on temperature. At the same flower density, predicted mass is similar in the two groups at 14 °C (about 2% higher at high exposure), but at high exposure it is about 37% lower at 18 °C and 61% lower at 22 °C.

The positive `pesticide_exposurehigh` coefficient in the summary table does **not** mean that high exposure increases mass. It is the difference between the groups at 0 °C, far outside the range of the data.
::::

::::{dropdown} Question 2.3: figure
The key result is the interaction, so plot log body mass against temperature for each exposure group, with fitted lines taken from the minimal adequate model, as in [Topic 6](topic-6.md#birthweight).

```r
# Extract the coefficients from the minimal adequate model
mass.coef <- coef(m1.2)

# One line per exposure group, predicted at the mean flower density
mass.lines <- data.frame(
  pesticide_exposure = factor(c("low", "high"), levels = c("low", "high")),
  intercept = unname(mass.coef["(Intercept)"] +
                       mass.coef["flower_density"] * mean(clean$flower_density) +
                       c(0, 1) * mass.coef["pesticide_exposurehigh"]),
  slope = unname(mass.coef["temperature_c"] +
                   c(0, 1) * mass.coef["temperature_c:pesticide_exposurehigh"])
)

mass.plot1 <- ggplot(data = clean, aes(x = temperature_c, y = log(body_mass_mg)))

mass.plot1 + geom_point() +
  geom_abline(data = mass.lines,
              aes(intercept = intercept, slope = slope),
              colour = "blue", linewidth = 1) +
  facet_wrap(~pesticide_exposure) +
  xlab("Temperature (degrees C)") +
  ylab("log(body mass in mg)") +
  theme_bw()
```

![Log body mass against temperature at low and high pesticide exposure, with fitted lines](assets/mock-1/solution-q2.png)

*Figure 4: Log body mass (mg) of solitary pollinators against air temperature at low and high pesticide exposure (n = 40 field records). Points are individual records. Lines are predictions from the multiple regression model at the mean flower density of the records. The steeper line at low exposure shows the interaction between temperature and exposure.*
::::

::::{dropdown} Question 2.4: commands
The commands required are those shown in the answers to 2.1 to 2.3. Include the cleaning steps, the maximal model, each `drop1()` and `update()` step, `summary()` of the final model and the plotting code, in an order that runs from a fresh R session.
::::

::::{dropdown} Question 3.1: Kaplan-Meier curves
```r
library(survival)
library(survminer)

beetle <- read.csv("beetle_survival.csv", header = TRUE)
beetle$habitat <- factor(beetle$habitat, levels = c("fragmented", "restored"))

km <- survfit(Surv(time_days, mortality_event) ~ habitat, data = beetle)

ggsurvplot(km,
           data = beetle,
           conf.int = TRUE,      # Add 95% confidence intervals
           risk.table = TRUE,    # Add the number at risk
           xlab = "Time (days)",
           ylab = "Proportion surviving")
```

![Kaplan-Meier survival curves with confidence intervals and numbers at risk for beetles in fragmented and restored habitat](assets/mock-1/solution-q3.png)

*Figure 5: Kaplan-Meier estimates of beetle survival in fragmented and restored habitat (n = 30 per group). Shaded areas are 95% confidence intervals and crosses mark censored observations. The table shows the number of beetles still at risk.*
::::

::::{dropdown} Question 3.2: Cox proportional hazards model
```r
cox <- coxph(Surv(time_days, mortality_event) ~ habitat, data = beetle)
summary(cox)

# Optional: check the proportional hazards assumption
cox.zph(cox)
```

The hazard ratio for restored compared with fragmented habitat is **0.32** (95% CI 0.15 to 0.67; z = -3.04, p = 0.002).

At any given time during the study, the hazard of death in restored habitat is estimated to be 0.32 times that in fragmented habitat, or about 68% lower. Equivalently, the hazard in fragmented habitat is about 3.1 times that in restored habitat. This is strong evidence that survival differs between the habitats. It is a ratio of rates: it does not mean that a beetle in restored habitat is 0.32 times as likely to die by the end of the study.

`cox.zph()` gives no evidence against proportional hazards (p = 0.84).
::::

::::{dropdown} Question 3.3: survival estimates
```r
summary(km, times = c(40, 80, 120))
```

| Time (days) | Fragmented: survival (95% CI) | Restored: survival (95% CI) |
| --- | --- | --- |
| 40 | 0.51 (0.35 to 0.73) | 0.76 (0.63 to 0.93) |
| 80 | 0.21 (0.10 to 0.45) | 0.65 (0.49 to 0.85) |
| 120 | 0.21 (0.10 to 0.45) | 0.60 (0.44 to 0.82) |

**Restored** habitat has the higher estimated survival at 120 days (0.60 compared with 0.21). The estimate for fragmented habitat does not change between 80 and 120 days because no deaths were recorded in that group during this period. Only a few beetles were still at risk by then.
::::
