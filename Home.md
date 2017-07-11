# # Welcome to the Simple Linear-Regression wiki!


Simple Linear Regression Model is also called as Linear Regression Model or Regression or LM Model or Linear Model.  


## Getting Started  
Whats is Regression?  
Ans.In statistical modeling, regression analysis is a statistical process for estimating the relationships among variables. It includes many techniques for modeling and analyzing several variables, when the focus is on the relationship between a dependent variable and one or more independent variables (or 'predictors').  
Regression is nothing but the Prediction.  
**For Applying SLR,**  

* Data Type must be ***Numeric*** or ***Continuous***.  
* There should be ***One dependent variable and One independent variable***  

The Linear relation between two variables which is a relation between dependent and independent variable.  

***Note: In SLR the model can have only one dependent variable and one independent variable.***  

### SLR can be defined as,  

**Y = α + β(x)**  


Where ,
Y -> Dependent Variable  
α -> Constant  
β -> Coefficient  
x -> Independent Variable  

So here,  
* The variable Y is dependent on independent variable x.  
* Both variable must be Numeric & Continuous   
  
  
### SLR using R,
We create a relationship model using the lm() functions in R,  
  
**fit <- lm(formula=speed~dist,data=cars)**  
  
  
* Basically we are looking for R-squared measure just to see how close the data are to the fitted regression line. It is also known as the **coefficient of determination**. 
  
It is defined as, R-squared = Explained variation / Total variation  
  
Total variation = Explained variation + Unexplained variation  
  
#############Applying Simple linear regression model###########
> rm(list = ls()) 
> #Reading CSV File 
> library(readr)
> cars <- read_csv("~/Desktop/Data Science/cars.csv")
Parsed with column specification:
cols(
  X1 = col_integer(),
  speed = col_integer(),
  dist = col_integer()
)
Warning message:
Missing column names filled in: 'X1' [1] 
> #View imported Data
> #View(cars)
> #data(cars)
> head(cars)
# A tibble: 6 <U+00D7> 3
     X1 speed  dist
  <int> <int> <int>
1     1     4     2
2     2     4    10
3     3     7     4
4     4     7    22
5     5     8    16
6     6     9    10
> tail(cars)
# A tibble: 6 <U+00D7> 3
     X1 speed  dist
  <int> <int> <int>
1    45    23    54
2    46    24    70
3    47    24    92
4    48    24    93
5    49    24   120
6    50    25    85
> #Checking Number of Rows
> nrow(cars)
[1] 50
> #Checking Number of Columns
> ncol(cars)
[1] 3
> #Checking Column Names
> names(cars)
[1] "X1"    "speed" "dist" 
> # Renaming the column name
> #Colnames(cars)[colnames(cars)== "speed"] <- "speed"
> #names(cars)
> #Checking Summary(Mean, Mode, Median)
> summary(cars)
       X1            speed           dist       
 Min.   : 1.00   Min.   : 4.0   Min.   :  2.00  
 1st Qu.:13.25   1st Qu.:12.0   1st Qu.: 26.00  
 Median :25.50   Median :15.0   Median : 36.00  
 Mean   :25.50   Mean   :15.4   Mean   : 42.98  
 3rd Qu.:37.75   3rd Qu.:19.0   3rd Qu.: 56.00  
 Max.   :50.00   Max.   :25.0   Max.   :120.00  
> #Check missing values
> #is.na(cars)
> #is.na(cars$speed)
> #is.na(cars$dist)
> na.omit(cars)
# A tibble: 50 <U+00D7> 3
      X1 speed  dist
   <int> <int> <int>
1      1     4     2
2      2     4    10
3      3     7     4
4      4     7    22
5      5     8    16
6      6     9    10
7      7    10    18
8      8    10    26
9      9    10    34
10    10    11    17
# ... with 40 more rows
> #Check linear trend by ploting graph
> plot(cars$speed)
> plot(cars$dist,col="red")
> #Check outliers by ploting Box Plot Graph
> boxplot(cars$speed)
> boxplot(cars$dist)
> boxplot(cars,col=3)  
> 
> #Applying Linear Regression Model
> fit<-lm(speed~dist,cars)
> 
> #Checking Summary after applying Linear Regression to the Model
> summary(fit)

Call:
lm(formula = speed ~ dist, data = cars)

Residuals:
    Min      1Q  Median      3Q     Max 
-7.5293 -2.1550  0.3615  2.4377  6.4179 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  8.28391    0.87438   9.474 1.44e-12 ***
dist         0.16557    0.01749   9.464 1.49e-12 ***
---
Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Residual standard error: 3.156 on 48 degrees of freedom
Multiple R-squared:  0.6511,	Adjusted R-squared:  0.6438 
F-statistic: 89.57 on 1 and 48 DF,  p-value: 1.49e-12

> abline(fit)
> #Ploting Multiple graph
> par(mfrow=c(2,2))
> plot((fit))
````
![Simple Linear Regression Out put](https://github.com/soumyasethy/Linear-Regression/blob/master/Rplot.png)




