# Power BI DAX Reference Guide: Christmas Retail Sales \& Marketing Analysis

This document contains all **Calculated Columns** and **DAX Measures** required to answer the business questions in the *Christmas Retail Sales and Marketing Analysis* project.

> Best Practice Reminder for Your Mentee: Create a dedicated blank measure table (via Home > Enter Data, named \_Measures) to store all DAX measures cleanly, organized into display folders by topic (e.g., \*01\_Core Sales\*, \*02\_Promotions\*, \*03\_Fulfillment\*, \*04\_Returns \& Disposal\*, \*05\_Product Margins\*).



## Part 1: Calculated Columns (Row-Level Context)

Create these calculated columns on their respective tables before writing measures.

### 1\. Order Line Table

*Note: Confirm on sample rows whether Line Revenue in $ already accounts for Line Discount in $ ((Quantity \* Unti Price) - Line Discount in $). Assuming Line Revenue in $ is net line sales:*

dax
Line Profit = 
'Order Line'\[Line Revenue in $] - 'Order Line'\[Line Cost in $]


*(Note the spelling of 'Order Line'\[Unti Price] in the source schema if referenced directly.)*

### 2\. Fulfillment Table

Flags whether a completed shipment arrived after its promised date, and calculates the delay duration in days:

dax
Is Late Shipment = 
IF(
    NOT ISBLANK('Fulfillment'\[Delivery Date]) 
        \&\& 'Fulfillment'\[Delivery Date] > 'Fulfillment'\[Promised Date],
    1,
    0
)


dax
Days Late = 
IF(
    'Fulfillment'\[Is Late Shipment] = 1,
    DATEDIFF('Fulfillment'\[Promised Date], 'Fulfillment'\[Delivery Date], DAY),
    0
)


dax
Fulfillment Status Group = 
SWITCH(
    TRUE(),
    ISBLANK('Fulfillment'\[Delivery Date]), "In Transit / Undelivered",
    'Fulfillment'\[Delivery Date] > 'Fulfillment'\[Promised Date], "Late",
    "On Time"
)


### 3\. Returns Table

Brings in the original product cost for disposed items and flags disposal rows cleanly (adjust text strings like "Disposed" or "Scrap" to match your exact Disposition column values):

dax
Is Disposed = 
IF(
    'Returns'\[Disposition] IN { "Disposed", "Dispose", "Scrap", "Damaged - Discard" },
    1,
    0
)


dax
Returned Item Cost = 
RELATED('Order Line'\[Line Cost in $])


*(Fallback if Order Line relationship is inactive or partial returns exist: LOOKUPVALUE('Product'\[Standard Cost], 'Product'\[Product ID], RELATED('Order Line'\[Product ID])))*

dax
Disposal Total Loss Row = 
IF(
    'Returns'\[Is Disposed] = 1,
    'Returns'\[Refund in $] 
        + 'Returns'\[Return Ship Cost in $] 
        + 'Returns'\[Returned Item Cost] 
        - 'Returns'\[Restock Fee in $],
    0
)




## Part 2: Core Base Measures

Build foundational measures first so complex KPIs can reference them cleanly.

dax
Total Revenue = 
SUM('Order Line'\[Line Revenue in $])


dax
Total Cost = 
SUM('Order Line'\[Line Cost in $])


dax
Total Discount = 
SUM('Order Line'\[Line Discount in $])


dax
Total Gross Profit = 
SUM('Order Line'\[Line Profit])


dax
Gross Profit Margin % = 
DIVIDE(\[Total Gross Profit], \[Total Revenue], 0)


dax
Total Orders = 
DISTINCTCOUNT('Order Header'\[Order ID])


dax
Total Order Lines = 
COUNTROWS('Order Line')


dax
Total Units Sold = 
SUM('Order Line'\[Quantity])


dax
Average Order Value (AOV) = 
DIVIDE(\[Total Revenue], \[Total Orders], 0)




## Part 3: Question-Specific DAX Measures

### Question 1: Which holiday promotions performed best in terms of budget execution and overall profit?

Because Promotion has a 1:\* relationship with Order Header, aggregating Planned Budget in $ directly over Promotion avoids duplicate counting across orders.

dax
Promo Planned Budget = 
SUM('Promotion'\[Planned Budget in $])


dax
Promoted Revenue = 
CALCULATE(
    \[Total Revenue],
    NOT ISBLANK('Order Header'\[Promotion ID])
)


dax
Promoted Profit = 
CALCULATE(
    \[Total Gross Profit],
    NOT ISBLANK('Order Header'\[Promotion ID])
)


dax
Net Promo Profit After Budget = 
\[Promoted Profit] - \[Promo Planned Budget]


dax
Promo Profit ROI % = 
DIVIDE(\[Promoted Profit] - \[Promo Planned Budget], \[Promo Planned Budget], 0)


dax
Promo Revenue to Budget Ratio = 
DIVIDE(\[Promoted Revenue], \[Promo Planned Budget], 0)


