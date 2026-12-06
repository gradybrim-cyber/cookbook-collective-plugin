---
name: cookbook-meal-planning
description: Plan breakfasts, lunches, or dinners in a Cookbook Collective week using saved recipes and the app's ranked suggestions. Use for weekly meal planning, filling slots, or changing a planned meal.
---

# Plan meals

Use the Cookbook Collective MCP tools. Meal-plan reads and writes require a kitchen write connection. If those tools are unavailable, explain how to grant kitchen access in the phone app.

1. Read `plannedWeeks` with `get_kitchen_data` to identify the requested week and its `weekID` and slot IDs. Respect existing assignments and pinned slots. If the snapshot is stale, mention that the plan may differ from the phone.
2. For a suggested week, call `preview_meal_plan` with the selected week, meal types, and an appropriate `maxMeals`. Leave `replaceExisting` false unless the user asks to replace meals. Show the proposed dates, meal types, and recipe titles. This call changes nothing.
3. Apply the preview with `apply_meal_plan` only after the user approves that specific preview. The token expires after 10 minutes and becomes invalid if the plan changes; obtain a fresh preview when needed.
4. For a specific slot, use `find_recipes` or `suggest_meals` to find a recipe ID, then `assign_meal` with that slot ID. Use `manualTitle` only when the user wants a meal without a saved recipe. Use `clear_meal` only when the user asks to remove an assignment.
5. After any write, call `get_kitchen_action_status` with its `actionID`. If it is pending, report it as queued until Cookbook Collective opens on the phone. Do not describe a queued plan as already applied or repeat the write to force a sync.

If the user asks for a grocery list based on the plan, read `get_grocery_list` after the phone applies the assignments; an older list may not reflect newly queued meals.
