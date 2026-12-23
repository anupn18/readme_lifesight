---
title: Setup Guide ChatGPT
excerpt: >-
  Connect Lifesight to ChatGPT, check workspace permissions and review budget
  proposals.
deprecated: false
hidden: false
metadata:
  title: Setup Guide ChatGPT
  description: >-
    Connect Lifesight to ChatGPT in a few steps. Install the plugin, sign in to
    your workspace, review permissions, and learn how to disconnect and manage
    data.
  keywords:
    - Setup Guide ChatGPT
  robots: index
---
**Before you start**

You need access to the Lifesight plugin in ChatGPT and an active Lifesight workspace that allows ChatGPT.

## Connect Lifesight in ChatGPT

1. In ChatGPT, open **Plugins**, select **Lifesight**, then select **Connect**.
2. Sign in to Lifesight. Choose the workspace you want to use and review the requested permissions before continuing.
3. When you return to ChatGPT, ask **“Which Lifesight workspace am I in, and what dates does my model cover?”** Check the workspace and dates before asking for a report.

If you use more than one workspace, ask ChatGPT to switch to the one you need and confirm the change. Access can differ between workspaces.

## Compare two weeks of performance

> Compare the two most recent complete weeks covered by my model. Show spend and modeled outcomes by channel, with dates, units and any missing data.

Check the reporting window in the answer. A recent source update does not extend a model’s historical coverage. If an interactive chart is unavailable, ask for a table of the returned figures. See the [MCP Prompt Library](https://docs.lifesight.io/docs/mcp-prompt-library) for more examples.

## Understand your permissions

| Permission | What it allows                                                                                                                                                                                          |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Read**   | Explore available reports and run what-if analyses. Lifesight can store chart previews and temporary scenarios. Later optimizations can remove superseded temporary scenarios in the same conversation. |
| **Write**  | Save a named plan that workspace members can see. Lifesight reuses a matching reviewed allocation or optimizes again. The workspace default stays unchanged.                                            |
| **Decide** | Request a new proposal for the workspace default. Lifesight runs a fresh optimization, so the proposed allocation may differ from a saved plan.                                                         |

The connection starts with Read. Your workspace administrator controls which permissions are available. If ChatGPT asks for additional access, review the request before continuing. Granting access and confirming a tool call are separate from approving a proposal.

For a default change, open the proposal in Lifesight. Check the model, dates, budget and channel allocation before approving or rejecting it. Approval starts execution. Return to the same chat and ask ChatGPT to check the original proposal’s execution status and current default without creating a new plan. Treat the change as complete only when Lifesight reports **applied** and the default matches the proposal. This changes the planning reference in Lifesight. Live campaigns, ad budgets and payments stay unchanged.

## Get help connecting

If the plugin is missing, check availability with your ChatGPT workspace administrator. If Lifesight refuses a connection, ask your Lifesight administrator to check **Workspace Settings → Claude & MCP → Which apps may connect → ChatGPT**. For other issues, contact [Lifesight support](mailto:support@lifesight.io).

## What information is shared?

Lifesight sends results from your authorized workspace to ChatGPT. If you ask for a figure check, Lifesight processes the draft text for that check. Your assistant provider handles information it receives under its own terms and your account settings. Share only what you need for the analysis.

## Disconnect and manage your data

In Lifesight, go to **Settings → Claude & MCP → Your connected clients** and disconnect the ChatGPT connection. Disconnecting stops future access. It does not erase previously shared results or saved plans. For data requests, contact [privacy@lifesight.io](mailto:privacy@lifesight.io). Read the [Privacy Policy](https://lifesight.io/privacy-policy/) for details.