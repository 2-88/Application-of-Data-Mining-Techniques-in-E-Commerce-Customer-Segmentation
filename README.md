# Multinational-E-commerce- Retail-Customer-Segmentation-with-Association-Rule-Mining-(RFM Analysis)-and-Data-Mining-(K-Means Clustering)-using-SQL-and-Python
 

## Abstract
Online enterprises strive to achieve a competitive advantage and improve customer satisfaction by employing market segmentation. This strategy enables them to customize their marketing efforts and provide individualized experiences to different customer groups who share common characteristics. With the expansion of e-commerce, handling substantial customer data and dealing with the lack of face-to-face interaction present distinctive obstacles, underscoring the importance of advanced segmentation methods in thriving within the digital environment.
The objective of this project analyzes the lifetime value of customers of a multinational e-commerce retail store by employing RFM Analysis and K-Means clustering techniques.

## 

## Project Objective
The project aimed to analyze the lifetime value of customers of a UK-registered online retail business over a defined transaction period. 
It also examined the customer data collected by the business to assessed its suitability for supporting business intelligence. 
It also evaluated the enterprise's data requirements for scaling its operations into a multinational online retail business. This provided the foundation for designing a data mart to support customer and business performance analysis.


## Methodology 
RFM Analysis and K-Means Clustering were the techniques used to segment the customers. RFM analysis, an association rule mining technique is a customer segmentation approach extensively employed in marketing and analytics to categorize customers based on their transactional patterns. Representing Recency, Frequency, and Monetary value, RFM assesses customers in terms of the time since their last purchase, how frequently they make purchases, and the total monetary value of their transactions. By scrutinizing these three dimensions, businesses can discern specific customer segments, such as high-value and loyal patrons, potentially at-risk customers, or those requiring re-engagement. This method empowers marketers to fine-tune their strategies, enabling the delivery of personalized and targeted campaigns to diverse customer segments. The ultimate goal is to enhance customer satisfaction and optimize the effectiveness of marketing efforts by tailoring approaches to different customer behaviors.

RFM analysis is frequently combined with K-Means Clustering, which is a data mining technique for customer segmentation, leveraging the complementary strengths of both methods. While RFM analysis illuminates customer behavior using recency, frequency, and monetary metrics as a foundation, K-Means Clustering enhances this approach by systematically grouping similar customers. By employing the algorithm to categorize customers into clusters based on their RFM attributes, businesses gain a more sophisticated understanding of patterns and trends within each group. This synergistic integration delivers a nuanced and data-driven segmentation, allowing marketers to refine strategies with greater precision according to the unique characteristics and needs of each customer cluster. The amalgamation of RFM analysis and K-Means Clustering thus optimizes the overall efficacy of customer segmentation, offering a comprehensive and actionable framework for targeted marketing initiatives.

A data mart was designed to support the frequent queries of the Sales Department of the multinational online retail store base on the information in the CRMS data provided.

The online enterprise's customer data was sourced from the UCI website: https://archive.ics.uci.edu/dataset/502/online+retail+ii. It captured all its transactions between 01/12/2010 to 09/12/2011. 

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


## Analysis of the CRMS data and identification of entities
The table gives a picture of what data was capture by the retail store's CRMS. The information captured in the CRMS were Invoice Number, Stock Code, Description, Quantity, Invoice Date, Price, Customer ID, Country, and Amount. This data is not sufficient to support a broader analysis of a multinational online retail business as there are other useful dimensions and attributes of sales that were not captured in the CRMS. 

