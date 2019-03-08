# OLS Regression Summary

For the regression model fit, 4 different formulas are set, each of them lead to a different result.
```
reg1 = smf.ols('LE ~ IUR_c', data=df).fit()
reg2 = smf.ols('LE ~ np.log(IUR)', data=df).fit()
```

# QQ-Plot

# Standardized residuals for all observations

# Leverage plot

# What do these plots reveal about the regression model?