# BST 260 Final Project Analysis

## Research Question 1

**Research question:** Is participation in moderate or vigorous physical
activity associated with the odds of reporting trouble sleeping among US
adults aged 20–40?

**Source:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11960219/

### Data and exploratory analysis

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

         ID SurveyYr    Sex SexOrientation Age AgeDecade AgeMonths Race1 Race3
    1 51624  2009_10   male   Heterosexual  34     30-39       409 White  <NA>
    2 51624  2009_10   male   Heterosexual  34     30-39       409 White  <NA>
    3 51624  2009_10   male   Heterosexual  34     30-39       409 White  <NA>
    4 51625  2009_10   male           <NA>   4       0-9        49 Other  <NA>
    5 51630  2009_10 female   Heterosexual  49     40-49       596 White  <NA>
    6 51638  2009_10   male           <NA>   9       0-9       115 White  <NA>
         Education MaritalStatus    HHIncome HHIncomeMid Poverty HomeRooms HomeOwn
    1  High School       Married 25000-34999       30000    1.36         6     Own
    2  High School       Married 25000-34999       30000    1.36         6     Own
    3  High School       Married 25000-34999       30000    1.36         6     Own
    4         <NA>          <NA> 20000-24999       22500    1.07         9     Own
    5 Some College   LivePartner 35000-44999       40000    1.91         5    Rent
    6         <NA>          <NA> 75000-99999       87500    1.84         6    Rent
            Work Weight Length HeadCirc Height   BMI BMICatUnder20yrs   BMI_WHO
    1 NotWorking   87.4     NA       NA  164.7 32.22             <NA> 30.0_plus
    2 NotWorking   87.4     NA       NA  164.7 32.22             <NA> 30.0_plus
    3 NotWorking   87.4     NA       NA  164.7 32.22             <NA> 30.0_plus
    4       <NA>   17.0     NA       NA  105.4 15.30             <NA> 12.0_18.5
    5 NotWorking   86.7     NA       NA  168.4 30.57             <NA> 30.0_plus
    6       <NA>   29.8     NA       NA  133.1 16.82             <NA> 12.0_18.5
      Pulse BPSysAve BPDiaAve BPSys1 BPDia1 BPSys2 BPDia2 BPSys3 BPDia3
    1    70      113       85    114     88    114     88    112     82
    2    70      113       85    114     88    114     88    112     82
    3    70      113       85    114     88    114     88    112     82
    4    NA       NA       NA     NA     NA     NA     NA     NA     NA
    5    86      112       75    118     82    108     74    116     76
    6    82       86       47     84     50     84     50     88     44
      Testosterone DirectChol TotChol UrineVol1 UrineFlow1 UrineVol2 UrineFlow2
    1           NA       1.29    3.49       352         NA        NA         NA
    2           NA       1.29    3.49       352         NA        NA         NA
    3           NA       1.29    3.49       352         NA        NA         NA
    4           NA         NA      NA        NA         NA        NA         NA
    5           NA       1.16    6.70        77      0.094        NA         NA
    6           NA       1.34    4.86       123      1.538        NA         NA
      Diabetes DiabetesAge HealthGen DaysPhysHlthBad DaysMentHlthBad LittleInterest
    1       No          NA      Good               0              15           Most
    2       No          NA      Good               0              15           Most
    3       No          NA      Good               0              15           Most
    4       No          NA      <NA>              NA              NA           <NA>
    5       No          NA      Good               0              10        Several
    6       No          NA      <NA>              NA              NA           <NA>
      Depressed nPregnancies nBabies Age1stBaby SleepHrsNight SleepTrouble
    1   Several           NA      NA         NA             4          Yes
    2   Several           NA      NA         NA             4          Yes
    3   Several           NA      NA         NA             4          Yes
    4      <NA>           NA      NA         NA            NA         <NA>
    5   Several            2       2         27             8          Yes
    6      <NA>           NA      NA         NA            NA         <NA>
      PhysActive PhysActiveDays TVHrsDay CompHrsDay TVHrsDayChild CompHrsDayChild
    1         No             NA     <NA>       <NA>            NA              NA
    2         No             NA     <NA>       <NA>            NA              NA
    3         No             NA     <NA>       <NA>            NA              NA
    4       <NA>             NA     <NA>       <NA>             4               1
    5         No             NA     <NA>       <NA>            NA              NA
    6       <NA>             NA     <NA>       <NA>             5               0
      Alcohol12PlusYr AlcoholDay AlcoholYear SmokeNow Smoke100 Smoke100n SmokeAge
    1             Yes         NA           0       No      Yes    Smoker       18
    2             Yes         NA           0       No      Yes    Smoker       18
    3             Yes         NA           0       No      Yes    Smoker       18
    4            <NA>         NA          NA     <NA>     <NA>      <NA>       NA
    5             Yes          2          20      Yes      Yes    Smoker       38
    6            <NA>         NA          NA     <NA>     <NA>      <NA>       NA
      Marijuana AgeFirstMarij RegularMarij AgeRegMarij HardDrugs SexEver SexAge
    1       Yes            17           No          NA       Yes     Yes     16
    2       Yes            17           No          NA       Yes     Yes     16
    3       Yes            17           No          NA       Yes     Yes     16
    4      <NA>            NA         <NA>          NA      <NA>    <NA>     NA
    5       Yes            18           No          NA       Yes     Yes     12
    6      <NA>            NA         <NA>          NA      <NA>    <NA>     NA
      SexNumPartnLife SexNumPartYear SameSex PregnantNow Gender
    1               8              1      No        <NA>   male
    2               8              1      No        <NA>   male
    3               8              1      No        <NA>   male
    4              NA             NA    <NA>        <NA>   male
    5              10              1     Yes        <NA> female
    6              NA             NA    <NA>        <NA>   male

