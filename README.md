# Credit-Card-Customer-Segmentation
**Overview**
This project focuses on segmenting credit card holders into distinct groups based on their usage behavior. By identifying these segments, a bank can derive targeted marketing strategies and improve customer relationship management.

Dataset
The dataset summarizes the usage behavior of approximately 9,000 active credit card holders during the last 6 months. Key features include:

Balance: Amount left in the account.

Purchases: Amount of purchases made.

Cash Advance: "Cash in advance" given by the user.

Credit Limit: Limit of Credit Card for the user.

Payments: Amount of Payment done by user.

**Project Workflow:**
Data Preprocessing: Handling missing values and scaling features (StandardScaler/MinMaxScaler) which is crucial for clustering.

Dimensionality Reduction: Used PCA (Principal Component Analysis) to visualize clusters in 2D/3D.

Clustering Algorithm: Implemented K-Means Clustering.

Finding Optimal K: Used the Elbow Method and Silhouette Score to determine the best number of clusters.

**Insights & Results**
            
Cluster 0 (The Big Spenders):

Cluster 1 (Cash Advance Users): 

Cluster 2 (The Average Joes): 

Cluster 3 (One-Off Purchasers): 

Cluster 4 (Inactive/Low Spend): 


<img width="974" height="621" alt="image" src="https://github.com/user-attachments/assets/67da6976-54ff-4968-a2b8-8cbdf49bcc7e" />








