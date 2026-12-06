---
name: cookbook-recipe-import
description: Save a recipe from a website or user-provided ingredients and instructions into Cookbook Collective. Use when the user asks to import or add a recipe to their kitchen.
---

# Save a recipe

Use the Cookbook Collective MCP tools. Saving and library access require a kitchen write connection. If a required tool is unavailable, explain that the user needs to grant kitchen access in the phone app.

1. For a public HTTPS recipe link, call `draft_recipe_from_url`. Present the extracted title, ingredients, steps, and any uncertain or missing details for the user's review. The draft is private and unsaved.
2. For a recipe supplied in chat, organize the user's ingredients and steps without inventing quantities, temperatures, or cooking times. Ask only for information needed to make a usable recipe.
3. Search with `find_recipes` when a duplicate title is plausible. If a matching recipe exists, ask whether the user wants another copy or an update; for an update, read the complete recipe with `get_kitchen_data` and use `upsert_recipe` with the intended changes.
4. After the user approves a website draft, or directly requests saving the recipe supplied in chat, call `save_recipe` with the reviewed ingredients and steps. Preserve the source URL when available.
5. The write returns an `actionID` and is queued for the phone. Call `get_kitchen_action_status` before claiming the recipe is saved. If pending, say it is queued and that opening Cookbook Collective on the phone will apply it. Do not repeatedly retry a queued write.

Use the returned `recipeID` for later cookbook or meal-plan actions only after the save has applied. Do not use `delete_recipe` as part of duplicate handling without a separate user request.
