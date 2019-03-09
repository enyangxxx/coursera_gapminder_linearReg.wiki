## Introduction & Preprocessing

For this week's exercise, I chose 2 explanatory variables (Internet Use Rate & Income per Person) and 1 response variable (Life Expectancy). For the preprocessing part, I put all the relevant variables into a new dataframe called 'df', then conducted the centering of Income per Person & Internet Use Rate values and also put them into 'df'. 

After that, I called ```df[["IPP", "IUR"]].describe()``` to get important values for measures of central tendency and measures of variation.

![Explanatory variable description](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/IPP_IUR_describe.png)

## Seaborn Regression Plots

For the regression plots, I tried 3 different variations. Let's start with the first one, a simple linear scatterplot (Order = 1 by default):

![Linear Regression Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/regplot_1order.png)

Here we can see a linear plot to describe the association between Internet Use Rate and Life Expectancy, obviously not the best way to describe the given data, because a linear regression in this manner would exceed reasonable limit of life expectancy. Also the existing data shows a curve, which the lineare regression plot does not fit very well, which brings us to the second approach, a polynomial plot with order = 2:

![Polynomial Regression Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/regplo_2order.png)

Unlike the linear plot, the polynomial regression plot is describing the data in a better manner by using the quadratic function. For 0 < x < 100, the polynomial plot shows a graph where the slope is descending when x is converging 80 and then the curve falls. That is an arguable aspect whether y should follow the graph of quadratic function and fall again or better converge a certain maximum of y-value. For the later case, we have the last regression plot:

![Log Regression Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/regplot_logx.png)

The graph here looks very similar to the second plot, but the difference to that is the usage of logarithm function. By resetting the order to 1 again and enabling the log for x, the graph starts with a strong slope, which weakens more and more till the graph converges the maximum of ca. 80. That would mean that the graph will not fall again unlike the graph of quadratic function. In my opinion, this is probably the more realistic plot to describe the association between the two variables.

## OLS Regression Summary

For the regression model fit, 4 different formulas are set, each of them lead to a different result. While the first model is based on linear regression for centered Internet Use Rate, the second model includes logarithm of non-centered Internet Use Rate values. The last two models are for polynomial regressions, especially the last model is considering multiple (2) explanatory variables.

### Linear Regression Model fit:
```
reg1 = smf.ols('LE ~ IUR_c', data=df).fit()
```
![Linear Regression Model fit](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/linear_fit.png)

### Logarithm Regression Model fit:
```
reg2 = smf.ols('LE ~ np.log(IUR)', data=df).fit()
```
![Logarithm Regression Model fit](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/log_fit.png)

### Polynomial Regression Model fit with 1 variable:
```
reg3 = smf.ols('LE ~ IUR_c + I(IUR_c**2)', data=df).fit()
```
![Polynomial Regression Model fit with One Variable](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/polynomial_fit_one_variable.png)

### Polynomial Regression Model fit with 2 variables:
```
reg4 = smf.ols('LE  ~ IUR_c + I(IUR_c**2) + IPP_c', 
               data=df).fit()
```
![Polynomial Regression Model fit with two variables](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/polynomial_fit_two_variables.png)

By comparisons of the 4 summaries, you can see that the R-squared value is greater in polynomial regression model than in linear regression models, which confirms my previous assumption in the Seaborn Regression Plot section. The greatest R-squared value is shown in the polynomial regression model with 2 variables (0.653). 

If you have a more detailed look on the last model: The coefficients for the explanatory variables are not big values, but the intercept (73,62). It is the life expectancy value when Internet Use Rate and Income per Person are at their means. As we know that p-value < 0.05 is likely to be a meaningful addition to the model, all explanatory variables seem to be statistically significant enough to be considered.

Furthermore, we can see that the coefficient of centered Income per person is 0,0003, which indicates a very small positive association in this model. The 95% confidence interval shows that coefficient value for centered Income per person is most likely ca. 0. The standard deviation/error is also a very small number (8.79e-05). It does not mean at all that this variable is useless or even a confounding variable, otherwise the p-value would show value greater than 0,05.

## QQ-Plot
![QQ-Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/qqplot.png)
"As we know that the easiest way to evaluate the residuals is to graph them, we can use a qq-plot to evaluate the assumption that the residuals from our regression model are normally distributed." (Source: Python Lesson 4) In the plot above, we can see the linear regression line in red and also recognize that the residuals of our model are generally follow the red line, but are not perfectly normally distributed. That means that other variables could be considered to improve our model and the observed curvilinearity.

## Standardized residuals for all observations
![Residual Pearson Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/resid_pearson_plot.png)

## Leverage plot
![Leverage Plot](https://github.com/enyangxxx/coursera_gapminder_linearReg/blob/master/wikiFiles/week3/leverage_plot.png)

## What do these plots reveal about the regression model?
