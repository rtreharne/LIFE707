---
title: "Mock Exam 2"
---

# Mock Exam 2

This practice paper is for the Cycle 2 PC-based exam. It is formative and does not count towards your module mark. It has a biomedical and pharmacological theme, and all of its data are simulated.

- **Time allowed:** 3 hours
- **Questions:** answer all three (30 marks in total)
- **Software:** use RStudio for Questions 2 and 3

## Files for this mock

Download the response template and both datasets into your `LIFE707` work folder before you start.

- <a href="/data/mock-2/LIFE707_Mock_Exam_2_response_template.docx?download=1">Response template (Word, .docx)</a>
- <a href="/data/mock-2/drug_concentration.csv?download=1">Drug concentration data (drug_concentration.csv)</a>
- <a href="/data/mock-2/adverse_reaction.csv?download=1">Adverse reaction data (adverse_reaction.csv)</a>

## Question paper

### Question 1: 8 marks

#### 1.1: 4 marks

A pharmacology student prepared this draft figure to compare the fall in systolic blood pressure at three doses of a new antihypertensive drug.

![Draft plot](assets/mock-2/question-1.png)

Figure 1: Chart.

Suggest four specific improvements to the figure or caption and explain why each would help interpretation.

#### 1.2: 4 marks

Researchers measured the concentration of an inflammatory cytokine in independently cultured wells of immune cells. Each well was randomly assigned to one of four treatments: a control or one of three candidate anti-inflammatory compounds. Cytokine concentration is continuous.

State an appropriate statistical analysis. Explain why it fits this design and state one assumption that should be checked.

### Question 2: 12 marks

Download <a href="/data/mock-2/drug_concentration.csv?download=1">drug_concentration.csv</a>. A clinical pharmacology study measured the plasma concentration of an oral drug in patients. Some patients were also taking a second medicine that inhibits a drug-metabolising enzyme.

Table 1: Variables supplied in `drug_concentration.csv`.

| Variable | Meaning |
| --- | --- |
| `patient_id` | Identifier for one measurement |
| `record_type` | Patient or quality control record |
| `dose_mg` | Daily dose in mg |
| `creatinine_clearance` | Measure of kidney function in mL/min |
| `enzyme_inhibitor` | Whether the patient was taking the enzyme inhibitor (no or yes) |
| `plasma_conc_mg_l` | Plasma drug concentration in mg/L |

Only patient records are eligible. Blank readings are unavailable. Your task is to investigate how plasma drug concentration is associated with dose, creatinine clearance and use of the enzyme inhibitor.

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

Download <a href="/data/mock-2/adverse_reaction.csv?download=1">adverse_reaction.csv</a>. A study assessed whether drug dose and metaboliser status were associated with an adverse reaction (nausea). Groups of 20 patients were given one of seven doses, separately for normal and poor metabolisers of the drug.

Table 2: Variables supplied in `adverse_reaction.csv`.

| Variable | Meaning |
| --- | --- |
| `dose_mg` | Dose in mg |
| `metaboliser` | Normal or poor metaboliser of the drug |
| `reaction` | Number of patients in the group who had the reaction |
| `no_reaction` | Number of patients in the group who did not have the reaction |

#### 3.1: 3 marks

Fit an appropriate generalised linear model. State the response distribution, link function and model formula. Explain briefly why the model is appropriate.

#### 3.2: 3 marks

Summarise the associations between the adverse reaction and the explanatory variables. Give the direction of each association and one relevant statistical result.

#### 3.3: 2 marks

Estimate the probability of the adverse reaction at a dose of 200 mg for normal and poor metabolisers. State which group has the higher estimated probability.

#### 3.4: 2 marks

Include the R commands used to fit the model and generate the requested predictions.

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
| Replace the pie chart with a boxplot, or points showing each observation | A pie chart shows parts of a whole. Falls in blood pressure at three doses do not add up to a meaningful total. |
| Put the fall in systolic blood pressure on a labelled axis with units (mmHg) | The reader can then see what was measured and read off values. |
| Show the variation within each dose group and the sample size | Differences between doses cannot be judged without knowing the spread of the data. |
| Label the horizontal axis as dose, give the dose values in mg and order the groups from low to high | The treatments become clear and any dose response is easier to see. |
| Write an informative caption that states who was studied, what was measured, the sample sizes and what the plotted summaries represent | The figure can then be understood without the main text. |
::::

