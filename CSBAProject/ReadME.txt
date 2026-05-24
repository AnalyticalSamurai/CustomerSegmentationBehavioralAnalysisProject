Customer Segmentation and Behavioral Analysis Project


Project Overview
Businesses often struggle to target their marketing effectively because they treat all customers the same way. This project uses machine learning to automatically group online retail customers based on their actual shopping behavior, enabling personalized marketing strategies.


The Data
The dataset consists of real transaction data from an online retailer. Before building the model, I transformed raw transaction rows into an RFM Model (Recency, Frequency, Monetary value) to analyze customer patterns:
   Recency: How many days ago was their last purchase?
   Frequency: How many times did they buy something?
   Monetary: How much total money did they spend?


 Machine Learning Approach
1. Data Cleaning: Removed missing values, duplicates, and invalid negative transactions (returns).
2. Feature Scaling: Standardized the RFM values using `StandardScaler` so differences in measurement scales wouldn't distort the algorithm.
3. Clustering: Applied the K-Means Algorithm to divide the customer base into 3 distinct, actionable segments.
4. Dimensionality Reduction: Used PCA (Principal Component Analysis) to simplify the 3D data into a 2D space for easy plotting.


 Visualizing the Customer Segments
The resulting plot clearly shows how the algorithm successfully grouped the customers into separate behavioral clusters:




 Key Business Insights & Marketing Strategies
By looking at the average traits of each group, I assigned business identities to the numbers:






   Cluster 0 (Loyal Champions): Shopped very recently, buy frequently, and spend the most. 
       Strategy: Invite to a VIP loyalty rewards program and offer early access to new products.
   Cluster 1 (Occasional Buyers): Moderate spenders who buy every few months. 
       Strategy: Send seasonal discount triggers and product recommendations based on past purchases to increase frequency.
   Cluster 2 (At-Risk / Lapsed Customers): Haven't bought anything in a long time and have low overall spend. 
       Strategy: Trigger an automated "We Miss You" email campaign offering a heavy discount to win them back.


  Tools & Technologies Used
   Python (Core logic)
   Pandas (Data cleaning and aggregation)
   Scikit-Learn (K-Means, StandardScaler, PCA)
   Matplotlib / Seaborn (Data visualization)