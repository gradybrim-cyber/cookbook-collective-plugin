# Cookbook Collective plugin

Use Cookbook Collective with an AI agent to save recipes, plan meals, and manage groceries and prep. This plugin includes the hosted Cookbook Collective MCP connection and four skills, including a guided setup. You need the Cookbook Collective iPhone app to pair your kitchen.

## Install in the ChatGPT desktop app

1. Add this public plugin catalog to Codex on your computer:

   ```sh
   codex plugin marketplace add gradybrim-cyber/cookbook-collective-plugin
   ```

2. Restart the ChatGPT desktop app. Open **Plugins**, choose the **Cookbook Collective** catalog, and install **Cookbook Collective**.
3. Choose **Setup**. When prompted to connect, open **Groceries → Connect an AI agent** in the Cookbook Collective iPhone app, enter the code, and approve access.
4. Start a new chat and select **@Cookbook Collective**. You can ask it to plan meals, save a recipe, or show your grocery list. Setup can also offer an optional weekly meal-planning reminder.

The plugin is not installed on the phone. Each person connects their own kitchen and can revoke an agent in the app. A reminder is created only if they choose one during setup.

This catalog is a direct-install option for the desktop app. It is separate from OpenAI's public Plugins Directory and has not been submitted for directory review.

## Contents

- `plugins/cookbook-collective/plugin.json`: plugin metadata, starter prompts, and Setup action.
- `plugins/cookbook-collective/mcp.json`: connection to `https://cookbookcollective.app/mcp`.
- `plugins/cookbook-collective/skills/`: setup, recipe import, meal planning, and groceries and prep guidance.
