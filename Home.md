# # Welcome to the Simple Linear-Regression wiki!

********Simple Linear Regression Model******** is also called as Linear Regression Model or Regression or LM Model or Linear Model.
Whats is Regression?
Ans.Regression is nothing but the Prediction.

For Applying SLR, 
* Data Type must be Numeric or Continuous.
* There should be One dependent variable and One independent variable

The Linear relation between two variables which is a relation between dependent and independent variable.

Note: 
In SLR the model can have only one dependent variable and one independent variable.

### ### SLR can be defined as,
********Y = α + β(x)********  
![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Linear_regression.svg/400px-Linear_regression.svg.png)

Where ,  
Y -> Dependent Variable  
α -> Constant  
β -> Coefficient  
x -> Independent Variable  

So here,  
The variable Y is dependent on independent variable x.  
Both variable must be Numeric & Continuous  
**We use # for commenting code.**

````  
> #############Applying Simple linear regression model###########
> rm(list = ls()) 
> #Reading CSV File 
> library(readr)
> cars <- read_csv("~/Desktop/Data Science/LR_car_sales.csv")
Parsed with column specification:
cols(
  manufact = col_character(),
  model = col_character(),
  sales = col_double(),
  resale = col_double(),
  type = col_integer(),
  price = col_double(),
  engine_s = col_double(),
  horsepow = col_integer(),
  wheelbas = col_double(),
  width = col_double(),
  length = col_double(),
  curb_wgt = col_double(),
  fuel_cap = col_double(),
  mpg = col_double()
)
> #View imported Data
> #View(cars)
> #data(cars)
> head(cars)
# A tibble: 6 <U+00D7> 14
  manufact   model  sales resale  type price engine_s horsepow wheelbas width length
     <chr>   <chr>  <dbl>  <dbl> <int> <dbl>    <dbl>    <int>    <dbl> <dbl>  <dbl>
1    Acura Integra 16.919 16.360     0 21.50      1.8      140    101.2  67.3  172.4
2    Acura      TL 39.384 19.875     0 28.40      3.2      225    108.1  70.3  192.9
3    Acura      CL 14.114 18.225     0    NA      3.2      225    106.9  70.6  192.0
4    Acura      RL  8.588 29.725     0 42.00      3.5      210    114.6  71.4  196.6
5     Audi      A4 20.397 22.255     0 23.99      1.8      150    102.6  68.2  178.0
6     Audi      A6 18.780 23.555     0 33.95      2.8      200    108.7  76.1  192.0
# ... with 3 more variables: curb_wgt <dbl>, fuel_cap <dbl>, mpg <dbl>
> tail(cars)
# A tibble: 6 <U+00D7> 14
  manufact model  sales resale  type price engine_s horsepow wheelbas width length curb_wgt
     <chr> <chr>  <dbl>  <dbl> <int> <dbl>    <dbl>    <int>    <dbl> <dbl>  <dbl>    <dbl>
1    Volvo   S40 16.957     NA     0  23.4      1.9      160    100.5  67.6  176.6    2.998
2    Volvo   V40  3.545     NA     0  24.4      1.9      160    100.5  67.6  176.6    3.042
3    Volvo   S70 15.245     NA     0  27.5      2.4      168    104.9  69.3  185.9    3.208
4    Volvo   V70 17.531     NA     0  28.8      2.4      168    104.9  69.3  186.2    3.259
5    Volvo   C70  3.493     NA     0  45.5      2.3      236    104.9  71.5  185.7    3.601
6    Volvo   S80 18.969     NA     0  36.0      2.9      201    109.9  72.1  189.8    3.600
# ... with 2 more variables: fuel_cap <dbl>, mpg <dbl>
> #Checking Number of Rows
> nrow(cars)
[1] 157
> #Checking Number of Columns
> ncol(cars)
[1] 14
> #Checking Column Names
> names(cars)
 [1] "manufact" "model"    "sales"    "resale"   "type"     "price"    "engine_s" "horsepow"
 [9] "wheelbas" "width"    "length"   "curb_wgt" "fuel_cap" "mpg"
````