|Entity Name | Entity Attribute | Entity Domain|
|---------| ----------| ---------|
|Sales	|Invoice Number	|Unique Identifier|
|	|Description|	Text|
|	|Price|	Currency|
|	|Quantity|	Numeric|
|	|Stock Code|	Unique Identifier|
|	|Invoice Date|	Date|
|	|Customer ID|	Unique Identifier|
|	|Country|	Text|
|	|Amount|	Currency|
|Product|	Stock Code|	Unique Identifier|
|	|Description|	Text|
|Date|	Date ID|	Unique Identifier|
|	|Date|	Date|
|	|Day|	Text|
|	|Month|	Text|
|	|Quarter|	Text|
|	|Year|	Numeric|
|Customer|	Customer ID|	Unique Identifier|
|	|Customer Name|	Text|
|	|Customer Email|	Text|
|	|Address|	Text|
|Country|	Country Code|	Unique Identifier|
|	|Country Name|	Text|
|Promotion|	Promotion ID|	Unique Identifier|
|	|Promotion Name|	Text|
|	|Start Date|	Date|
|	|End Date|	Date|
|	|Discount Percentage|	Numeric|
|	|Discount Percentage|	Numeric|
|	|Promotion Type|	Text|
|	|Target Audience|	Text|
|	|Pomotion Channel|	Text|
|	|Product Categories|	Text|


## Conceptual ERD
Figure 8 below is the conceptual ERD of the multinational online retail store. In this ERD, 0..* represents zero to many relationship, 0..1 represents zero to one relationship, 1..* represents one to many relationship, 1..1 represents one to one relationship, *...1 represents many to one relationship and *..* represents many to many relationship.
 
![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(5).png)

Explanation to the Conceptual ERD:
A customer is associated with one or more sales and each sales record is for a particular customer.
Each sale has one or more products and zero or more of a product is present in a one sales.
Many Sales is done on a certain date and a date is associated with many sales.
A single sale involves one currency, and one currency is used for many sales.
Each sale is from a specific country and a country can have zero or more sales at a given time.
A sale zero or more promotions and many promotions can be associated with a particular sale.

## Logical ERD
The Figure below is the logical ERD for the conceptual ERD above.  “PK” denotes the primary keys and “FK” denotes the foreign keys.
 
![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(6).png)

Explanation to the Logical ERD:
From the above logical ERD, Customer ID is the primary key for Customer table, Country Code is the primary key for Country table, Date ID is the primary key for Date table, Currency ID is the primary key for Currency table, Promotion ID is the primary key for Promotion table and Stock Code is the primary key for Product table.
All the afore-mentioned keys are captured as foreign keys in the Sales table. The primary key to the Sales table is the invoice number.

## Fact Table
The sales table stores the most relevant information the business wants to keep and analyze to gain insight. The sales table is the most relevant information for the business and is therefore the fact table. It has the primary keys of all the dimensions as its foreign keys and can be queried to obtain sales information with respect to all the dimensions. Thus, sales can be analyzed with respect to customer, product, country, date, or currency. 

   **Fact Table: Sales**
|Entity Name | Entity Attribute | Entity Domain|	
|---------| ----------| ---------|
|Sales|Invoice Number|A unique identifier for each invoice|
|      |Description|A brief description of the purchased items|
|     |Price: The price per unit of the item|
|	|Quantity| The quantity of items purchased|
|	|StockCode| A unique identifier for each product|
|	|InvoiceDate| The date when the invoice was generated|
|	|CustomerID| A unique identifier for each customer|
|	|Country| The country where the customer is located|

**Dimensions Table**
 |Entity Name | Entity Attribute | Entity Domain|	  
|---------| ----------| ---------|	
|Product Dimension|	StockCode|A unique identifier for each product|
|	|Description| A detailed description of the product|
|Date Dimension	|DateKey| A unique identifier for each date|
|	|Date| The date in YYYY-MM-DD format|
|	|Day: The day of the week (e.g., Monday, Tuesday)|
|	|Month| The month (e.g., January, February)|
|	|Quarter: The quarter of the year|
|	|Year| The year|
|Customer Dimension	|CustomerID| A unique identifier for each customer|
|         |CustomerName| The name of the customer|
|	|CustomerEmail| The email address of the customer|
|	|Address| The customer's address|
|	|Phone Number| The customer's phone number|
|Country Dimension	|Country Code| A unique identifier for each country|
|	|Country Name| The name of the country|
|Promotion Dimension	|Promotion ID| A unique identifier for each promotion|
|        |Promotion Name| It provides the name or title of the promotion|
|	|Start Date| Date|
|	|End Date| Date|
|	|Discount Percentage| The amount by which the product's price is reduced during the promotion|
|	|Promotion Type| The type or category of the promotion, such as a seasonal sale, flash sale, discount code, or other promotion types|
|	|Target Audience| The intended audience or customer segment for the promotion. It may include values like "Best Customers," "Loyal Customers,” “Potential Customers," or other specific segments|
|	|Promotion Channel| The marketing channel or platform through which the promotion is offered|
|	|Product Categories| Information about the product categories or specific products included in the promotion|
|Currency Dimension|Currency ID| A unique identifier for each currency|
|      |Currency Name| The name of the currency, for example, "United States Dollar" , "Euro" and so on|
|       |Currency Exchange Rate| The exchange rate of the currency, which represents how much of one currency is equivalent to another|
|       |Currency Conversion| This attribute describes the mechanism or formula used to convert one currency to another|

 
###  Sales Fact ERD:

