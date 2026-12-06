---
name: cookbook-get-started
description: Connect a user's Cookbook Collective kitchen and optionally set up a recurring meal-planning check-in. Use when they run plugin Setup or ask to set up Cookbook Collective or a weekly planning reminder.
---

# Get started with Cookbook Collective

Guide the user through connection and an optional weekly check-in. Installing the plugin does not authorize kitchen access or create a schedule.

1. Try a read-only `get_kitchen_data` call for `plannedWeeks`. If it requires connection, guide the user to open **Groceries → Connect an AI agent** in the Cookbook Collective phone app, enter the code shown by the agent's connection flow, and approve access. Resume after the connection completes. If the tool is unavailable on this surface, explain that the kitchen connection is needed and do not claim it succeeded.
2. Check the response's `stale` and `updatedAt` fields. If it is stale or has never synced, ask the user to open Cookbook Collective on the phone and refresh it. An empty meal plan can be valid; do not call it stale solely because it has no meals. Once the connection and sync are confirmed, give one read-only example of what the agent can help with, such as finding a recipe or reviewing next week's plan. Do not change recipes, meals, groceries, or preferences during setup.
3. Ask once: “Would you like a weekly check-in to plan the following week’s meals?” If they decline, finish setup without creating a schedule. If they agree, collect a day, local time, and time zone. Saturday morning is a suggestion, not a default to schedule without consent.
4. If this agent supports scheduled tasks, check for an existing Cookbook Collective planning task before creating one. If one exists, ask whether to keep or update it; avoid duplicates. Create or update the schedule only after the user has chosen its timing. Confirm the next run time.
5. The scheduled task should read the following week's meal plan through the Cookbook Collective plugin, identify empty slots, and send a short check-in with suggested recipes. It must not assign meals or change kitchen data during an unattended run. If the phone data is stale, ask the user to open the app. If scheduled tasks or plugin access during scheduled runs are unavailable, explain the limitation and give the user a ready-to-use prompt for a supported agent.

At the end, summarize the connection status and whether a weekly check-in was scheduled. Do not imply a pending connection or unverified schedule is complete.