::::{dropdown} Question 1.2: example answer
Use a **one-way ANOVA** (equivalently, a linear model with treatment as a factor). Cytokine concentration is continuous, there is one explanatory factor with four levels, and the wells are independent.

Check that the residuals are approximately normally distributed (for example with a Q-Q plot) or that the variance is similar across the four treatments. If the ANOVA shows a difference, a post hoc comparison such as Tukey's test identifies which treatments differ.
::::

::::{dropdown} Question 2.1: cleaning and model
**Choosing the analysis:** plasma concentration is a continuous response and there are three explanatory variables: two continuous (dose and creatinine clearance) and one categorical (enzyme inhibitor use). This calls for **multiple linear regression**, using the deletion testing process from [Topic 6: Multiple Regression](topic-6.md).

**1. Read in and clean the data**

```r
library(tidyverse)

pk <- read.csv("drug_concentration.csv", header = TRUE)
summary(pk)
```

```r
# Keep patient records only, then drop rows with missing values
clean <- pk %>%
  filter(record_type == "patient") %>%
  drop_na()

# Set inhibitor use as a factor, with no inhibitor as the reference level
clean$enzyme_inhibitor <- factor(clean$enzyme_inhibitor, levels = c("no", "yes"))

nrow(clean)
```

The file has 50 rows. Removing two quality control records leaves 48 patients, and removing three patients with a blank dose or creatinine clearance leaves **45 patients**.

**2. Decide whether a transformation is needed**

Fit the maximal model to untransformed concentration and check its diagnostic plots.

```r
mod.raw <- lm(plasma_conc_mg_l ~ (dose_mg + creatinine_clearance + enzyme_inhibitor)^2,
              data = clean)

par(mfrow = c(2, 2))
plot(mod.raw)
par(mfrow = c(1, 1))

hist(resid(mod.raw))
```

![Diagnostic plots for the maximal model of untransformed plasma concentration](assets/mock-2/solution-q2-diagnostics-raw.png)

*Figure 2: Diagnostic plots for the maximal model of untransformed plasma concentration (n = 45 patients).*

