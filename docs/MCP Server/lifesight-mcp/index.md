---
title: Lifesight MCP
excerpt: >-
  Explore marketing measurement and budget planning in ChatGPT and Claude using
  your Lifesight workspace.
deprecated: false
hidden: false
metadata:
  title: Lifesight MCP
  description: >-
    Learn how the Lifesight MCP server connects Claude or ChatGPT to your
    workspace, so you can ask about models, budgets and ad performance in plain
    language.
  keywords:
    - Lifesight MCP
  robots: index
---
The Model Context Protocol (MCP) lets your assistant call specific Lifesight tools using your workspace permissions. Lifesight returns the available data, and your assistant interprets it in the conversation.

## Connect your assistant

Choose the setup guide for the assistant you use. You need an active Lifesight workspace and permission to connect that assistant.

- [Set up Lifesight in ChatGPT](https://docs.lifesight.io/docs/setup-guide-chatgpt) if the plugin is available to your account.
- [Set up the Lifesight connector in Claude](https://docs.lifesight.io/docs/lifesight-connector-claude) for Claude, Claude Desktop or Claude Code.

After connecting, ask **“Which workspace am I in, which models are available, and what dates do they cover?”**

## What you can explore

- Compare channel spend, modeled contributions and returns over periods covered by a marketing mix model.
- Inspect saturation curves, compare attribution with model estimates, and review available geo experiments.
- Check data source status, sync history, spend anomalies and creative performance where available.
- Compare budget scenarios and review saved plans. Forecasts depend on the model and assumptions you choose.

Check the dates, units, currency and coverage warnings in the answer. Source sync times and model coverage can differ. Some analyses take time. Interactive charts depend on your workspace and client, and you can ask for a table of available figures instead.

The ChatGPT plugin works with the measurement and planning tools listed above. ChatGPT interprets the results in your conversation. For product documentation and integration instructions, visit the [Help Center](https://docs.lifesight.io/).

## How plan changes work

Read access supports analysis. Lifesight can save chart previews and create temporary scenarios. Later optimizations can remove superseded temporary scenarios in the same conversation.

With Write access you can save a named plan without changing the workspace default. With Decide access you can request a separate proposal based on a fresh optimization. Review its allocation in Lifesight before approving it. Confirm that execution completed and the workspace default matches the proposal. A change to the Lifesight plan leaves live campaigns, ad-platform spending and payments unchanged.

Explore the [MCP Prompt Library](https://docs.lifesight.io/docs/mcp-prompt-library) or read the [Privacy Policy](https://lifesight.io/privacy-policy/).