The NHANES dataset was loaded into R to obtain the demographic and
lifestyle variables for the analysis. Each observation represents an
individual participant.

### Define the study population

    [1] 2846   16

      Age PhysActive PhysActiveDays SleepTrouble Gender Race1      Education
    1  34         No             NA          Yes   male White    High School
    2  34         No             NA          Yes   male White    High School
    3  34         No             NA          Yes   male White    High School
    4  33         No             NA           No   male White    High School
    5  38         No             NA           No   male White   Some College
    6  36        Yes              2           No   male White 9 - 11th Grade
         HHIncome   BMI Height Weight SmokeNow Smoke100 AlcoholDay Alcohol12PlusYr
    1 25000-34999 32.22  164.7   87.4       No      Yes         NA             Yes
    2 25000-34999 32.22  164.7   87.4       No      Yes         NA             Yes
    3 25000-34999 32.22  164.7   87.4       No      Yes         NA             Yes
    4 25000-34999 28.54  181.3   93.8       No      Yes          3             Yes
    5 20000-24999 35.84  180.9  117.3     <NA>       No         NA              No
    6 65000-74999 25.95  174.7   79.2     <NA>       No         12             Yes
      AlcoholYear
    1           0
    2           0
    3           0
    4         104
    5           0
    6         104

The dataset is restricted to participants between the ages of 20 and 40
to match the target population specified in the research question. I
kept variables representing physical activity, trouble sleeping, and
potential confounders, including demographic characteristics,
socioeconomic status, BMI, smoking, and alcohol consumption. The
resulting dataset contains 2,846 participants.

### Assess missing data

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ lubridate 1.9.5     ✔ tibble    3.3.1
    ✔ purrr     1.2.2     ✔ tidyr     1.3.2
    ✔ readr     2.2.0
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

    # A tibble: 16 × 3
       Variable        Missing_N Missing_Percent
       <chr>               <int>           <dbl>
     1 Age                     0            0
     2 PhysActive              0            0
     3 PhysActiveDays       1355           47.6
     4 SleepTrouble            0            0
     5 Gender                  0            0
     6 Race1                   0            0
     7 Education               6            0.21
     8 HHIncome              237            8.33
     9 BMI                    16            0.56
    10 Height                 12            0.42
    11 Weight                 16            0.56
    12 SmokeNow             1722           60.5
    13 Smoke100                0            0
    14 AlcoholDay            829           29.1
    15 Alcohol12PlusYr       382           13.4
    16 AlcoholYear           602           21.2 

                Age      PhysActive  PhysActiveDays    SleepTrouble          Gender
                  0               0             458               0               0
              Race1       Education        HHIncome             BMI          Height
                  0               6             237              16              12
             Weight        SmokeNow        Smoke100      AlcoholDay Alcohol12PlusYr
                 16            1722               0             829             382
        AlcoholYear
                602 

    # A tibble: 1 × 4
      statistic    df p.value missing.patterns
          <dbl> <dbl>   <dbl>            <int>
    1     5406.   523       0               43

