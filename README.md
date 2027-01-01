# Multinational-E-commerce- Retail-Customer-Segmentation-with-Association-Rule-Mining-(RFM Analysis)-and-Data-Mining-(K-Means Clustering)-using-SQL-and-Python
 

## Abstract
Online enterprises strive to achieve a competitive advantage and improve customer satisfaction by employing market segmentation. This strategy enables them to customize their marketing efforts and provide individualized experiences to different customer groups who share common characteristics. With the expansion of e-commerce, handling substantial customer data and dealing with the lack of face-to-face interaction present distinctive obstacles, underscoring the importance of advanced segmentation methods in thriving within the digital environment.
The objective of this project analyzes the lifetime value of customers of a multinational e-commerce retail store by employing RFM Analysis and K-Means clustering techniques.

## Methodology 
RFM analysis, an association rule mining technique is a customer segmentation approach extensively employed in marketing and analytics to categorize customers based on their transactional patterns. Representing Recency, Frequency, and Monetary value, RFM assesses customers in terms of the time since their last purchase, how frequently they make purchases, and the total monetary value of their transactions. By scrutinizing these three dimensions, businesses can discern specific customer segments, such as high-value and loyal patrons, potentially at-risk customers, or those requiring reengagement. This method empowers marketers to fine-tune their strategies, enabling the delivery of personalized and targeted campaigns to diverse customer segments. The ultimate goal is to enhance customer satisfaction and optimize the effectiveness of marketing efforts by tailoring approaches to different customer behaviors.

RFM analysis is frequently combined with K-Means Clustering which is a data mining technique for customer segmentation, leveraging the complementary strengths of both methods. While RFM analysis illuminates customer behavior using recency, frequency, and monetary metrics as a foundation, K-Means Clustering enhances this approach by systematically grouping similar customers. By employing the algorithm to categorize customers into clusters based on their RFM attributes, businesses gain a more sophisticated understanding of patterns and trends within each group. This synergistic integration delivers a nuanced and data-driven segmentation, allowing marketers to refine strategies with greater precision according to the unique characteristics and needs of each customer cluster. The amalgamation of RFM analysis and K-Means Clustering thus optimizes the overall efficacy of customer segmentation, offering a comprehensive and actionable framework for targeted marketing initiatives.

The data used for the analysis is sourced from the UCI website: https://archive.ics.uci.edu/dataset/502/online+retail+ii
The dataset was a CRMS data of a UK-based registered non-online retail that captures all its transactions between 01/12/2010 to 09/12/2011. 

## Description of the Dataset

The dataset has nine columns namely Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country, and Amount. The Customer ID is Nominal with a 5-digit integral number that uniquely identifies each customer. The Date is Numeric and shows the day, month, year, and time when each transaction was recorded. The Description shows the name of the product.

## Data Pre-processing

The dataset is visualized in table 1 below showing the nine columns and some rows. The dataset has a total of 47128 rows as shown in the output of the sql query.

![Original project visual](images/image_23.png)

*Table 1*

![Original project visual](images/image_17.png)

### Missing Values

Before the dataset could be used for customer segmentation, the dataset has to be clean. As the first cleaning process, missing values were checked for and the result indicated there were 17331 missing values in the data set as shown in the output below.

![Original project visual](images/image_07.png)

### Checking Data Type

In addition, the data types were checked to ensure it matches with the data types intended to be used for this work.  Date was found to be an object and was therefore transformed to a date format as shown in the output below.

The chart in Figure 1 below shows the list of twenty most sold products of the business. White Hanging Heart-Light holder is the most sold product and Alarm Clock Bakelike Green is the least sold product.

![Original project visual](images/image_29.png)

*Figure 1*

## Geographical Segmentation of the Customers

![Original project visual](images/image_01.png)

![Original project visual](images/image_21.png)

## Behavioral Segmentation of the Customers

### RFM Analysis

RFM analysis requires the creation of three measures or scores namely recency, frequency, and monetary value, which together show the value of a customer. The customers are then segmented based on their scores for recency, frequency, and monetary value.

Recency measures how recent the transaction was, and the most recent date was stored as the value of Recency. Frequency measures how many times a customer has transacted, and Monetary value measures the value of the item the customer acquires.

