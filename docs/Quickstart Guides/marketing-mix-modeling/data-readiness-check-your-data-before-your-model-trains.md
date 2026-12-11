---
title: 'Data readiness: Check your data before your model trains'
excerpt: >-
  Find what blocks your model, see which channels your data can measure, and
  start Configuration from your own data.
deprecated: false
hidden: true
metadata:
  robots: index
---
Data readiness checks your marketing mix model's input data before it trains, so you find problems in minutes instead of after a failed run. It shows what blocks your model, how well your data can measure each paid channel, and sets your model's starting configuration from what it finds.

Data readiness is a step in **Create model**, between **Variables** and **Configuration**.

_\[Image: Data readiness step with verdict, readiness score and channel table. Screenshot needed: use a model whose checks run all the way through]_

## Catch data problems before they cost a training run

Data readiness runs 55 checks on your model's input data. They fall into three groups.

**Problems that stop a model from training**

- Missing or duplicate dates
- Values that are not numbers
- Gaps in the data
- Negative spend
- An outcome that never changes
- Too little history

**Problems that can distort results**

- Spikes and level shifts (sudden, lasting jumps or drops) in the outcome or spend
- Stretches of data that look filled in rather than recorded
- An incomplete last period
- Controls (non-media factors such as price or promotions) that start late or stop early

**How well each paid channel can be measured**

- Flat spend, which leaves the model nothing to learn from
- Channels that always move together, which makes it hard to split credit between them
- Too short a window to separate seasonal patterns from media

## Run the checks

1. In **Create model**, on **Variables**, pick a data model or upload a CSV and map your columns.
2. Go to **Data readiness**. For a CSV, the checks run while you wait. For a data model, the checks already ran when the data model was built, so your result is ready.
3. Review your results, fix anything that blocks the model, then go to **Configuration**.

Data readiness runs every time a data model is built and stores the result. Everyone who opens that data model sees the same answer.

## Read your results

**Verdict and readiness score**

The top of the page shows your verdict: **Blocked** or **Ready to configure**. Next to it is your readiness score.

**Channel table**

Each paid channel gets a row with four columns:

- **What to do:** the recommended next step for that channel.
- **Why:** the checks behind the recommendation.
- **Readiness:** a score from 0 to 100 on how well your data can measure the channel.
- **Carryover:** how long the channel's effect lasts after you spend.

Open **Details** on any channel to see every check that flagged it.

_\[Image: channel table with Details open. Screenshot needed: use a model whose checks run all the way through]_

**What the readiness score means**

The score comes from six parts: spend variation, share of periods with spend, history, overlap with other channels, link to the outcome, and lift tests.

| Score       | What it means                                               |
| ----------- | ----------------------------------------------------------- |
| 70 or above | Your data measures the channel well.                        |
| 45 to 69    | Your data measures the channel, with less certainty.        |
| Below 45    | The model uses the default carryover range for the channel. |

Based on the score and checks, **What to do** tells you whether the channel is measurable, should use the default range, should be combined with another channel, or needs a geo or time test.

**Pre-modelling brief**

The **Pre-modelling brief** sums up what the checks found in plain words. Read it before you move on to Configuration.

## Fix what blocks your model

When a check blocks your model, you have three ways to fix it:

- Click **Fix in Variables** to change your mapping or data.
- Apply the suggested repairs.
- Change the modeling window to leave out the problem stretch.

Then click **Re-run checks**.

If you uploaded a CSV, you need to fix blocking checks before you can continue. If you used a data model, Data readiness shows the result but does not stop you from moving on. We recommend fixing blocking checks either way, so your model trains on data it can trust.

_\[Image: DA 1 - Blocked result.png]_

## Start Configuration from your own data

Data readiness writes starting values into **Configuration**, based on your data:

- Modeling window and training split (how much data trains the model and how much tests it)
- Calendar terms (seasonality and holiday effects), kept on when your spend follows the season
- Adstock bounds per channel (how long a channel's effect carries over)
- Saturation bounds per channel (the point where more spend brings smaller returns)
- Change points (dates where your baseline shifts)
- Links for the causal graph (how your channels and outcomes affect each other)

For the modeling window, you can also pick another option: after warm-up, after a level shift, or the whole file.

Every value set this way shows the marker **From data checks**. You can change any of them. Once you edit a value, it is yours, and re-running the checks never overwrites it.

_\[Image: Configuration step with values marked From data checks. Screenshot needed: use a model whose checks run all the way through]_

On **Review & Submit**, the **Data readiness** row sums up the checks before you submit your model.

## Put test budget where your data falls short

Some channels can't be measured well from data alone. For example, spend may barely change, or it may always move with another channel. When **What to do** says a channel needs a geo or time test, that channel is a strong candidate for your next experiment. This puts your test budget where it adds the most to your model.

## Frequently Asked Questions

### Does Data readiness change my model settings?

It sets starting values in Configuration and marks each one **From data checks**. You can change any of them. Once you edit a value, re-running the checks will not overwrite it.

### Can Data readiness stop me from creating a model?

When you upload a CSV, you must fix blocking checks before you continue. When you use a data model, the step shows the result but does not stop you.

### What does the readiness score mean?

It is a 0 to 100 score per paid channel, built from six parts: spend variation, share of periods with spend, history, overlap with other channels, link to the outcome, and lift tests. Below 45, the model uses the default carryover range. From 45 to 69, the data measures the channel with less certainty. 70 or above means the data measures it well.

### Do I need to run the checks again on a data model?

No. The checks run each time the data model is built, and the result is stored. It is ready when you open Create model. After you make changes, click **Re-run checks** to see an updated result.

### Does Data readiness run when I retrain a model?

No. Data readiness runs when you create a model. It does not show when you retrain one.

### What should I do with a channel that needs a geo or time test?

Your data alone can't measure that channel with confidence. Plan a geo or time test for it, then add the result to your model as a calibration entry.