I assessed missing data across all variables included in the analysis.
For participants reporting no physical activity, missing values for the
number of physically active days were recoded to zero. I used the naniar
package to evaluate whether the missing data were MCAR (missing
completely at random, a very strong assumption). The test produced a
statistic of 1194.43 with 223 degrees of freedom and a p-value below
0.001. This suggests that the data may not be missing completely at
random (MCAR).

    # A tibble: 2 × 4
      PhysActive     n missing_days percent_missing
      <fct>      <int>        <int>           <dbl>
    1 No          1124            0             0
    2 Yes         1722          458            26.6

    # A tibble: 3 × 2
      SmokeNow     n
      <fct>    <int>
    1 No         422
    2 Yes        702
    3 <NA>      1722

      No  Yes <NA>
     422  702 1722 

       1    2    3    4    5    6    7    8    9   10   11   12   13   14   15   16
     461  543  312  197  122  164   43   47    6   40    4   46    3    1    8    5
      18   20   21   24   30   36   82 <NA>
       1    7    1    1    1    3    1  829 

I further examined missingness in physical activity days and smoking
status to better understand the sources of missing data. Among
participants reporting Yes for physical activity, 458 (26.60%) had
missing values, whereas participants reporting no physical activity had
no remaining missing values after recoding. I also observed that
`SmokeNow` had 1,722 missing observations. Next, I decided to look at
the skip coding to see whether this would reveal any patterns in the
missing data.

      Never smoker  Former smoker Current smoker           <NA>
              1722            422            702              0 

According to the NHANES documentation (accessed using ?NHANES),
`SmokeNow` is only collected from participants who report having smoked
at least 100 cigarettes during their lifetime (`Smoke100`). Participants
who report never having smoked 100 cigarettes are assigned missing
values for `SmokeNow` by design. To account for this skip pattern, I
combined `Smoke100` and `SmokeNow` to create a new categorical smoking
status variable: never smoker, former smoker, and current smoker. This
allows me to keep smoking history without treating structurally missing
values as missing observations.

    # A tibble: 6 × 2
      Education          n
      <fct>          <int>
    1 8th Grade        117
    2 9 - 11th Grade   340
    3 High School      568
    4 Some College    1037
    5 College Grad     778
    6 <NA>               6

      Age Gender Race1    HHIncome   BMI PhysActive SleepTrouble
    1  20   male White 45000-54999 22.25        Yes           No
    2  39   male Other 20000-24999 23.84         No           No

      Education_missing HHIncome_missing BMI_missing AlcoholDay_missing
    1                 6              237          16                829

    # A tibble: 2 × 6
      Missing     n mean_age percent_female percent_active percent_sleep_trouble
      <lgl>   <int>    <dbl>          <dbl>          <dbl>                 <dbl>
    1 FALSE    2609     30.1           49.8           61.5                  20.5
    2 TRUE      237     29.7           49.8           49.4                  11.0

    # A tibble: 2 × 6
      Missing     n mean_age percent_female percent_active percent_sleep_trouble
      <lgl>   <int>    <dbl>          <dbl>          <dbl>                 <dbl>
    1 FALSE    2830     30.1           49.7           60.6                  19.8
    2 TRUE       16     27.2           56.2           43.8                  18.8

    # A tibble: 2 × 6
      Missing     n mean_age percent_female percent_active percent_sleep_trouble
      <lgl>   <int>    <dbl>          <dbl>          <dbl>                 <dbl>
    1 FALSE    2017     29.8           45.7           64.7                  20.1
    2 TRUE      829     30.6           59.7           50.4                  18.9

      No  Yes <NA>
     453 2011  382 

       0    1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
     227   83   88   60   58   48   57   17   17    3   27    2  206    1    1   14
      20   24   28   30   32   36   48   52   56   60   64   65   72   80   84   90
      17  214    2    6    4   76   40  302    3   25    1    1   22    2    5    1
      96  100  104  108  120  138  144  156  168  180  183  200  208  220  240  260
       5    1  244    2    1    1    3  144    1    6    1    1   92    2    3   53
     312  364 <NA>
      10   44  602 

               AlcoholDay_Missing
    AlcoholYear FALSE TRUE <NA>
           0        0  227    0
           1       82    1    0
           2       88    0    0
           3       60    0    0
           4       58    0    0
           5       48    0    0
           6       57    0    0
           7       17    0    0
           8       17    0    0
           9        3    0    0
           10      27    0    0
           11       2    0    0
           12     206    0    0
           13       1    0    0
           14       1    0    0
           15      14    0    0
           20      17    0    0
           24     214    0    0
           28       2    0    0
           30       6    0    0
           32       4    0    0
           36      76    0    0
           48      40    0    0
           52     302    0    0
           56       3    0    0
           60      25    0    0
           64       1    0    0
           65       1    0    0
           72      22    0    0
           80       2    0    0
           84       5    0    0
           90       1    0    0
           96       5    0    0
           100      1    0    0
           104    244    0    0
           108      2    0    0
           120      1    0    0
           138      1    0    0
           144      3    0    0
           156    144    0    0
           168      1    0    0
           180      6    0    0
           183      1    0    0
           200      1    0    0
           208     92    0    0
           220      2    0    0
           240      3    0    0
           260     53    0    0
           312     10    0    0
           364     44    0    0
           <NA>     1  601    0

