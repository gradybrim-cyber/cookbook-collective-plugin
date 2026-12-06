---
name: cookbook-groceries-prep
description: Review or update a Cookbook Collective grocery list and daily prep tasks. Use for shopping-list questions, grocery price comparisons, checking off groceries, adding manual items, or tracking meal prep.
---

# Groceries and prep

Use the Cookbook Collective MCP tools. `get_grocery_list` can be available with grocery read access; changes and prep-task access require a kitchen write connection.

- For a shopping-list request, call `get_grocery_list`. Include quantities and categories when provided, and distinguish checked from unchecked items. Mention the `updatedAt` time or stale flag when the list may be out of date.
- When shopping with actual store prices, compare equivalent products against the quantity needed. If the ingredients and usable quantity are the same, choose the lower total cost. If a larger package has a meaningfully lower unit price but costs more overall, show the price, unit price, and extra quantity for both options and let the user choose. Do not invent prices or imply the Cookbook Collective MCP supplies store listings; use a retailer source when available.
- For an item change, locate the exact item ID from `get_grocery_list` or `get_kitchen_data` before calling `set_grocery_item_checked` or `remove_grocery_item`. Use `add_grocery_item` for a manual addition. `remove_grocery_item` only removes manual items; generated items follow meal assignments.
- For prep tasks, read `prepTasks` with `get_kitchen_data`, identify the task ID, then use `set_prep_task_completed` as requested. Use `add_prep_task` for a custom task with an ISO date-time and optional saved recipe ID. `remove_prep_task` only removes custom tasks.
- After every write, call `get_kitchen_action_status` with the returned `actionID`. Tell the user when the change is still queued or awaiting approval in the phone app. Do not call the same write again because it is pending.

If only read access is connected, complete read requests and explain that write access is needed for requested changes.
