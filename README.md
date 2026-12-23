# Tesla Motors | SQL Server Sales, Service & Inventory Analysis

**Business question:** How can an analyst connect orders, product records, inventory, service requests and customer feedback while avoiding duplicated KPIs?

This independent SQL Server portfolio exercise uses a small, fictional automotive seed dataset. The sample values are not Tesla's actual records, financial results or customer data. The focus is relational querying, descriptive analytics and validation of reporting logic.

[View portfolio](https://khurraminsights.github.io/Portfolio-/) · [GitHub projects](https://github.com/khurraminsights)

## Project files

- [TeslaMotors.sql](./TeslaMotors.sql) — original schema, sample inserts and exploratory T-SQL queries
- [Tesla Project Portfolio.pdf](./Tesla%20Project%20Portfolio.pdf) — original project presentation

<img width="753" height="423" alt="Automotive analytics project preview" src="https://github.com/user-attachments/assets/68a19038-452d-4a13-9a23-da76f8fd95bf" />

*The presentation is a historical portfolio artifact. The reconciled source checks and limitations below take precedence over unverified claims in earlier narrative materials.*

## Scope and methods

| Analytical area | Reporting logic |
| --- | --- |
| Sales | Group orders by vehicle/model and compare order value and order count separately |
| Inventory | Compare available quantities by model and showroom |
| Customer feedback | Inspect response counts, average recorded rating and comments; distinguish no feedback from a low rating |
| Service | Summarize service request counts and costs by vehicle/model |
| Promotions | Compare eligible order dates with promotion windows; check overlapping periods before interpreting totals |

**Tools and techniques:** SQL Server, T-SQL, primary and foreign keys, joins, grouping, conditional filtering, aggregate functions and date logic.

## Reconciled seed-data checks

The values below were recalculated from the INSERT statements in the provided SQL file; they are not results from a live Tesla database.

| Source check | Result |
| --- | --- |
| Vehicle records | 15 |
| Order records | 15 (one per VehicleID) |
| Total seeded order value | 1,304,999.86 (sum of Order TotalAmount) |
| Highest seeded order value | Roadster, 200,000.00 |
| Inventory records | 15 |
| Service records | 15 (one per VehicleID) |
| Customer feedback records | 15 (one per VehicleID) |
| Arithmetic mean of recorded ratings | 4.33 / 5 |

Total order value is not necessarily collected cash; the schema also contains a separate Payments table.

## One important reporting validation: service and feedback

The seed data contains exactly one service record and one feedback record for each of the 15 VehicleIDs. Every vehicle therefore has the same service frequency. The sample does not establish a relationship between visit frequency and satisfaction, or a causal driver of dissatisfaction.

The original exploratory join can also create a many-to-many fan-out when a vehicle has multiple service records and multiple feedback records. For example, two service records joined directly to three feedback records create six joined rows. Counting service IDs in that result would overstate the service count.

A safer example is to aggregate each fact separately at VehicleID grain before the join:

```sql
WITH ServiceByVehicle AS (
    SELECT VehicleID, COUNT(*) AS ServiceCount,
           SUM(Cost) AS ServiceCost
    FROM ServiceRecords
    GROUP BY VehicleID
),
FeedbackByVehicle AS (
    SELECT VehicleID, COUNT(Rating) AS RatingCount,
           AVG(CAST(Rating AS decimal(10,2))) AS AvgRating
    FROM CustomerFeedback
    GROUP BY VehicleID
)
SELECT v.VehicleID, v.Model,
       COALESCE(s.ServiceCount, 0) AS ServiceCount,
       s.ServiceCost,
       COALESCE(f.RatingCount, 0) AS RatingCount,
       f.AvgRating
FROM Vehicles v
LEFT JOIN ServiceByVehicle s ON s.VehicleID = v.VehicleID
LEFT JOIN FeedbackByVehicle f ON f.VehicleID = v.VehicleID;
```

This approach reports each vehicle once and preserves missing feedback as NULL rather than converting it to a poor rating. It demonstrates a corrected aggregation pattern; the original SQL file has been preserved.

## Reproduction and limitations

- Review the original script before running selected blocks in a fresh practice database; comment out decorative separator lines and do not overwrite an existing database.
- The sample inserts 15 orders with a default OrderDate of GETDATE(), not historical dated observations. The seed data cannot establish a seasonal sales trend or a calendar-quarter peak.
- Promotion windows can overlap. A date-range join alone can duplicate orders, and an inner join on promotion dates cannot capture the non-promotional control group. Establish an attribution rule and count each order once before comparison.
- The seed contains a small, illustrative inventory snapshot, not a history of stockouts or a causal link to sales.
- The original script includes exploratory queries and is not a one-click deployed production pipeline. The repository provides SQL and the PDF presentation rather than a separate interactive Power BI file.

The practical takeaway is to design business metrics at their correct source grain, reconcile counts and amounts, and distinguish a descriptive dashboard from a validated operational conclusion.

**Khurram Naveed** · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/) · [Portfolio](https://khurraminsights.github.io/Portfolio-/)