Missing data were observed in Education (6 observations), household
income (237 observations), BMI (16 observations), and alcohol
consumption (829 observations). Education and BMI had relatively little
missingness. Participants with missing household income were less likely
to report physical activity than those with observed income, meaning
that missingness may be associated with other observed variables.
Alcohol consumption had the greatest amount of missingness.

     SleepTrouble    PhysActive           Age        Gender         Race1
                0             0             0             0             0
        Education      HHIncome           BMI SmokingStatus
                6           237            16             0 

    [1] 2590

    [1] 91.00492

    # A tibble: 2 × 6
      Complete_Case     n mean_age percent_female percent_active
      <lgl>         <int>    <dbl>          <dbl>          <dbl>
    1 FALSE           256     29.5           48.4           49.2
    2 TRUE           2590     30.1           49.9           61.6
    # ℹ 1 more variable: percent_sleep_trouble <dbl>

The complete case analysis included 2,590 participants (91.0% of the
original sample of young adults 20-40), excluding 256 participants with
missing data for one or more covariates. Participants with incomplete
data had lower proportions reporting physical activity (49.2% vs. 61.6%)
and sleep trouble (11.3% vs. 20.6%) compared with complete cases. These
differences suggest potential selection bias and represent a potential
limitation for this analysis.

### Create the complete-case analysis dataset

    [1] 2590

      No  Yes
     994 1596 

      No  Yes
    2057  533 

            No  Yes
      No   785  209
      Yes 1272  324

                No      Yes
      No  78.97384 21.02616
      Yes 79.69925 20.30075

In the unadjusted comparison, 20.3% of physically active participants
reported trouble sleeping, compared with 21.0% of inactive participants.
The difference between groups suggests a weak association between
physical activity and sleep trouble. However, this comparison does not
account for potential confounding variables.

### Visualize sleep trouble by physical activity status

The following plot compares the percentage of participants reporting
trouble sleeping across physical activity groups. Exact binomial 95%
confidence intervals are included to show the uncertainty around each
group-specific estimate.

![](final-project_files/figure-html/unnamed-chunk-11-1.png)

