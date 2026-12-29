---
name: sales-report
description: Report the sales of a Shopify store for a month, a weekend, a campaign or any other period in the last 60 days, next to the period before, with best sellers and discount codes. Use when someone asks for a sales report, the best-selling products or how a promotion went in their Shopify store.
---

# Sales report

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop. It only reads, and changes nothing.

1. Settle the period. Harbor sees orders of the last 60 days. For anything older, say that Shopify admin has it under Analytics.
2. Call `summarize_sales` with `from` and `to`, then again for as many days right before, if they are within the 60 days.
3. If a report says that it is still being prepared, call it again after a few seconds with the same values.
4. Give a table: total sales, orders, average order value, units sold and refunds, each with the change. Then the ten best sellers, the sales channels, and the discount codes that were used.
5. `total_sales` already has refunds taken off. Do not subtract them again.
6. Say which days are covered. If today is one of them, say that it is not over yet.
7. End with one or two things worth looking into, each with its number. Do not guess at reasons that the numbers do not show.
