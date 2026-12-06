# Time Series Analysis of Cushing Crude Oil Inventories

STAT 370 Applied Time Series project by **Salaar Khan** and **Youssef Sabry** (2026).

The study asks whether the history of weekly crude oil inventories at Cushing, Oklahoma, can be used to forecast future weekly inventory levels, and whether AR, MA, or ARMA models improve one-week-ahead forecasts relative to a no-change benchmark.

The knitted report is in [`report/Time_Series_Analysis_of_Cushing_Crude_Oil_Inventories.pdf`](report/Time_Series_Analysis_of_Cushing_Crude_Oil_Inventories.pdf).

## Data

Weekly ending stocks of crude oil at Cushing, excluding the Strategic Petroleum Reserve, from the U.S. Energy Information Administration (EIA, 2026), originally reported in thousands of barrels and converted to millions of barrels. The series has **1,178 weekly observations from April 9, 2004, to October 30, 2026**. The original EIA workbook is [`data/cushing_inventory.xlsx`](data/cushing_inventory.xlsx) (37 KB).

Inventories range from **11.7 million barrels** at the start of the sample to a peak of **69.4 million barrels** on April 7, 2017, and end the sample at **27.3 million barrels**. The level is nonstationary; the weekly changes fluctuate around a mean of about zero (0.01 million barrels per week), with a standard deviation of **1.24 million barrels**.

## Methods

The inventory series is first differenced to obtain weekly changes. The sample ACF and PACF of the changes are used to identify candidate AR, MA, and ARMA models. Models are estimated by maximum likelihood on a training sample, residuals are checked (including Ljung–Box tests), and one-week-ahead forecast accuracy is compared with a no-change benchmark on a held-out test sample of **252 weeks**, from January 7, 2022, to October 30, 2026. Accuracy is measured by RMSE and MAE, in millions of barrels.

## Key results

An AR(2) model for the weekly changes was selected as the main model. Estimated on the training sample, the fitted equation is

ΔX̂_t = 0.359 ΔX_{t−1} + 0.207 ΔX_{t−2}.

The AR(2) and ARMA(1,1) models had essentially the same training AIC (both 2785.7) and residual SD (both 1.087), and both fit better than AR(1) (AIC 2824.0). AR(2) was preferred because it is the model indicated by the PACF.

![Weekly Cushing inventories and a 13-week moving average](figures/fig1_inventory_levels.png)

On the test sample, all three models beat the no-change benchmark, but they differed very little from one another:

| Model | RMSE | MAE | RMSE reduction vs benchmark |
| --- | ---: | ---: | ---: |
| No-change benchmark | 1.215 | 0.966 | 0.0% |
| AR(1) | 1.072 | 0.838 | 11.8% |
| AR(2) | 1.069 | 0.837 | 12.0% |
| ARMA(1,1) | 1.070 | 0.839 | 11.9% |

The AR(2) model reduced one-week-ahead RMSE by **12.0%** (1.07 vs 1.22 million barrels) and MAE by **13.4%** (0.84 vs 0.97). It was closer to the actual inventory level than the benchmark in **60.3%** of the test weeks. The improvement is consistent but modest: the typical forecast error remains above one million barrels per week.

![AR(2) one-week-ahead forecasts versus actual weekly changes](figures/fig10_ar2_forecasts.png)

The Ljung–Box *p*-value for the AR(2) residuals was 0.056, close to 5%, so a small amount of residual dependence may remain, and the variance of weekly changes is not constant over time. Neither of these affects the point-forecast comparison that the hypothesis concerns.

## How to reproduce

From the `analysis/` directory, after installing `rmarkdown`, `readxl`, and `ggplot2`:

```r
rmarkdown::render("Cushing_Time_Series_Report.Rmd")
```

The R Markdown file is the script that produced the report (see the note below on how that was confirmed). The only edit relative to the original file is the default data path, which now points to `../data/cushing_inventory.xlsx`.
