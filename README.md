# Banking

### Dashboard Link : https://app.powerbi.com/groups/me/reports/7fdfa01e-1c56-4da6-8940-8f547745b459/ca9b0b19a040c8b5244b?experience=power-bi

## Problem Statement

The Indian banking sector faces challenges in monitoring customer transaction behavior, identifying dormant accounts, and understanding demographic distribution across account types. This project presents an end-to-end analytics solution using a synthetic Indian banking dataset, encompassing data modeling in SQL, transformation in Power Query, and interactive visualization in Power BI — providing actionable insights into transaction volumes, customer age and gender segmentation, and account balance trends.


### Steps followed 

- Step 1 : Load data into Power BI Desktop, dataset is a csv file.
- Step 2 : Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "column profile" options.
- Step 3 : Also since by default, profile will be opened only for 1000 rows so you need to select "column profiling based on entire dataset".
- Step 4 : It was observed that in none of the columns errors & empty values were present except column named "Currency".
- Step 5 :  In Report View, selected a consistent theme under the View tab to maintain visual uniformity across both pages. 
- Step 6 : Applied a page-level filter on the Name field (Page 1) to allow customer-specific drill-down.
- Step 7 : Created a Measures Table to house all DAX measures separately from the data table, following best practice for report maintainability. 
- Step 8 :Created the following DAX measures —
### Count of transactions:
    Count of transactions = COUNTROWS(CombinedBankingDataset)

### Monthly Transaction Amount:
     Monthly Transaction Amount =
      CALCULATE(
      SUM(CombinedBankingDataset[Amount]),
      DATESMTD(CombinedBankingDataset[TransactionDate])
         )


### Monthly Transaction balance:
     Monthly Transaction balance =
      CALCULATE(
      SUM(CombinedBankingDataset[Balance]),
      DATESMTD(CombinedBankingDataset[TransactionDate])
      )

### Inactive Accounts
    Inactive Accounts =
       CALCULATE(
       DISTINCTCOUNT(CombinedBankingDataset[AccountNumber]),
      CombinedBankingDataset[IsActive] = FALSE()
      )
 
### Customer Count by Gender
    Customer Count by Gender =
       DISTINCTCOUNT(CombinedBankingDataset[CustomerID])

 ### Account Count by Type
    Account Count by Type =
       DISTINCTCOUNT(CombinedBankingDataset[AccountNumber])

- Step 9 : Created a calculated column to segment customers into age groups —
  

- Step 10 : Built Page 1 — Transaction Analysis with the following visuals:
Pie chart: Count of transactions by TransactionType (Credit / Debit),
Area chart: Monthly Transaction Amount trend by Month,
Bar chart: Total Amount by Customer Name,
Clustered column chart: Sum of Balance by AccountType,
Column chart: Inactive Accounts by Year and Month
- Step 11 : Built Page 2 — Customer & Account Profile with the following visuals:

Donut chart: Customer Count by Gender,
Column chart: Customer count by Age Group,
Treemap: Account Count by AccountType,
Bar chart: Total Balance by Customer Name,
Area chart: Monthly Transaction Balance trend by Month
- Step 12 : Added a text box on each page with the report title and page subtitle for navigation clarity.
- Step 13 : : Report was published to Power BI Service.
<img width="602" height="359" alt="publishpage" src="https://github.com/user-attachments/assets/be2182d6-418b-41c6-8bbc-22f4468a78ce" />





for creating new column following DAX expression was written;
   <img width="591" height="150" alt="Screenshot 2026-06-27 192434" src="https://github.com/user-attachments/assets/f262eadf-db53-47a0-81dc-dbcd41062fa1" />

        
Snapshot of Dashboard (Power BI Service)


<img width="1242" height="704" alt="snap2" src="https://github.com/user-attachments/assets/8095c0cc-70ed-41f9-8a59-0e4655ae0bf5" />


   

 
 
 
 
 
 
 
 



 
 # Report Snapshot (Power BI DESKTOP)

### page1 
<img width="997" height="500" alt="Screenshot 2026-06-27 192840" src="https://github.com/user-attachments/assets/b08f5829-936a-4a92-96fc-e6a299ad87a9" />

### page2
<img width="997" height="500" alt="Screenshot 2026-06-27 193050" src="https://github.com/user-attachments/assets/cfe3e96a-5004-45ad-9f12-4bbb88277449" />


 

# Insights

A single page report was created on Power BI Desktop & it was then published to Power BI Service.

Following inferences can be drawn from the dashboard;

### [1] Transaction Patterns

 The pie chart reveals the split between Credit and Debit transactions, showing whether customers are net depositors or withdrawers across the dataset.
 Monthly Transaction Amount trends (area chart) allow identification of peak and low activity months — useful for capacity planning and marketing campaign timing.
           
### [2] Account Health


The Inactive Accounts column chart (broken down by Year and Month) allows the bank to track dormancy over time and identify whether inactivity is growing or declining.
Balance distribution across AccountType (Savings, Current, etc.) reveals which account categories hold the most funds, informing product and interest rate strategy.

  

  
 ### [3] Customer Demographics


The Gender split (donut chart) shows the male-to-female customer ratio — relevant for targeted product design.
The Age Group distribution highlights which demographic band holds the most customers, enabling age-appropriate service offerings.
  
    

 ### [4] Top Customers


 Both Total Amount by Name (Page 1) and Total Balance by Name
 (Page 2) bar charts surface high-value customers — a starting point for relationship banking or premium product targeting.
 


[5] Account Type Distribution


The Treemap shows account count by type at a glance — a quick signal for portfolio concentration risk (e.g. over-reliance on savings accounts vs. current accounts).

 

 

         