The SQL query below was used to create the variables Recency, Frequency and Monetary Value. All invoice numbers that contain the letter “C” showing cancelled transactions were dropped and the invoices with zero price were also dropped. The SQL query shown below:

Table 2

![Original project visual](images/image_08.png)

![Original project visual](images/image_04.png)

#### Creating a Date Variable to Record Recency, a Snapshot Date, and the Estimation of Days Passed

A date variable was created to record the recency and a snapshot date which is a day after the most recent date was computed. The values for the Recency are in a date format and has to be transformed to a digit that represents the time difference between the starting date of the transaction and the date the analysis is meant to cover. For this reason, a snapshot date is created, which is the date the analysis is meant to cover, and the start date is subtracted from it to obtain the days passed. This gives the exact time span in the dataset the analysis is meant to cover.  The snapshot date is shown below.

![Original project visual](images/image_24.png)

#### Aggregating Data by Each Customer

Data is aggregated by each customer after obtaining the time passed per each customer. This is shown in table 3 below.

*Table 3*

![Original project visual](images/image_18.png)

#### Definition of RFM Levels Using NTILE

The SQL command below, NTILE was used to partition the rows into 4 groups. Each member is assigned a level that is numbered starting from 1. The first NTILE grouping divided the data into 4 and was ordered by Recency and the group members were named as rfm_recency. The second NTILE grouping divided the data into 4 and was ordered by Frequency and the group members were named as rfm_frequency. The third NTILE grouping divided the data into 4 and was ordered by Monetary Value and the group members were named as rfm_monetary. The result of the NTILE is shown in table 4 below.

![Original project visual](images/image_12.png)

*Table 4*

![Original project visual](images/image_30.png)

#### Assigning Segments to Customers Based on Their RFM Levels

The range of values for RFM Levels that determines which segment a customer belongs is provided by business’ industry experts.

Customers whose rfm_recency is greater than or equal to 4, their rfm_frequency is greater than or equal to 4 and their rfm_monetary Value is greater than or equal to 4 are assigned the segment of Best Customers.

Customers whose rfm_recency is greater than or equal to 3, their rfm_frequency is greater than or equal to 3 and their rfm_monetary Value is greater than or equal to 3 are assigned the segment of Loyal Customers.

Customers whose rfm_recency is greater than or equal to 3, their rfm_frequency is greater than or equal to 1 and their rfm_monetary Value is greater than or equal to 2 are assigned the segment of Potential Loyalist Customers.

Customers whose rfm_recency is greater than or equal to 3, their rfm_frequency is greater than or equal to 1 and their rfm_monetary Value is greater than or equal to 1 are assigned the segment of Promising Customers.

Customers whose rfm_recency is greater than or equal to 2, their rfm_frequency is greater than or equal to 2 and their rfm_monetary Value is greater than or equal to 2 are assigned the segment of Customers Needing Attention.

Customers whose rfm_recency is greater than or equal to 1, their rfm_frequency is greater than or equal to 2 and their rfm_monetary Value is greater than or equal to 2 are assigned the segment of At-Risk Customers.

Customers whose rfm_recency is greater than or equal to 1, their rfm_frequency is greater than or equal to 1 and their rfm_monetary Value is greater than or equal to 2 are assigned the segment of Hibernating Customers.

The result of the segmentation is shown in Figure 5 and Figure 2 below.

*Table 5*

![Original project visual](images/image_02.png)

#### Segment Totals

![Original project visual](images/image_25.png)

![Original project visual](images/image_19.png)

*Figure 2*

### Implementation of K-Means Clustering

The RFM analysis provides useful insight on the segments of customers a business has and helps management and marketing department to come up with business solutions targeted at a customer segment.

However, designing packages for all segments of customers where there are many of them can result in a large cost to the business. The solution to this problem is to have a reasonable number of segments that is cost effective to work with and the same time profit maximizing.

