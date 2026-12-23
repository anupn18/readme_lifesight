---
title: MCP Prompt Library
excerpt: >-
  Try prompts for channel performance, budget scenarios, data quality and
  executive reporting.
deprecated: false
hidden: false
metadata:
  title: Lifesight MCP Prompt Library
  description: >-
    Copy ready-made prompts from the Lifesight MCP prompt library. Find
    questions for channel deep-dives, diagnostics, budget planning and executive
    reporting.
  keywords:
    - Lifesight MCP Prompt Library
  robots: index
---
Use these prompts after [connecting ChatGPT](https://docs.lifesight.io/docs/setup-guide-chatgpt) or [setting up Claude](https://docs.lifesight.io/docs/lifesight-connector-claude). Start by checking your active workspace, model, outcome metric, currency and dates. Replace text in brackets with your own values. Use a new name for each plan and proposal.

## How to use these prompts

Ask for the figures, their source and any missing coverage. Model estimates, observed results and platform-reported metrics can differ. If a period or metric is missing, narrow the question or supply the missing context. A table is a useful alternative when an interactive chart is unavailable.

## ChatGPT examples

**Weekly readout**

> Compare the two most recent complete weeks covered by my model. Show dates, channel spend, modeled outcomes and the largest changes. Flag any coverage gaps.

**Budget what-if**

> Using \[model], compare the current allocation with an optimized quarterly scenario for \[amount and currency] using Moderate constraints. Show channel changes, the modeled outcome and the actual dates used. Do not save a named plan or request promotion.

**Channel saturation**

> Show the response curve for \[channel] on \[model]. Mark current spend, the modeled optimum and the units where available. Flag any scale caveat or missing point.

**Data freshness**

> List each connected source, health and last update. For \[source], check the sync history separately. Show the last successful sync, row counts and any failure code. Say what is unknown.

**Save and request a separate proposal**

1. With Write access, ask the following after reviewing the allocation.

   > Save a plan called \[plan name] for \[model], \[budget and currency], a quarter and Moderate constraints. Report the saved allocation and leave the default unchanged.

2. With Decide access, use a different name for the new proposal.

   > Request a new default-plan proposal called \[proposal name] for \[model], \[budget and currency], a quarter and Moderate constraints. Compare the proposed allocation with \[plan name]. Give me the Lifesight review link and wait for my decision.

3. Check the proposal in Lifesight. If you approve it, return to the same conversation.

   > Check the original approval’s execution status. Read the current workspace default and saved plan details again. Confirm whether the default matches the proposal. Do not create, save or request another plan.

A proposal uses a fresh optimization and may differ from the named save. Approval starts execution. Confirm the status is **applied** and verify the default before reporting a change.

## 1. Channel deep-dive

### 1.1 Where to move the next 20% of Q4 spend

> Compare marginal returns for \[channels] in \[model]. Which channels merit testing for a 20% shift? Distinguish a suggestion from a scenario the model actually evaluated.

### 1.2 The retargeting trap check

> Compare modeled and attributed returns for \[channel] over \[dates]. Show retargeting separately only if the model supports that breakdown. Explain differences in coverage.

### 1.3 The discount-or-brand decision

> Show the modeled return for \[brand channel] and the historical outcome during \[promotion dates]. What pricing and margin inputs would I need to evaluate a discount alternative?

### 1.4 The Q1 cliff stress test

> Compare the current allocation with a lower-budget quarter at \[amount and currency]. Show the modeled change and the planning dates. Flag any mismatch with Q1.

## 2. Channel diagnostics

### 2.1 The “why did this channel spike” question

> Check \[channel] spend anomalies for \[dates] and compare the movement with available model and attribution results. Separate observed changes from possible explanations.

### 2.2 Cross-channel overlap

> Compare modeled and attributed outcomes for \[channels] over the same window. Identify disagreements and explain what additional evidence would be needed to establish cannibalization.

### 2.3 Is this new channel ready to scale?

> Check model coverage, spend history and available lift tests for \[channel]. Show evidence for and against scaling and identify missing data.

### 2.4 The channel deprecation check

> Compare \[channel] against alternatives on modeled and marginal returns. Flag where a lower spend level would fall outside the observed range.

## 3. Anomaly triage

### 3.1 The morning anomaly check

> List available spend anomalies for \[period]. Check source health before interpreting changes. Which findings need investigation first?

### 3.2 The campaign-level fatigue check

> Show creative performance by tactic and asset type for \[model] where available. Explain whether the available breakdown supports a campaign-level conclusion.

### 3.3 Did the platform change something?

> Compare the dates of \[channel] anomalies with source updates and recorded sync failures. Separate timing coincidences from confirmed causes.

### 3.4 The competitor pressure check

> Summarize the performance changes for \[channel] in \[period]. What evidence outside my workspace would be needed to test a competitor-pressure hypothesis?

## 4. Board / CFO prep

### 4.1 The board-ready iROAS summary

> Prepare a short board summary for \[period] using \[revenue model]. Include modeled incremental revenue, incremental return on ad spend where available, the biggest channel changes and a coverage note.

### 4.2 The CFO “prove it” answer

> Compare the model estimate for \[channel] with available geo-lift evidence. List the periods, units, uncertainties and differences in methodology. Say when the evidence is insufficient.

### 4.3 The investor-update marketing line

> Write two sentences about marketing’s contribution in \[period]. Label estimates, check the figures against the returned results and identify any unsupported claim.

### 4.4 The annual planning anchor

> Compare available scenarios for \[model] and \[planning window] with budgets of \[amount A] and \[amount B] in \[currency]. Show assumptions, channel changes and modeled totals.

## 5. Methodology lookup

Read [Incrementality Testing](https://docs.lifesight.io/docs/experiment), [Geo-Testing](https://docs.lifesight.io/docs/what-is-geo-testing) and [Marketing Mix Modelling](https://docs.lifesight.io/docs/lifesights-modeling-methodology) in the Lifesight Help Center. For the Claude examples below, supply the relevant material yourself. The measurement connection does not search your documentation.

### 5.1 Pull the holdout setup (Claude only)

> Use the experiment details available for \[test] and the methodology excerpt I provide. Identify the markets, holdout design, dates and uncertainty reported. List any missing details.

### 5.2 Reconcile two conflicting numbers (Claude only)

> Compare \[report A] and \[report B] using these two metric definitions and the dates I provide. Explain which differences can be reconciled and which remain unresolved.

### 5.3 Explain incrementality to your CFO (Claude only)

> Use this Help Center excerpt to explain incrementality to a CFO in three sentences. Explain how attribution answers a different question.

### 5.4 Trace a reported figure

> Check \[figure] against the results in this conversation. List the source, model, data window, units and uncertainty where provided. Identify any information that cannot be verified.

## 6. Black Friday and Cyber Monday (BFCM) stress test

### 6.1 The peak-week incrementality forecast

> Check whether \[model] covers Black Friday and Cyber Monday dates \[dates]. Show supported historical outcomes and channel saturation. Label any forecast separately and state its actual planning horizon.

### 6.2 Compare discount assumptions

> Using the offer prices, costs and volumes I supply, outline a margin sensitivity table. Keep these assumptions separate from measured Lifesight results. Identify missing inputs before calculating.

### 6.3 The post-BFCM diagnostic

> Compare covered holiday results with \[baseline period]. Flag source gaps and spend anomalies. Report variance against a forecast only if I supply one or a matching plan is available.

### 6.4 The Q1 carryover read

> Show available channel trends after \[holiday window]. Explain what can be measured and what additional cohort or retention data is needed to estimate longer-term effects.

## A note on safety

Read access can store previews and create temporary scenarios. Later optimizations can remove superseded temporary scenarios in the same conversation. Save and promotion requests require separate permissions. Changing the Lifesight workspace default leaves live ad spending and payments unchanged. Share only information you are authorized to use.

<br />