dax
Average Planned Lift % = 
AVERAGE('Promotion'\[Planned Lift in %])


dax
Baseline Non-Promo Revenue = 
CALCULATE(
    \[Total Revenue],
    ISBLANK('Order Header'\[Promotion ID])
)




### Question 2: What are the main reasons for returns?

dax
Total Return Events = 
COUNTROWS('Returns')


dax
Returned Order Lines = 
DISTINCTCOUNT('Returns'\[Order Line ID])


dax
Return Rate % = 
DIVIDE(\[Returned Order Lines], \[Total Order Lines], 0)


dax
Total Refund Amount = 
SUM('Returns'\[Refund in $])


dax
Total Return Shipping Cost = 
SUM('Returns'\[Return Ship Cost in $])


dax
Total Restock Fees Collected = 
SUM('Returns'\[Restock Fee in $])


dax
Net Return Cash Impact = 
\[Total Refund Amount] + \[Total Return Shipping Cost] - \[Total Restock Fees Collected]


dax
% of Total Returns = 
DIVIDE(
    \[Total Return Events],
    CALCULATE(\[Total Return Events], ALL('Returns'\[Reason Code])),
    0
)




### Question 3: How much $ are we losing from disposed products (include all associated costs)?

dax
Disposed Return Count = 
CALCULATE(
    \[Total Return Events],
    'Returns'\[Is Disposed] = 1
)


dax
Disposed Refunds = 
CALCULATE(
    SUM('Returns'\[Refund in $]),
    'Returns'\[Is Disposed] = 1
)


dax
Disposed Return Shipping = 
CALCULATE(
    SUM('Returns'\[Return Ship Cost in $]),
    'Returns'\[Is Disposed] = 1
)


dax
Disposed Product COGS = 
CALCULATE(
    SUM('Returns'\[Returned Item Cost]),
    'Returns'\[Is Disposed] = 1
)


dax
Disposed Restock Fee Offset = 
CALCULATE(
    SUM('Returns'\[Restock Fee in $]),
    'Returns'\[Is Disposed] = 1
)


dax
Total Disposal Loss = 
SUM('Returns'\[Disposal Total Loss Row])


dax
Disposal Rate of Returns % = 
DIVIDE(\[Disposed Return Count], \[Total Return Events], 0)




### Question 4 \& Question 5: Where did late deliveries peak, which carriers have the highest delayed shipment rate, and which warehouses have the highest delivery delays?

*Tip: If Calendar\[Date] is linked to Order Header\[Order Date] (active) and Fulfillment\[Delivery Date] (inactive), use USERELATIONSHIP when plotting peaks by actual delivery date.*

dax
Total Shipments = 
COUNTROWS('Fulfillment')


dax
Completed Shipments = 
CALCULATE(
    COUNTROWS('Fulfillment'),
    NOT ISBLANK('Fulfillment'\[Delivery Date])
)


dax
Delayed Shipments = 
CALCULATE(
    COUNTROWS('Fulfillment'),
    'Fulfillment'\[Is Late Shipment] = 1
)


dax
Delayed Shipments (By Delivery Date) = 
CALCULATE(
    \[Delayed Shipments],
    USERELATIONSHIP('Calendar'\[Date], 'Fulfillment'\[Delivery Date])
)


dax
Delayed Shipment Rate % = 
DIVIDE(\[Delayed Shipments], \[Completed Shipments], 0)


dax
On-Time Delivery Rate % = 
1 - \[Delayed Shipment Rate %]


dax
Average Days Late (Delayed Only) = 
CALCULATE(
    AVERAGE('Fulfillment'\[Days Late]),
    'Fulfillment'\[Is Late Shipment] = 1
)


dax
Total Shipping Cost = 
SUM('Fulfillment'\[Ship Cost in $])


dax
Average Shipping Cost per Shipment = 
DIVIDE(\[Total Shipping Cost], \[Total Shipments], 0)




### Question 6: Which products generate the highest profit margins in each category?

Includes both **Gross Profit Margin** and **Post-Return Net Profit Margin**, plus a ranking measure within each product category.

dax
Net Post-Return Revenue = 
\[Total Revenue] - \[Total Refund Amount]


dax
Net Post-Return Profit = 
\[Total Gross Profit] - \[Net Return Cash Impact] - \[Disposed Product COGS]


dax
Net Post-Return Margin % = 
DIVIDE(\[Net Post-Return Profit], \[Net Post-Return Revenue], 0)


dax
Product Margin Rank in Category = 
IF(
    HASONEVALUE('Product'\[Product ID]) \&\& \[Total Units Sold] >= 10,
    RANKX(
        FILTER(
            ALLSELECTED('Product'\[Product ID]),
            \[Total Units Sold] >= 10
        ),
        \[Gross Profit Margin %],
        ,
        DESC,
        DENSE
    ),
    BLANK()
)


*(Adjust the minimum volume threshold \[Total Units Sold] >= 10 to whatever baseline makes sense for your dataset distribution so 1-unit outliers do not skew top rankings.)*

