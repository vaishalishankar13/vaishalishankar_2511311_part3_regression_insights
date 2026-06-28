# Task 3: Create Dummy Variables
created dummy variables for region like as shown below

Region      North    South    East

West      0    0    0

North      1    0    0

South      0    1    0

East      0    0    1

West is taken as reference variable and hence will not be included while running the regression test

created dummy variables for store type as shown below

Store Type	 |mall         |airport      |high_street

mall                1          0	          0

airport	             0          1           0

high street         0	      0           1

residential	        0	      0           0

residential is taken as reference variable


# Task 4: Run Simple Regression Models
For each simple regression model, document:
Regression equation-1

560777.3454 + 2.129575328*marketing_spend + error
R-squared

0.16724469112487(16.72%)

Coefficient
2.129575328

Intercept-
560777.3454 

P-value
2.48006151013601E-14

Business interpretation

Every ₹1 increase in marketing spend is associated with an average increase of 2.129575328 rupees in monthly sales.

Whether the variable appears useful

yes, the variable is significant as its p value < 0.05.

Regression equation-2

monthly sales=446410.5829+ 35.67803107*footfall+error

R-squared

0.736285340003311(73.63%)
Coefficient

35.67803107

Intercept-

446410.5829

P-value

4.75036150900547E-94

Business interpretation

Every 1 montly vistor count increase is associated with an average increase of 35.678 rupees in monthly sales.

Whether the variable appears useful
yes, the variable is significant as its p value < 0.05.

# Task 5: Run Multiple Regression Model
regression model equation- 

monthly_sales=91266.05941+28984.87294*mall_dummy+39962.02772*airport_dummy+17557.64176*high_street_dummy+1.162601232*marketing_spend+28.94277952*footfall+2636.16658*staff_count+
3100.115083*inventory_availability_pct+error

R-squared=0.82(82%)

82% of variation in the monthly sales is explained by this model.

Intercept

coefficient=91266.05

p value=0.035

Predicted monthly_sales for a Residential store with 0 other inputs.

coefficients

mall_dummy=28984.87

p-value=0.000023

Mall stores earn 28984 rupees monthly more than Residential stores keeping other variables constant.


airport_dummy=39962.027

p-value=0.0000319

Airport stores earn 39962 rupees monthly more than Residential stores keeping other variables constant.

high_street_dummy=17557.64

p-value=0.00416

High Street stores earn 17557 more than Residential.


marketing_spend=1.16260123199203

p-value=1.325E-17

Every 1 rupee spend increases sales by 1.16

footfall=28.942

p-value=6.1478E-26

Every 1 monthly additional visitor increases sales by 28.

staff_count=2636.166

p-value=0.0388

Every additional staff member increases sales by 2636.

inventory_availability_pct=3100.115

p-value=1.0958E-10

Every 1 % increase in inventory increases sales by 3100

All have positive direction and hence lead to increase in sales

No variables are hard to interpret

# Task 8: Write Model Equations
Simple regression equations
model1

monthly_sales=560777.3454 + 2.129575328*marketing_spend + error

model2-

monthly sales=446410.5829+ 35.67803107*footfall+error

Multiple regression equation

monthly_sales=91266.05941+28984.87294*mall_dummy+39962.02772*airport_dummy+17557.64176*high_street_dummy+1.162601232*marketing_spend+28.94277952*footfall+2636.16658*staff_count+
3100.115083*inventory_availability_pct+error

Explanation of each coefficient

model1-Every ₹1 increase in marketing spend is associated with an average increase of 2.129575328 rupees in monthly sales.

model2-

Every 1 montly vistor count increase is associated with an average increase of 35.678 rupees in monthly sales.

mutiple regression model-

Already explained in Task 4

Explanation of dummy variables-no dummy variable used for simple regression

For multiple regression dummy variable is used for store type for mall, airport and high street.

Reference category used
residential store type is used as reference(Store type) 

Final model selected-mutiple regression model

monthly_sales=91266.05941+28984.87294*mall_dummy+39962.02772*airport_dummy+17557.64176*high_street_dummy+1.162601232*marketing_spend+28.94277952*footfall+2636.16658*staff_count+
3100.115083*inventory_availability_pct+error

Reason for selecting the final model

It explains 82% of variance is monthly sales and is highly significant at alpa=0.05 with p value for model being 4.85945791314957E-113 which is extremely small.

