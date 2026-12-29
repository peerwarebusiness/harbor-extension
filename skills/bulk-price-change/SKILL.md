---
name: bulk-price-change
description: Raise, lower, round or set many Shopify prices at once, by a percentage, an amount, one fixed price or a price list, for a collection, a tag, a vendor or single products. Use when someone wants to change prices, bulk edit prices or update a price list in their Shopify store.
---

# Bulk price change

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Find out which products are meant and what should happen to their prices: a percentage, an amount, or one fixed price. Ask only for what is missing.
2. Use `adjust_prices` when one rule fits all of them. It takes a collection, a search such as a tag or a vendor, a list of products, or single variants. Use `update_variants` when every product has its own new price, as in a price list.
3. Offer a price ending such as .99, which is `round_to`. Leave it out if the currency has no decimals, such as yen.
4. Keep the crossed-out price as it is, unless told otherwise. `compare_at` set to `set_to_old_price` shows the old price during a sale, and `clear` ends that.
5. Look up `max_items_per_change` with `get_store_info`. A product counts once, with all its variants. If more products are meant, say how many changes it takes before starting.
6. Mention every warning in the preview, such as a variant that keeps its current price.
7. Afterwards, say that `undo_change` puts the old prices back.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