### Fit the multivariable logistic regression model

    Call:
    glm(formula = SleepTrouble ~ PhysActive + Age + Gender + Race1 +
        Education + HHIncome + BMI + SmokingStatus, family = binomial,
        data = analysis_data)

    Coefficients:
                                 Estimate Std. Error z value Pr(>|z|)
    (Intercept)                 -1.651750   0.549376  -3.007 0.002642 **
    PhysActiveYes                0.067513   0.110593   0.610 0.541554
    Age                          0.010545   0.008854   1.191 0.233635
    Gendermale                  -0.540147   0.104198  -5.184 2.17e-07 ***
    Race1Hispanic               -0.333326   0.255695  -1.304 0.192367
    Race1Mexican                -0.674329   0.251883  -2.677 0.007425 **
    Race1White                   0.200706   0.160887   1.247 0.212214
    Race1Other                  -0.407751   0.249434  -1.635 0.102111
    Education9 - 11th Grade     -0.480698   0.329644  -1.458 0.144776
    EducationHigh School         0.031593   0.308756   0.102 0.918500
    EducationSome College       -0.030342   0.305815  -0.099 0.920966
    EducationCollege Grad       -0.117189   0.320256  -0.366 0.714423
    HHIncome 5000-9999          -0.343580   0.419067  -0.820 0.412292
    HHIncome10000-14999         -0.417179   0.346440  -1.204 0.228517
    HHIncome15000-19999         -0.261095   0.346811  -0.753 0.451543
    HHIncome20000-24999         -0.132667   0.336162  -0.395 0.693100
    HHIncome25000-34999         -0.130659   0.318308  -0.410 0.681455
    HHIncome35000-44999         -0.946186   0.350685  -2.698 0.006973 **
    HHIncome45000-54999         -0.843490   0.346191  -2.436 0.014831 *
    HHIncome55000-64999         -0.661524   0.355181  -1.862 0.062533 .
    HHIncome65000-74999         -0.475146   0.364566  -1.303 0.192467
    HHIncome75000-99999         -0.565320   0.327015  -1.729 0.083858 .
    HHIncomemore 99999          -0.351776   0.314765  -1.118 0.263746
    BMI                          0.012409   0.007191   1.726 0.084428 .
    SmokingStatusFormer smoker   0.519475   0.145267   3.576 0.000349 ***
    SmokingStatusCurrent smoker  0.894290   0.123299   7.253 4.08e-13 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 2633.1  on 2589  degrees of freedom
    Residual deviance: 2465.5  on 2564  degrees of freedom
    AIC: 2517.5

    Number of Fisher Scoring iterations: 4

    Waiting for profiling to be done...

                                       OR      2.5 %    97.5 %
    (Intercept)                 0.1917142 0.06427567 0.5554176
    PhysActiveYes               1.0698440 0.86198752 1.3300211
    Age                         1.0106010 0.99320059 1.0282924
    Gendermale                  0.5826625 0.47458685 0.7141354
    Race1Hispanic               0.7165364 0.42907948 1.1725268
    Race1Mexican                0.5094981 0.30745021 0.8276046
    Race1White                  1.2222653 0.89582385 1.6843882
    Race1Other                  0.6651447 0.40401799 1.0768136
    Education9 - 11th Grade     0.6183514 0.32758798 1.1995132
    EducationHigh School        1.0320974 0.57212701 1.9303228
    EducationSome College       0.9701136 0.54117328 1.8050151
    EducationCollege Grad       0.8894173 0.48168375 1.6992686
    HHIncome 5000-9999          0.7092270 0.30855529 1.6077103
    HHIncome10000-14999         0.6589032 0.33606184 1.3135994
    HHIncome15000-19999         0.7702077 0.39276353 1.5373204
    HHIncome20000-24999         0.8757569 0.45698374 1.7153638
    HHIncome25000-34999         0.8775173 0.47547801 1.6645223
    HHIncome35000-44999         0.3882188 0.19592305 0.7790391
    HHIncome45000-54999         0.4302064 0.21934836 0.8567179
    HHIncome55000-64999         0.5160644 0.25828889 1.0448209
    HHIncome65000-74999         0.6217944 0.30490053 1.2799419
    HHIncome75000-99999         0.5681781 0.30218259 1.0944890
    HHIncomemore 99999          0.7034377 0.38399310 1.3258445
    BMI                         1.0124861 0.99820593 1.0267774
    SmokingStatusFormer smoker  1.6811448 1.26103550 2.2297160
    SmokingStatusCurrent smoker 2.4455994 1.92049427 3.1147516

### Results and interpretation

