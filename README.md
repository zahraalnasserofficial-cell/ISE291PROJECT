# Hotel Booking Cancellation Prediction ISE291 PROJECT
## Project Objectives
**Research question:** Can booking details known at reservation time predict whether a hotel booking will be canceled?
- **Why it matters:** Cancellations disrupt room allocation, staffing, pricing, and revenue forecasts. About 37% of bookings in the data were canceled, roughly 1 in 3.
- **Who it matters to:** Revenue managers, reservation and front-office teams, and operations managers.
- **Decision it informs:** Which high-risk bookings should receive a deposit requirement, a confirmation call, or an overbooking buffer.

## Methodology
1. **Data Discovery:** Defined the problem, objectives, and selected the Hotel Booking Demand dataset.
2. **Data Quality Assessment:** Checked variable types, missing values, duplicates, inconsistencies, and outliers using IQR method and boxplots.
3. **Data Preparation:** Filled missing values, removed inconsistent or extreme records, addded 5 new features, and dropped 5 columns to prevent data leakage.
4. **Exploratory Data Analysis:** Used univariate, bivariate, and multivariate visualizations to identify factors linked to cancellation.
5. **Model Planning:** Framed the task as binary classification and used a stratified 80/20 train/test split with one hot encoding.
6. **Model Building:** Trained Decision Tree, Random Forest, and AdaBoost classifiers.
7. **Evaluation:** Compared models using 3-fold stratified cross-validation, accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.

## Key Findings
- **Lead time is the strongest signal:** canceled bookings had a median lead time of about 110 days, compared with 45 days for kept bookings.
- **Deposit type matters:** Non Refund bookings were canceled almost 100% of the time, compared with about 28% for No Deposit.
- **High-risk segments:** Groups had the highest cancellation rate, and City Hotel canceled more than Resort Hotel (42% vs 28%).
- **Committed guests:** guests with special requests or parking requests canceled less often.
- **Price is not the driver:** the average daily rate was similar for canceled and kept bookings.
- **Best model:** Random Forest achieved 88.97% accuracy, 84.28% F1-score, and 95.77% ROC-AUC on the test set.
- **Lesson:** accuracy alone can mislead. AdaBoost reached 75% accuracy but caught only 33% of cancellations.
# Team
-Aljouri
-Noor
