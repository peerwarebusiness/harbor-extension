---
name: inventory-update
description: Update inventory in a Shopify store from a stock count, a delivery or a supplier's list, by SKU or product name. Use when someone wants to update stock levels, enter a stock count or correct quantities in their Shopify store.
---

# Inventory update

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Take the list as it comes: a product or SKU and a number on each line. Ask once whether the numbers are the new stock or what came in.
2. Find each variant with `get_inventory`, by SKU if there is one. Where a line fits nothing or more than one variant, ask instead of guessing.
3. If `list_locations` shows more than one location, ask which one the numbers belong to.
4. Prepare the edits with `set_inventory`: `available` for the new stock, `adjust_by` for a delivery or a loss. Work in batches no larger than `max_items_per_change`, which `get_store_info` returns.
5. Point out numbers that look like a slip, such as ten times the old stock, or 0 for a product that sells.
6. If Shopify refuses a line because its stock moved in the meantime, read it again and prepare a new change.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