![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(7).png)


## Data Definition Language (DDL) statements to create the proposed data mart 
Below are the DDL statements to create the proposed data mart 
**Fact Table	**
### CREATE TABLE Sales (
    InvoiceNumber TEXT PRIMARY KEY,
    Description TEXT,
    Price REAL,
    Quantity INTEGER,
    StockCode TEXT,
    InvoiceDate DATE,
    CustomerID INTEGER,
    CountryID TEXT,
    PromotionID INTEGER,
    CurrencyCode INTEGER,
    Amount REAL
);
### CREATE TABLE Product (
    StockCode TEXT PRIMARY KEY,
    Description TEXT
);

### CREATE TABLE Date (
    DateKey INTEGER PRIMARY KEY,
    Date DATE,
    Day TEXT,
    Month TEXT,
    Quarter TEXT,
    Year INTEGER
);
### CREATE TABLE Customer (
    CustomerID INTEGER PRIMARY KEY,
    CustomerName TEXT,
    CustomerEmail TEXT,
    Address TEXT,
    PhoneNumber TEXT
);
### CREATE TABLE Country (
    CountryCode TEXT PRIMARY KEY,
    CountryName TEXT
);
### CREATE TABLE Promotion (
    PromotionID INTEGER PRIMARY KEY,
    PromotionName TEXT,
    StartDate DATE,
    EndDate DATE,
    DiscountPercentage REAL,
    PromotionType TEXT,
    TargetAudience TEXT,
    PromotionChannel TEXT,
    ProductCategories TEXT
);
### CREATE TABLE IF NOT EXISTS Currency (
    CurrencyID INTEGER PRIMARY KEY,
    CurrencyCode TEXT NOT NULL UNIQUE,
    CurrencyName TEXT NOT NULL,
    CurrencyExchangeRate REAL NOT NULL,
    CurrencyConversion TEXT NOT NULL
);

 
## Supported Queries of the Designed Data Mart
Below is the list of queries that can be support by the designed data mart
1. Sales Analysis:

1.1. What were the total sales for a specific product category in each time?

1.2. Which products had the highest sales revenue in the last quarter?

1.3. How do sales vary by product description and country?

1.4. What is the average order value for each country?

1.5. Can you identify trends in sales over the past year?

2. Customer Insights:

2.1. Who are the top-spending customers, and what products do they buy?

2.2. How does customer purchasing behavior differ between new and returning customers?

2.3. What is the customer retention rate for each country?

2.4. Which customers have made the most purchases in the last month?

3. Date Analysis:

3.1. What were the sales trends for a specific product over a specific number of years, for instance, the last five years?

3.2. How do sales vary by day of the week or month?

3.3. What is the seasonality of product sales?

4. Product Performance:

4.1. Which products have the highest and lowest sales quantities?

4.2. What is the inventory turnover rate for each product category?

4.3. Can you identify slow-moving or overstocked products?

5. Country-Based Insights:

5.1. What are the top-selling products in each country?

5.2. How do exchange rate fluctuations impact sales revenue in different countries?

5.3. Which countries have the highest and lowest sales growth rates?

6. Promotion Analysis:

6.1. What is the ROI for specific promotions in terms of revenue and profit?

