README - Lab Activity 3 (MongoDB NoSQL)

```
Roll no.- 2025204011
```

This folder contains solutions for Lab Activity 3 using MongoDB `mongosh`.
The dataset used is `sample_supplies.sales` (loaded from MongoDB Atlas sample dataset).
We follow the lab instructions: each query is a one-liner wrapped in `printjsononeline(...)`.

---------------------------------
General Notes:
---------------------------------
1. All commands are executed in `mongosh`.
2. Tasks 1–4 use the `sales_work` collection (a sandbox copy of `sales`).
3. Tasks 5–10 use the `sales` collection (live data, read-only).
4. Outputs are copied exactly as one-line JSON from mongosh.
5. Where numeric output was required (revenue, averages), `$toDouble` or `$round` is used to ensure JSON numbers.
6. `.next()` is used when a single object is required (Task 2).
7. `.toArray()` is used when arrays are required (Tasks 5–10).

---------------------------------
Assumptions:
---------------------------------
- <ROLL> is replaced with the student’s roll number (e.g., LAB_2025204011).
- <YOUR_EMAIL> and <YOUR_AGE> are replaced with actual values for Task 1.
- <ITEM_NAME> is any string chosen by the student for Task 1 (e.g., "Pen").
- SaleDate for Task 1 uses `new Date()` to represent today’s date.
- In Task 8, the pipeline outputs an array of {tag: "..."} objects; this is acceptable, though the lab hint shows an array of strings.

---------------------------------
Task Explanations (summary):
----------------------------------
-Also i have done every input after doing "printjsononeline = (x) => console.log(JSON.stringify(x));" 
Task 1: Insert one custom training order into `sales_work`.
Task 2: Fetch the inserted order by `orderId`, project only required fields, rename first item name as item0.
Task 3: Update the inserted order: increment first item quantity by 2, set satisfaction to 5.
Task 4: Delete the inserted order from `sales_work`.
Task 5: Compute total revenue per storeLocation, return top 5 stores.
Task 6: Compute monthly revenue for 2015 (YYYY-MM format), sorted by month.
Task 7: Calculate average number of distinct items per order for each purchaseMethod.
Task 8: List all distinct tags from items, sorted alphabetically.
Task 9: Calculate average customer satisfaction per purchaseMethod since 2015, with count n.
Task 10: Return top 10 items by total revenue.

---------------------------------
Submission:
---------------------------------
For each question k:
- qk_query.txt contains the exact one-liner query executed.
- qk_output.txt contains the one-line JSON result.
- README.txt (this file) describes assumptions and methodology.

----------------------
https://github.com/incredibleharsh021/SSD_LAB3
----------------------
