---
name: open-orders
description: List the open orders of a Shopify store that still have to be shipped or paid, oldest first, and point out those that have waited longest. Use when someone asks for unfulfilled orders, unpaid orders or orders to ship in their Shopify store.
---

# Open orders

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Call `search_orders` with the query `status:open AND financial_status:paid AND fulfillment_status:unshipped` and `oldest_first`, for what can go out now. `matching_orders` says how many there are in all.
2. Then use `status:open AND financial_status:pending` for what is not paid yet, and `status:open AND fulfillment_status:partial` for what went out in part.
3. Give one table for each group: order number, date, days waiting, items, total, and tags. Put the oldest at the top, and name the ones that stand out.
4. Say that Harbor sees orders of the last 60 days, and that it does not show customer names or addresses.
5. Shipping, refunds and cancellations are done in Shopify admin. If someone wants to mark orders, prepare a tag with `update_order`. Leave the order's note alone: a new note replaces what the customer wrote.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