6.2. Which promotions had the highest redemption rates?

6.3. Can you identify the most effective promotion channels for driving sales?

6.4. How does the duration of a promotion impact its effectiveness?

7. Cross-Functional Analysis:

7.1. How do promotions affect sales for different product categories?

7.2. What is the correlation between customer location and their response to promotions?

7.3. Does the time of year (season) affect customer buying behavior?

8. Financial Reporting:

8.1. What is the total revenue and profit for each year and quarter?

8.2. How do currency fluctuations impact financial results?

8.3. Can you generate a balance sheet or income statement for a specific year or quarter?

## Implementation of the data mart and visualization of query results with Tableau
Some of the queries listed above were answered using designed data mart with only five rows of randomly generated data that fit the data mart. The queries and outcomes are shown below:
### What were the total sales for a specific product category?
#### Using the SQL query:
SELECT SUM(s.Price * s.Quantity) AS TotalSales
FROM Sales s
INNER JOIN Product p ON s.StockCode = p.StockCode
WHERE (p.Description = 'Hand Warmer Scotty Dog Design'
OR p.Description = 'Hand Warmer Union Jack'
OR p.Description = 'White Hanging Heart T-Light Holder'
OR p.Description = 'Hand Warmer Owl Design');

#### The output of the query:
 ![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(8).png)

### Which products had the highest sales revenue in Q1 in the year 2023?
#### Using the SQL query:
SELECT p.Description, SUM(s.Price * s.Quantity) AS TotalRevenue
FROM Sales s
INNER JOIN Product p ON s.StockCode = p.StockCode
INNER JOIN Date d ON s.InvoiceDate = d.Date
WHERE d.Year = '2023'
AND d.Quarter = 'Q1'
GROUP BY p.Description
ORDER BY TotalRevenue DESC;
#### The output of the query:
|Product Description | Total Revenue | 
|---------| ----------| 
|Hand Warmer Scotty Dog Design|	87.92|
|White Hanging Heart T-Light Holder|	79.96|
|Hand Warmer Union Jack|	31.98|
|Hand Warmer Owl Design|	24.99|

 ![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(9).png)
 
The output as above revealed that Hand Warmer Scotty Dog Design contributed the most to revenue in the first quarter and Hand Warmer Owl Design was the least contributor to revenue in the first quarter. 
 
### What are the top-selling products in each country?
#### Using the SQL query:
SELECT
p.Description AS ProductDescription,
s.Country,
SUM(s.Price * s.Quantity) AS TotalSales
FROM Sales s
INNER JOIN Product p ON s.StockCode = p.StockCode
GROUP BY ProductDescription, Country
ORDER BY TotalSales DESC;
#### The output of the query:
![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(10).png)

The output as shown in the figure above indicated that Whit Hanging Heart T- Light was the most sold product in United Kingdom. Hand Warmer Union Jack was the most sold product in Canada. Hand Warmer Scotty Dog Design was the most sold product in both Denmark and United States of America and Hand Warmer Owl Design was the most sold product in France.

### Which customers have made the most amount of purchases in January?
#### Using the SQL query:
SELECT
c.CustomerName,
SUM(s.Price * s.Quantity) AS TotalSalesAmount
FROM Sales s
INNER JOIN Customer c ON s.CustomerID = c.CustomerID
INNER JOIN Date d ON s.InvoiceDate = d.Date
WHERE strftime('%Y-%m', d.Date) = '2023-01'
GROUP BY c.CustomerName
ORDER BY TotalSalesAmount DESC;

#### The output of the query:
As shown below, the output of the query showed that Customer C contributed the highest revenue to the business representing 79.76 of the total revenue realized in January 2023. Customer D contributed the least to the total revenue in January 2013 with 24.99. 

|Customer Name | Total Sales | 
|---------| ----------| 
|Customer C|	79.96|
|Customer E|	54.95|
|Customer A|	32.97|
|Customer B|	31.98|
|Customer D|	24.99|

![](https://github.com/2-88/Data-Mart-Design-and-Implementation-of-OLAP-Queries-with-SQL/blob/main/Screenshot%20(11).png)
