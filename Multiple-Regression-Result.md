## Introduction & Preprocessing
For this week's exercise, I chose 2 explanatory variables (Internet Use Rate & Income per Person) and 1 response variable (Life Expectancy). For the preprocessing part, I put all the relevant variables into a new dataframe called 'df', then conducted the centering of Income per Person & Internet Use Rate values and also put them into 'df'. 

After that, I called ```df[["IPP", "IUR"]].describe()``` to get important values for measures of central tendency and measures of variation.

![Explanatory variable description](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/IPP_IUR_describe.png)

## Seaborn Regression Plots

## OLS Regression Summary

For the regression model fit, 4 different formulas are set, each of them lead to a different result.
```
reg1 = smf.ols('LE ~ IUR_c', data=df).fit()
reg2 = smf.ols('LE ~ np.log(IUR)', data=df).fit()
reg3 = smf.ols('LE ~ IUR_c + I(IUR_c**2)', data=df).fit()
reg4 = smf.ols('LE  ~ IUR_c + I(IUR_c**2) + IPP_c', 
               data=df).fit()
```
While

## QQ-Plot

## Standardized residuals for all observations

## Leverage plot

## What do these plots reveal about the regression model?