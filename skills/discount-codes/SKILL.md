---
name: discount-codes
description: Show which discount codes a Shopify store has and how often each was used, create a discount code, or switch old ones off. Use when someone asks about discount codes, coupon codes or promo codes in their Shopify store.
---

# Discount codes

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Call `list_discounts` with the status `active`, then with `scheduled`. Give a table: code, what it takes off, how often it was used, and when it ends. Point out codes that never end.
2. For a new code, find out the code itself, the percentage or the amount, and what it is for: the whole order, some products or a collection. Offer an end date, a minimum order and one use for each customer.
3. Prepare it with `create_discount_code`. Dates are in the store's time zone, and the last day is included.
4. Automatic discounts, free shipping and buy one, get one are made in Shopify admin. Say so instead of offering something else.
5. To stop a code that is active, prepare it with `set_discount_status`. A code that starts later can only be stopped in Shopify admin.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
