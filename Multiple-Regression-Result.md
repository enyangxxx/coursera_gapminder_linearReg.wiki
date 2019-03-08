## Introduction & Preprocessing
For this week's exercise, I chose 2 explanatory variables (Internet Use Rate & Income per Person) and 1 response variable (Life Expectancy). For the preprocessing part, I put all the relevant variables into a new dataframe called 'df', then conducted the centering of Income per Person & Internet Use Rate values and also put them into 'df'. 

After that, I called ```df[["IPP", "IUR"]].describe()``` to get important values for measures of central tendency and measures of variation.

![Explanatory variable description](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/IPP_IUR_describe.png)

## Seaborn Regression Plots

For the regression plots, I tried 3 different variations. Let's start with the first one, a simple linear scatterplot (Order = 1 by default):

![Linear Regression Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/regplot_1order.png)

Here we can see a linear plot to describe the association between Internet Use Rate and Life Expectancy, obviously not the best way to describe the given data, because a linear regression in this manner would exceed reasonable limit of life expectancy. Also the existing data shows a curve, which the lineare regression plot does not fit very well, which brings us to the second approach, a polynomial plot with order = 2:

![Polynomial Regression Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/regplo_2order.png)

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