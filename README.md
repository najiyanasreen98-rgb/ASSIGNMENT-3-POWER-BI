IRestricted the 500 rows in power query by keep top rows feature in home tab.
Ensured the data type of "Order date" column is Date.
Changed the data type of “Amount” and “Target” columns to ‘Fixed Decimal Number’. 
Changed the "Customer Name" column into proper case, ensured the consistent capitalization for each word,by using the feature "Format "in the Transfer tab.
Merged the "State" and "City" columns to  a new column named "Location" in the format ‘City, State’,by using the Merge column feature in the Add column tab.
Created a new custom column named "Profit Margin" as the percentage of "Profit" divided by "Amount"using the formula "=profit/amount " and changed the data type into the percentage .
Added a new conditional column named "Profit Status" based on the values in the "Profit" column. The conditions given as follows: if the profit is less than 0, then "Loss"; else if the profit equals 0, then "Break-Even"; else  "profit" .
For creating new table named Orders Data;
Opened Transform Data. Selected the first table from Home → Merge Queries → Merge Queries as New. Selected the second table.
Choose the matching column(s) in both tables (e.g., Customer ID).
Selected the Join Kind:Left Outer: Keep all rows from the first table.Then renamed as "Orders Data" and expanded .
In the ‘Orders Data’ table,Sorted the orders by Order Date in descending order to analyze recent trends and filtered the column state to get the orders based in Tamilnadu for regional analysis.
Duplicated the “Order Details” table by clicking on reference and calculated the count of each Order ID by group by feature     In the transform tab.,given the operation "count rows" and named "order count"for the column table name not changed.
Duplicated the “Sales Target” table and aggregated the total target amount by Month of Order Date using add column and group by functions ,named the column "Target Amount",table name not changed.
Established a relationship between the “List of Orders” and “Order Details” tables using the ‘Order ID’ column from modelling ,(many to many )
Build a relationship between the “Order Details” and “Sales Target” tables based on the ‘Category’ column(many to many). Clicked "Manage relationships" and ensured this relationship is active.
