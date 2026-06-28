colums-mall_dummy|airport_dummy|high_street_dummy|marketing_spend	footfall|staff_count|inventory_availability_pct|monthly_sales	predicted_sales|residual


records with highest positive residuals	
							
shared in residuals_preview screenshot

Records with most negative residuals

shared in residuals_preview screenshot


5.Residuals represent the unexplained portion of the sales—the gap between the actual sales and what predicted sales.

Large Positive Residuals (Actual > Predicted):These stores are overperformers. The model predicted them to sell a certain amount based on their footfall,marketing spend ,staff count,store_type and inventory but they did significantly better.

Large Negative Residuals (Actual < Predicted): These stores are Under-performers. They have the footfall, the inventory, and the marketing, but they are failing to convert that into the sales the model predicts.

Because the average residuals for all four categories (Airport, High Street, Mall, and Residential) are effectively zero, it means your model is perfectly unbiased.

No systematic error: If the model were "over-predicting" (being too optimistic), you would see a large negative number for those store types.

No systematic error: If the model were "under-predicting" (being too pessimistic), you would see a large positive number.

6.Because the average residuals for all four categories (Airport, High Street, Mall, and Residential) are effectively zero, it means your model is perfectly unbiased.Since there is no large negative  average residuls across any store. It is not over-predicting.

Since we also donot see large positive average residuals across differnt store types, the model is not under-predicting as well.

Since the residuals are balanced, if a specific store is still showing a large individual residual, that is a sign of an individual store-level issue.