These show clear problems: the residuals follow a curve against the fitted values, their spread increases at high fitted values, and the largest residual falls well away from the line in the Q-Q plot. Plasma concentration is positive, so a **log transformation** is an appropriate remedy (see [Topic 7](topic-7.md#transforming-the-response-variable)).

**3. Fit the maximal model to log concentration**

Include all three main effects and all two-way interactions between them.

```r
mod.max <- lm(log(plasma_conc_mg_l) ~ (dose_mg + creatinine_clearance + enzyme_inhibitor)^2,
              data = clean)
summary(mod.max)
```

:::{dropdown} Show expected output
```text
Call:
lm(formula = log(plasma_conc_mg_l) ~ (dose_mg + creatinine_clearance + 
    enzyme_inhibitor)^2, data = clean)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.45683 -0.12085  0.00314  0.12368  0.38153 

Coefficients:
                                           Estimate Std. Error t value Pr(>|t|)    
(Intercept)                               5.397e-01  3.583e-01   1.506 0.140245    
dose_mg                                   4.378e-03  1.185e-03   3.696 0.000689 ***
creatinine_clearance                     -2.296e-03  5.244e-03  -0.438 0.664008    
enzyme_inhibitoryes                       1.500e+00  2.956e-01   5.074 1.05e-05 ***
dose_mg:creatinine_clearance             -2.937e-06  1.731e-05  -0.170 0.866130    
dose_mg:enzyme_inhibitoryes               2.480e-04  8.187e-04   0.303 0.763588    
creatinine_clearance:enzyme_inhibitoryes -1.365e-02  2.760e-03  -4.947 1.57e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.2166 on 38 degrees of freedom
Multiple R-squared:  0.8821,	Adjusted R-squared:  0.8635 
F-statistic: 47.38 on 6 and 38 DF,  p-value: 3.794e-16
```
:::

Check the diagnostic plots again.

```r
par(mfrow = c(2, 2))
plot(mod.max)
par(mfrow = c(1, 1))
```

![Diagnostic plots for the maximal model of log plasma concentration](assets/mock-2/solution-q2-diagnostics.png)

*Figure 3: Diagnostic plots for the maximal model of log plasma concentration (n = 45 patients).*

The curve and the increasing spread have largely gone and the residuals follow the Q-Q line closely, so proceed with model simplification.

**4. Simplify the model using `drop1`**

Remove the least significant term with p > 0.05, one at a time, using `update`, then run `drop1` again.

```r
drop1(mod.max, test = "F")
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
log(plasma_conc_mg_l) ~ (dose_mg + creatinine_clearance + enzyme_inhibitor)^2
                                      Df Sum of Sq    RSS     AIC F value    Pr(>F)    
<none>                                             1.7828 -131.28                      
dose_mg:creatinine_clearance           1   0.00135 1.7841 -133.25  0.0288    0.8661    
dose_mg:enzyme_inhibitor               1   0.00431 1.7871 -133.17  0.0918    0.7636    
creatinine_clearance:enzyme_inhibitor  1   1.14812 2.9309 -110.91 24.4720 1.567e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
:::

`dose_mg:creatinine_clearance` has the highest p-value (p = 0.87), so remove it first.

```r
m1.1 <- update(mod.max, .~. - dose_mg:creatinine_clearance)
drop1(m1.1, test = "F")
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
log(plasma_conc_mg_l) ~ dose_mg + creatinine_clearance + enzyme_inhibitor + 
    dose_mg:enzyme_inhibitor + creatinine_clearance:enzyme_inhibitor
                                      Df Sum of Sq    RSS     AIC F value    Pr(>F)    
<none>                                             1.7841 -133.25                      
dose_mg:enzyme_inhibitor               1   0.00315 1.7873 -135.17  0.0689    0.7944    
creatinine_clearance:enzyme_inhibitor  1   1.21887 3.0030 -111.82 26.6434 7.509e-06 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
:::

Next, `dose_mg:enzyme_inhibitor` has the highest p-value (p = 0.79), so remove it.

```r
m1.2 <- update(m1.1, .~. - dose_mg:enzyme_inhibitor)
drop1(m1.2, test = "F")
summary(m1.2)
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
log(plasma_conc_mg_l) ~ dose_mg + creatinine_clearance + enzyme_inhibitor + 
    creatinine_clearance:enzyme_inhibitor
                                      Df Sum of Sq    RSS      AIC F value    Pr(>F)    
<none>                                             1.7873 -135.168                      
dose_mg                                1    6.0154 7.8027  -70.849 134.625 2.243e-14 ***
creatinine_clearance:enzyme_inhibitor  1    1.2537 3.0410 -113.252  28.058 4.577e-06 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Call:
lm(formula = log(plasma_conc_mg_l) ~ dose_mg + creatinine_clearance + 
    enzyme_inhibitor + creatinine_clearance:enzyme_inhibitor, 
    data = clean)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.46536 -0.11624  0.00616  0.13532  0.39370 

Coefficients:
                                          Estimate Std. Error t value Pr(>|t|)    
(Intercept)                               0.570506   0.156549   3.644 0.000763 ***
dose_mg                                   0.004281   0.000369  11.603 2.24e-14 ***
creatinine_clearance                     -0.003127   0.001751  -1.785 0.081810 .  
enzyme_inhibitoryes                       1.559986   0.197836   7.885 1.13e-09 ***
creatinine_clearance:enzyme_inhibitoryes -0.013610   0.002569  -5.297 4.58e-06 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.2114 on 40 degrees of freedom
Multiple R-squared:  0.8818,	Adjusted R-squared:   0.87 
F-statistic: 74.59 on 4 and 40 DF,  p-value: < 2.2e-16
```
:::

No further terms can be removed, so `m1.2` is the **minimal adequate model**. `creatinine_clearance` and `enzyme_inhibitor` stay in the model because they are part of the significant interaction.

**Final model:** `log(plasma_conc_mg_l) ~ dose_mg + creatinine_clearance + enzyme_inhibitor + creatinine_clearance:enzyme_inhibitor`
::::

::::{dropdown} Question 2.2: associations
```r
drop1(m1.2, test = "F")
summary(m1.2)

# Back-transform the coefficients from the log scale
exp(coef(m1.2))
```

The model explains about 88% of the variation in log plasma concentration (R² = 0.88; F(4, 40) = 74.6, p < 0.001).

| Association | Direction | Statistical result | Interpretation on the concentration scale |
| --- | --- | --- | --- |
| Dose | Positive | F = 134.6, p < 0.001 | About 53% higher concentration per additional 100 mg, holding the other variables constant |
| Creatinine clearance × enzyme inhibitor | Concentration falls more steeply with increasing clearance in patients taking the inhibitor | F = 28.1, p < 0.001 | About 15% lower concentration per additional 10 mL/min with the inhibitor, but only about 3% lower without it |

Because of the interaction, creatinine clearance and inhibitor use **cannot be interpreted separately**:

- **Creatinine clearance:** the slope on the log scale is -0.0031 per mL/min without the inhibitor (p = 0.082, so there is little evidence of a change) and -0.0031 - 0.0136 = -0.0167 per mL/min with it.
- **Enzyme inhibitor:** the effect depends on kidney function. At the same dose, predicted concentration with the inhibitor is about 2.8 times as high at a clearance of 40 mL/min and 1.7 times as high at 75 mL/min, but only about 1.06 times as high at 110 mL/min.

The `enzyme_inhibitoryes` coefficient on its own refers to a creatinine clearance of 0 mL/min, which is outside the range of the data.

A plausible interpretation is that when the inhibitor reduces the metabolism of the drug, patients depend more on their kidneys to remove it.
::::

::::{dropdown} Question 2.3: figure
The key result is the interaction, so plot log concentration against creatinine clearance for each inhibitor group, with fitted lines taken from the minimal adequate model, as in [Topic 6](topic-6.md#birthweight).

```r
# Extract the coefficients from the minimal adequate model
pk.coef <- coef(m1.2)

# One line per inhibitor group, predicted at the mean dose
pk.lines <- data.frame(
  enzyme_inhibitor = factor(c("no", "yes"), levels = c("no", "yes")),
  intercept = unname(pk.coef["(Intercept)"] +
                       pk.coef["dose_mg"] * mean(clean$dose_mg) +
                       c(0, 1) * pk.coef["enzyme_inhibitoryes"]),
  slope = unname(pk.coef["creatinine_clearance"] +
                   c(0, 1) * pk.coef["creatinine_clearance:enzyme_inhibitoryes"])
)

pk.plot1 <- ggplot(data = clean,
                   aes(x = creatinine_clearance, y = log(plasma_conc_mg_l)))

pk.plot1 + geom_point() +
  geom_abline(data = pk.lines,
              aes(intercept = intercept, slope = slope),
              colour = "blue", linewidth = 1) +
  facet_wrap(~enzyme_inhibitor) +
  xlab("Creatinine clearance (mL/min)") +
  ylab("log(plasma concentration in mg/L)") +
  theme_bw()
```

![Log plasma concentration against creatinine clearance with and without an enzyme inhibitor, with fitted lines](assets/mock-2/solution-q2.png)

*Figure 4: Log plasma drug concentration (mg/L) against creatinine clearance in patients not taking (panel "no") or taking (panel "yes") an enzyme inhibitor (n = 45 patients). Points are individual patients. Lines are predictions from the multiple regression model at the mean dose. The steeper line with the inhibitor shows the interaction.*
::::

::::{dropdown} Question 2.4: commands
The commands required are those shown in the answers to 2.1 to 2.3. Include the cleaning steps, the maximal model, each `drop1()` and `update()` step, `summary()` of the final model and the plotting code, in an order that runs from a fresh R session.
::::

::::{dropdown} Question 3.1: model
Each row is a group of 20 patients, with counts of those who did and did not have the reaction. As in [Topic 7](topic-7.md#fitting-a-generalised-linear-model-in-r), combine the two counts with `cbind()`.

```r
adr <- read.csv("adverse_reaction.csv", header = TRUE)
adr$metaboliser <- factor(adr$metaboliser, levels = c("normal", "poor"))
head(adr)

adr.max <- glm(cbind(reaction, no_reaction) ~ dose_mg * metaboliser,
               family = binomial, data = adr)
drop1(adr.max, test = "Chisq")
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
cbind(reaction, no_reaction) ~ dose_mg * metaboliser
                    Df Deviance    AIC     LRT Pr(>Chi)
<none>                   9.2384 52.980                 
dose_mg:metaboliser  1   9.3554 51.097 0.11707   0.7322
```
:::

The interaction is not significant (p = 0.73), so remove it, following the model selection process from [Topic 6](topic-6.md#model-simplification).

```r
adr.mod <- update(adr.max, .~. - dose_mg:metaboliser)
drop1(adr.mod, test = "Chisq")
summary(adr.mod)
```

:::{dropdown} Show expected output
```text
Single term deletions

Model:
cbind(reaction, no_reaction) ~ dose_mg + metaboliser
            Df Deviance     AIC     LRT  Pr(>Chi)    
<none>            9.355  51.097                      
dose_mg      1  135.031 174.773 125.676 < 2.2e-16 ***
metaboliser  1   32.080  71.821  22.724  1.87e-06 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Call:
glm(formula = cbind(reaction, no_reaction) ~ dose_mg + metaboliser, 
    family = binomial, data = adr)

Coefficients:
                 Estimate Std. Error z value Pr(>|z|)    
(Intercept)     -4.536330   0.543596  -8.345  < 2e-16 ***
dose_mg          0.017984   0.002085   8.626  < 2e-16 ***
metaboliserpoor  1.528570   0.341207   4.480 7.47e-06 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

    Null deviance: 148.9106  on 13  degrees of freedom
Residual deviance:   9.3554  on 11  degrees of freedom
AIC: 51.097

Number of Fisher Scoring iterations: 4
```
:::

- **Response distribution:** binomial (the number of patients with the reaction out of the number in each group).
- **Link function:** logit.
- **Final model formula:** `cbind(reaction, no_reaction) ~ dose_mg + metaboliser`.

A binomial GLM is appropriate because the response is a count of patients with the reaction out of a known total. The logit link keeps predicted probabilities between 0 and 1, which an ordinary linear regression would not guarantee.
::::

::::{dropdown} Question 3.2: associations
```r
# Convert the coefficients from log-odds to odds ratios
exp(coef(adr.mod))
```

| Explanatory variable | Direction | Statistical result | Odds ratio |
| --- | --- | --- | --- |
| Dose | Positive | Likelihood ratio = 125.7, p < 0.001 | 1.018 per mg, or about 1.20 per 10 mg |
| Poor metaboliser (compared with normal) | Positive | Likelihood ratio = 22.7, p < 0.001 | 4.6 |

The odds of an adverse reaction increase with dose and are higher in poor metabolisers. Odds ratios are not ratios of probabilities.
::::

::::{dropdown} Question 3.3: predicted probabilities
```r
new_data <- data.frame(dose_mg = 200, metaboliser = c("normal", "poor"))
new_data$probability <- predict(adr.mod, newdata = new_data, type = "response")
new_data
```

:::{dropdown} Show expected output
```text
  dose_mg metaboliser probability
1     200      normal   0.2810069
2     200        poor   0.6431581
```
:::

At 200 mg the estimated probability of an adverse reaction is **0.28 in normal metabolisers** and **0.64 in poor metabolisers**. Poor metabolisers have the higher estimated probability.
::::

::::{dropdown} Question 3.4: commands
The commands required are the `read.csv()`, `factor()`, `glm()`, `drop1()` and `update()` lines in 3.1 and the prediction code in 3.3. Remember `type = "response"`: without it, `predict()` returns values on the log-odds scale.
::::