The multivariable logistic regression found no statistically significant
association between physical activity and trouble sleeping after
adjustment for age, gender, race/ethnicity, education, household income,
BMI, and smoking status. Participants reporting physical activity had
1.07 times the adjusted odds of reporting trouble sleeping compared with
inactive participants (95% CI: 0.86–1.33, p = 0.542) according to these
sample data. Gender and smoking status were significantly associated
with sleep trouble, with males reporting lower odds and former and
current smokers reporting higher odds compared with each of their
reference groups. A limitation of this analysis is the use of
complete-case analysis to address missing data. Although 91.0% of
participants had complete data, those excluded were less likely to
report physical activity and trouble sleeping than those included in the
analysis. These differences suggest that the complete-case sample may
not fully represent the original study population, potentially
introducing selection bias and affecting the estimated association. The
MCAR test provided evidence against MCAR, but did not establish whether
the data were MAR or MNAR. Therefore, the potential for bias due to
missing data cannot be ruled out.

## Research Question 2: Firearm Legislative Actions Over Time and Across Regions

**Research question:** How does the likelihood that a recorded firearm
legislative action is restrictive rather than permissive vary over time
and across US census regions?

**Source:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11301056/

### Load and prepare the RAND firearm law data

    Attaching package: 'janitor'

    The following objects are masked from 'package:stats':

        chisq.test, fisher.test

    [1] 1902   23

     [1] "law_id"
     [2] "state"
     [3] "state_postal_abbreviation"
     [4] "fips_code"
     [5] "law_class_num"
     [6] "law_class"
     [7] "law_class_subtype"
     [8] "handguns_or_long_guns"
     [9] "effect"
    [10] "type_of_change"
    [11] "effective_date_note"
    [12] "effective_date_year"
    [13] "effective_date_month"
    [14] "effective_date_day"
    [15] "statutory_citation"
    [16] "content"
    [17] "supersession_date_year"
    [18] "supersession_date_month"
    [19] "supersession_date_day"
    [20] "age_for_minimum_age_laws"
    [21] "length_of_waiting_period_days_handguns"
    [22] "additional_context_and_notes"
    [23] "discrepancies"                         

    # A tibble: 6 × 23
      law_id state  state_postal_abbreviation fips_code law_class_num law_class
      <chr>  <chr>  <chr>                     <chr>     <chr>         <chr>
    1 AK1002 Alaska AK                        02        2             carrying a co…
    2 AK1003 Alaska AK                        02        2             carrying a co…
    3 AK1004 Alaska AK                        02        2             carrying a co…
    4 AK1005 Alaska AK                        02        3             castle doctri…
    5 AK1006 Alaska AK                        02        3             castle doctri…
    6 AK1009 Alaska AK                        02        7             minimum age
    # ℹ 17 more variables: law_class_subtype <chr>, handguns_or_long_guns <chr>,
    #   effect <chr>, type_of_change <chr>, effective_date_note <chr>,
    #   effective_date_year <dbl>, effective_date_month <dbl>,
    #   effective_date_day <dbl>, statutory_citation <chr>, content <chr>,
    #   supersession_date_year <dbl>, supersession_date_month <dbl>,
    #   supersession_date_day <dbl>, age_for_minimum_age_laws <dbl>,
    #   length_of_waiting_period_days_handguns <chr>, …

### Exploratory data analysis

     Permissive Restrictive
            440        1462 

    [1] 0

    Implement    Modify    Repeal  See note
         1428       407        65         2 

    [1] 51

    [1] 1813 2025

### Define census regions

    Northeast   Midwest     South      West
          408       399       580       515 

                  Northeast Midwest South West
      Permissive         61     106   162  111
      Restrictive       347     293   418  404

### Restrict the analysis period to 1970 onward

Because relatively few legislative actions were recorded in earlier
decades, I restricted the analysis to actions recorded in 1970 or later.
This provides a period with a larger number of observations.

    [1] 1607   26

    [1] 1970 2025

     Permissive Restrictive
            348        1259 

    Northeast   Midwest     South      West
          315       339       501       452 

### Describe restrictive legislative actions over time

    `geom_smooth()` using formula = 'y ~ x'

![](final-project_files/figure-html/unnamed-chunk-17-1.png)

    # A tibble: 4 × 4
      region    total_actions restrictive_actions percent_restrictive
      <fct>             <int>               <dbl>               <dbl>
    1 Northeast           315                 276                87.6
    2 Midwest             339                 254                74.9
    3 South               501                 362                72.3
    4 West                452                 367                81.2

### Fit the logistic regression model