The K-Means clustering algorithm can resolve this problem. The algorithm works by assigning data points to clusters and putting data points that are closer to each other in a cluster. The algorithm requires the specification of the number of clusters that are needed, and it selects data points equal the number of clusters as its centroids and continues to add closer data points to it to form a cluster. The centroids are recomputed, and process is reiterated until the data points cannot be moved again. The algorithm takes into consideration the distance between the data points and the inter-cluster distances in assigning data points to clusters to ensure there is no overlapping between the clusters.

The K-Means algorithm requires the specification of the number of clusters the datapoints should be

clustered into. A way to determine the right number of clusters to use for this algorithm is using the

Elbow Method. The Elbow Method identifies the number of clusters(K) by fitting the model with a range

of values for K. The points that inflect on the curve show that number of K is a good fit for the model.

The points are annotated with a dashed line chart. The scoring parameter metric is set to Distortion by

default. Distortion calculates the sum of squared distances from each point to the center it is assigned.

The Distortion score reveals suitable the value of K.

K-Means clustering work if the dataset is normally distributed and has a mean 0 and variance 1. The algorithm also requires all missing values to be dropped.

#### Checking the Mean and Standard Deviation of the Dataset

The data was standardized using the standardscaler function scaler = StandardScaler (). After the standardization it is asserted that it has a mean of 0 and a variance of 1 and the result is shown in Figure 3 below.

![Original project visual](images/image_09.png)

#### Checking the Distribution of the Dataset

##### Distribution of the Dataset Before Normalization

From the Distribution Analysis in Figure 4 below, the Recency and Monetary Value have longer tail on the right side and the Frequency has longer tail on the left, which shows they are all not normally distributed.

A view at the distribution of the Recency shows the distribution is skewed to the left which means customers with higher Recency are fewer compared to those with lower Recency as shown in Figure 2. The Distribution of Monetary Value shows the distribution is skewed to the left which means customers with lower Monetary Value are fewer compared to those with higher Monetary Value as shown in Figure 3. The Distribution of Frequency shows the distribution is skewed to the left which means that customers with lower Frequency are many compared to those with higher Frequency as shown in Figure 2

*Figure 3*

#### Normalization of the Dataset

Because K-Means clustering works with only normally distributed data and the non-linear data will require normalization, the SciPy.stats.boxcox() function is used to transform the non-linear distribution to achieve a normal distribution. The normal distribution follows the Pareto Principle which assumes that 80% of the output comes from the 20% of all causes. That is, the best comes from the top 20%. The transformation after the boxcox makes the data now look bell-shaped and normally distributed as shown in Figure 5 below.

![Original project visual](images/image_31.png)

*Figure 4*

#### Determining the Number of Clusters for K-Means

To determine the number of clusters to use, the Elbow method was used. The number of clusters obtained using this method was 3 as shown in Figure 5 below with K=3.

![Original project visual](images/image_05.png)

#### Outcome of the K-Means Clustering and Analysis of the Clusters

Cluster 1 had the highest number of customers followed by Cluster 0 and Cluster 2 as shown in figure 6 below. In summary, Cluster 0 had 293 Customer 1Ds, Cluster 1 had 358 Customer IDs and Cluster 2 had 279 Customer ID as show in table 7 below.

*Table 6*

![Original project visual](images/image_27.png)

*Table 7*

![Original project visual](images/image_20.png)

#### List of Customers and Their Segments Based on Recency, Frequency, and Monetary Value

Table 7 below is the outcome of the customer segmentation showing Customer IDs and their segments/ clusters and the table can be queried for which segment an individual customer belongs to.

*Table 8*

![Original project visual](images/image_14.png)

#### The Value and Behavior of a Customer

The snake plot is used to show the value of customers in the three clusters identified with the K-Means across Recency of transactions, Frequency of purchases and the Monetary Value. From the snake plot in figure 5 below, customers in Cluster 0 had the highest Recency, the second highest Monetary Value and a very low frequency.

Customers in Cluster 1 had the second highest Recency, the highest Monetary Value, and the highest Frequency. Customers in Cluster 2 had the lowest Recency and Monetary Value as well as a very low Frequency.

![Original project visual](images/image_32.png)

*Figure 5*


### Proposed marketing strategy based on K-Means Clustering/ Segmentation
The behavioral pattern of customers in cluster/ segment 0 shows they are new customers. They had purchased a lot of products recently and they are moderately high spenders and the number of times they have transacted with the business was low. For this segment, the Marketing Department must come up with customer retention strategies like promotions in the form of a membership card with discounts, after-sales delivery and sending the adverts for new products or ones they have not bought yet. Market basket analysis could be used to identify the products such segment of customers buys together.

Customers in cluster 2 had low recency, very high monetary value, and very high frequency. Per the behavioral pattern of these customers, they have not been purchasing a lot of products like they use to do although this group of customers use to be the business’ largest spender group. They used to make a lot of purchases in the past. The Marketing Department must be concerned about this group of customers because the business has been losing them recently. They are either unhappy with the services or have found a better offer from a competitor. There is the need for the Marketing Department to carry out a competitor survey, especially about pricing of products and offers from the competitors.

Customers in cluster 1 had the lowest recency, monetary value, and frequency. This means their purchase of products is declining recently, they are a low-income group or spender and have not purchased a lot of products from the business. This behavior is best suited for a risky customer. The Marketing Department must not spend a lot of resources to attract more such customers and should not have to sell on credit to them or a hire purchase because they are low-income group and do not want to spend much on those types of products.


# Data Mart Design – Multinational E-commerce Retail Store

## Overview of the mart design

This project designs a data mart to support the new business requirement of the online retail store to become a multinational online retail business, selling to customers in different countries. The data mart design begun with analysing the existing data captured in the  Customer Relationship Management System (CRMS) of the enterprise and then modifying the previous database and adding the new data requirements.


The original CRMS dataset contains nine fields:

- Invoice Number
- Stock Code
- Description
- Quantity
- Invoice Date
- Price
- Customer ID
- Country
- Amount

The project identifies additional information needed for analysis and introduces **Currency** and **Promotion** as dimensions/attributes in the proposed data mart.

## Data mart design

The proposed model contains a central **Sales** fact table and the following dimensions:

| Table | Main attributes described in the project |
|---|---|
| **Sales (fact table)** | Invoice Number, Price, Quantity, and foreign keys linking to the dimensions |
| **Product** | Stock Code, Description |
| **Date** | Date ID, Date, Day, Month, Quarter, Year |
| **Customer** | Customer ID, Customer Name, Customer Address, Customer Email, Customer Phone Number |
| **Country** | Country Code, Country Name |
| **Currency** | Currency ID, Currency Name, Currency Exchange Rate, Currency Conversion |
| **Promotion** | Promotion ID, Promotion Name, Start Date, End Date, Discount Percentage, Promotion Type, Target Audience, Promotion Channel, Product Categories |

The Sales table is the fact table because it stores the sales information to be analyzed and links to the dimension tables through their keys. In the logical ERD, the dimension keys are represented as foreign keys in Sales, while Invoice Number is shown as the Sales primary key.

## Entity relationship diagrams

### Figure 6 – Conceptual ERD

![Figure 6 – Conceptual ERD](images/figure-6-conceptual-erd.png)

### Figure 7 – Logical ERD

![Figure 7 – Logical ERD](images/figure-7-logical-erd.png)

### Figure 8 – Sales fact table

![Figure 8 – Sales fact table](images/figure-8-sales-fact-table.png)

## Business questions supported by the data mart

The proposed data mart is intended to support analysis across the following areas:

1. **Sales analysis:** total sales by product category and period, highest-revenue products, sales by product and country, average order value, and sales trends.
2. **Customer insights:** top-spending customers, new versus returning customer behavior, customer retention by country, and customer purchase activity.
3. **Date analysis:** sales trends over time, sales by day or month, and product seasonality.
4. **Product performance:** highest- and lowest-selling products, inventory turnover, and slow-moving or overstocked products.
5. **Country-based insights:** top-selling products by country, the impact of exchange-rate changes, and sales growth by country.
6. **Promotion analysis:** promotion ROI, redemption rates, effective promotion channels, and the impact of promotion duration.
7. **Cross-functional analysis:** promotion performance by product category, customer location and promotion response, and seasonal buying behavior.
8. **Financial reporting:** revenue and profit by year and quarter, currency effects on financial results, and financial statements for a selected period.