I used logistic regression to examine whether calendar year and census
region are associated with the likelihood that a recorded legislative
action is restrictive rather than permissive.

    Loading required package: zoo

    Attaching package: 'zoo'

    The following objects are masked from 'package:base':

        as.Date, as.Date.numeric

    z test of coefficients:

                   Estimate Std. Error z value  Pr(>|z|)
    (Intercept)    1.958003   0.257778  7.5957 3.061e-14 ***
    year_decade   -0.041161   0.085857 -0.4794  0.631641
    regionMidwest -0.873110   0.338169 -2.5819  0.009827 **
    regionSouth   -1.007157   0.318094 -3.1662  0.001544 **
    regionWest    -0.497164   0.326859 -1.5210  0.128251
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

### Evaluate nonlinear time trends

I also considered whether the relationship between calendar year and the
likelihood of a restrictive legislative action was nonlinear. I compared
a model with a linear year effect to one using a natural spline.

    Analysis of Deviance Table

    Model 1: restrictive ~ year_decade + region
    Model 2: restrictive ~ ns(year, df = 3) + region
      Resid. Df Resid. Dev Df Deviance  Pr(>Chi)
    1      1602     1645.6
    2      1600     1571.8  2   73.829 < 2.2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

                 df      AIC
    model_linear  5 1655.583
    model_spline  7 1585.754

I used the likelihood ratio test and AIC to compare the nonlinear model
with the linear model.

### Final model and predicted probabilities

Because the spline model provided a better fit than the linear model, I
used it as the final model and calculated state-clustered standard
errors.

    z test of coefficients:

                      Estimate Std. Error z value  Pr(>|z|)
    (Intercept)        0.52326    0.46498  1.1253   0.26045
    ns(year, df = 3)1 -0.57695    0.43258 -1.3337   0.18229
    ns(year, df = 3)2  3.68332    0.76949  4.7867 1.695e-06 ***
    ns(year, df = 3)3 -0.03517    0.39445 -0.0892   0.92895
    regionMidwest     -0.92007    0.35762 -2.5727   0.01009 *
    regionSouth       -1.09720    0.35314 -3.1070   0.00189 **
    regionWest        -0.55496    0.35250 -1.5743   0.11541
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

I then generated predicted probabilities to visualize how the likelihood
of a restrictive legislative action changes over time across census
regions.

![](final-project_files/figure-html/unnamed-chunk-21-1.png)

    # A tibble: 6 × 4
      decade total_actions restrictive_actions percent_restrictive
       <dbl>         <int>               <dbl>               <dbl>
    1   1970           159                 102                64.2
    2   1980           118                  70                59.3
    3   1990           753                 673                89.4
    4   2000           168                 111                66.1
    5   2010           268                 200                74.6
    6   2020           141                 103                73.0

### Limitations

This analysis examines recorded firearm legislative actions rather than
the total number of firearm laws currently in effect. Therefore, the
results cannot establish whether states with more restrictive laws have
lower firearm mortality rates. Additionally, the number of recorded
legislative actions varies across years and states, and multiple actions
may come from the same state. State-clustered standard errors account
for potential correlation among actions within states, but differences
in the completeness of historical records may still affect the results.

### Results and interpretation

A nonlinear logistic regression model was used to examine the
association between calendar year, census region, and the likelihood
that a recorded firearm legislative action was restrictive rather than
permissive. The nonlinear model provided a better fit than the linear
model (likelihood ratio test p \< 0.001; AIC = 1,585.75 compared with
1,655.58).

Compared with the Northeast, the odds of a restrictive legislative
action were significantly lower in the Midwest (OR = 0.40, 95% CI:
0.20–0.80) and South (OR = 0.33, 95% CI: 0.17–0.67). The difference
between the West and Northeast was not statistically significant (OR =
0.57, 95% CI: 0.29–1.15). Predicted probabilities suggested that
restrictive actions became more likely between 1970 and 1990, decreased
through approximately 2010, and increased again afterward.

Overall, the results suggest that the likelihood of restrictive firearm
legislative actions varies nonlinearly over time and across census
regions. The Northeast had the highest predicted probability of
restrictive actions, while the Midwest and South had significantly lower
odds compared with the Northeast. These findings describe patterns among
recorded legislative actions and do not establish differences in the
total number of laws currently in effect or firearm mortality rates.
