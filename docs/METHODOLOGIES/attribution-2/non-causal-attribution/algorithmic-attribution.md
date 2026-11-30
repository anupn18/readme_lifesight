---
title: Algorithmic Attribution
excerpt: >-
  How Lifesight learns a weight for each channel from your converting and
  non-converting journeys, and uses those weights to split every conversion's
  credit across its touchpoints.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
A shopper clicks a Meta ad on Monday, comes back through a Google Ads click on Thursday, and buys. Last Touch gives all the credit to Google, and Multi-Touch (Linear) splits it evenly between the two. Neither asks whether touchpoints from Meta or Google actually make a purchase more likely.

Algorithmic attribution, also called data-driven attribution (DDA), answers that question from your own data. Lifesight studies your customer journeys, the ones that converted and the ones that didn't, and learns how strongly each channel's touchpoints are linked to converting. The result is a weight for each channel, and every conversion's credit is split across the touchpoints in its journey in proportion to their channels' weights.

In short:

* Lifesight fits a logistic regression on your converting and non-converting journeys and turns the result into one weight per channel.
* Each conversion's credit is split across the touchpoints in its attribution window in proportion to their channels' weights. A channel without a weight counts as 1, so if every weight were 1, the result would match Multi-Touch (Linear).
* Each conversion's credit adds up to 100%. The weights change which channels get the credit; they never add conversions or revenue.

## Why use algorithmic attribution

**It learns from journeys that didn't convert.** Rule-based models only look at journeys that ended in a conversion, so a channel that appears in many of them earns credit whether or not it helps. Algorithmic attribution also learns from journeys that didn't convert, so a channel that shows up often without leading to conversions earns less.

**Credit follows contribution, not position.** Last Touch and First Touch credit a touchpoint for where it sits in the journey, and Multi-Touch (Linear) treats every touchpoint the same. Algorithmic attribution credits each touchpoint by how strongly its channel is linked to converting, wherever it appears.

**One deduplicated view across channels.** Each conversion is split once across every channel in its journey, so your totals reconcile to your actual conversions. Adding up each ad platform's own data-driven attribution usually counts some conversions more than once.

**It works with view-through modeling.** The same channel weights apply to the impressions that [view-through modeling](https://docs.lifesight.io/docs/view-through-attribution) adds to journeys.

## How credit is split

For every conversion, Lifesight looks at the touchpoints inside its attribution window:

1. **Find each touchpoint's channel weight.** A touchpoint's channel is its source, or the channel label you've given that traffic in [Rules & Labels](https://docs.lifesight.io/docs/custom-rules). A channel without a weight counts as 1.
2. **Add up the weights.** Every tracked click in the window counts: an ad click, or any other visit from a known source, such as an organic search, a referral or an email. A channel with two clicks counts its weight twice. Direct visits are left out.
3. **Share out the credit.** Each touchpoint gets its weight divided by the total.

```
touchpoint's credit = its channel's weight ÷ sum of the weights of every touchpoint in the window
```

Direct gets the credit only when there's no tracked click in the window.

### Worked example

Say your weights are 2.5 for Meta and 1.5 for Google Ads, and organic search has no weight, so it counts as 1. A shopper clicks a Meta ad on Monday and a Google Ads ad on Wednesday, then comes back from an organic search on Thursday and places a $200 order. With a 7-day window:

| Touchpoint | Weight | Algorithmic | Multi-Touch (Linear) |
| :--- | ---: | ---: | ---: |
| Meta ad click | 2.5 | 50% ($100) | 33.3% ($66.67) |
| Google Ads click | 1.5 | 30% ($60) | 33.3% ($66.67) |
| Organic search visit | 1 | 20% ($40) | 33.3% ($66.67) |
| **Total** | **5** | **100% ($200)** | **100% ($200)** |

If the shopper had clicked a second Meta ad, Meta's weight would count twice: 2.5 + 2.5 + 1.5 + 1 = 7.5. Meta's two clicks would share 66.7% of the credit, Google Ads would get 20% and organic search 13.3%.

## How the weights are calculated

Lifesight calculates your weights from your own journey data, in six steps:

1. **Build the journeys.** Lifesight collects each visitor's tracked touchpoints over a training period, using the Lifesight SDK and the [identity graph](https://docs.lifesight.io/docs/identity-graph), for journeys that converted and journeys that didn't. Each journey records how many times each channel appeared in it, and whether it ended in a conversion.
2. **Clean the data.** Journeys with no channel touchpoints are set aside, along with unusually long journeys that would skew the model. Channels with too few journeys or conversions to estimate reliably get no weight of their own, so they count as 1.
3. **Balance the sample.** Most journeys don't convert, so Lifesight samples the non-converting journeys down to the number of converting ones. The model then learns what separates the two, rather than learning mostly from journeys that didn't convert.
4. **Fit a logistic regression.** The model estimates how likely a journey is to convert from how many times each channel appears in it. Each channel gets a coefficient that shows whether its touchpoints raise or lower the odds of converting. Regularization keeps the estimates stable for channels with little data, its strength is tuned by cross-validation, and the model is checked on journeys held back from training.
5. **Measure each channel's contribution.** For each converting journey, Lifesight compares the model's predicted probability of converting with and without that channel's touchpoints. The drop is the channel's contribution to that conversion, and adding up the drops across all conversions gives the channel's total. This is known as the removal effect.
6. **Turn contributions into weights.** The contributions are normalized so they add up to 100% across channels, then expressed as one weight per channel. A weight above 1 means the channel's touchpoints count for more than a neutral touchpoint, and a weight below 1 means they count for less.

### Example: from journeys to contributions

Journeys go into the model as one row each:

| Journey | Meta | Google Ads | Email | Converted |
| :--- | ---: | ---: | ---: | :--- |
| A | 2 | 1 | 0 | Yes |
| B | 1 | 0 | 0 | No |
| C | 0 | 3 | 1 | Yes |

The model predicts each journey's probability of converting from those counts:

```
P(convert) = 1 ÷ (1 + e^−(b0 + b1 × Meta + b2 × Google Ads + b3 × Email))
```

Say the model scores journey A at 0.70, and at 0.55 with its Meta touchpoints removed. Meta contributed 0.15 to that conversion. Repeating this for every converting journey and every channel gives each channel's total contribution.

## Click-through and view-through

As with the other attribution models, Lifesight calculates algorithmic credit twice for every conversion. The **Attribution Method** setting on your attribution dashboards switches between the two:

| View | Touchpoints that share the credit |
| :--- | :--- |
| **Click-through** | Tracked clicks only. Direct gets the credit only when there's no click in the attribution window. |
| **View-through** | Tracked clicks plus the impressions added by [view-through modeling](https://docs.lifesight.io/docs/view-through-attribution). Direct gets the credit only when there's neither. |

Both views use the same channel weights, so a modeled Meta impression carries Meta's weight, just as a Meta click does.

Algorithmic credit is calculated for every attribution window (1, 2, 7, 14 or 28 days, or lifetime) and every conversion type: purchases, checkouts, sign-ups, add-to-carts and form submissions. The same weights apply to all of them.

## When the weights are updated

Algorithmic attribution is switched on 14 to 30 days after your workspace is set up, depending on how much journey data you have. Lifesight refreshes the weights monthly or on request, so they keep up with new data and new channels.

Lifesight rebuilds attribution every day from your latest journey data, using the current weights. When your weights are updated, the next daily rebuild recalculates algorithmic credit for your whole history, on every attribution window, in your reports and exports alike. There's no cut-over date where old and new weights meet: the whole period changes at once.

A weight update changes only how each conversion's credit is split between channels:

* Your conversion counts and revenue totals stay the same.
* The Last Touch, First Touch and Multi-Touch (Linear) models don't change.

If you export algorithmic results, save a copy before a weight update if you want to compare before and after.

## Guardrails

* **Credit always adds up to 100%.** Each conversion's credit is split across its touchpoints and totals one conversion, so algorithmic totals match the other models. Only the split between channels differs.
* **Weights redistribute; they don't add.** A channel gets credit for a conversion only if one of its touchpoints was tracked inside that conversion's window, whatever its weight.
* **Neutral by default.** A channel without a weight counts as 1. With every weight at 1, algorithmic credit equals Multi-Touch (Linear).
* **Direct is the fallback.** Direct gets the credit only when a conversion has no tracked click in its window or, in the view-through view, no click or modeled impression.
* **One set of weights.** The same weights apply to click-through and view-through credit, to every attribution window and to every conversion type.
* **History moves together.** When the weights change, every past period is recalculated with the new weights at once.

## Frequently asked questions

**How is algorithmic attribution different from Multi-Touch (Linear)?**\
Linear gives every touchpoint in the window an equal share. Algorithmic starts from the same touchpoints and weights each one by its channel's weight. With every weight at 1, the two give the same result.

**Are the weights calibrated to my Marketing Mix Model?**\
No. The weights are learned only from your tracked journeys; they don't use your MMM or experiment results. For incrementality-calibrated numbers, use [Causal Attribution](https://docs.lifesight.io/docs/causal-attribution), which scales each ad platform's reported conversions by an incrementality factor from your MMM or experiments.

**Do the weights make up for clicks Lifesight can't track?**\
No. The weights change how credit is split between the touchpoints Lifesight tracked, so they can't credit a channel for a conversion where none of its touchpoints were tracked. Visits inside in-app browsers, such as Facebook's and Instagram's, are tracked like any other visit, and the identity graph links a visitor's sessions across browsers and devices where it can match them. When it can't, for example when someone browses in Instagram's in-app browser and buys later in Safari without identifying themselves, the purchase's journey has no Instagram touchpoint, and its credit goes to the touchpoints that were tracked, or to direct. [View-through modeling](https://docs.lifesight.io/docs/view-through-attribution) recovers part of that influence in the view-through view, and [Causal Attribution](https://docs.lifesight.io/docs/causal-attribution) starts from the ad platforms' own reporting.

**Why does a channel have a weight below 1?**\
Its touchpoints are linked to converting less strongly than a neutral touchpoint, for example because they appear often in journeys that don't convert. They still earn credit, just a smaller share.

**Why don't these results match Google Ads' or Meta's data-driven attribution?**\
Each platform models only its own touchpoints, with its own data and attribution windows, and claims conversions independently, so the platforms' numbers added together often exceed your actual conversions. Lifesight splits each conversion once across every channel in a deduplicated journey, so its totals reconcile to your actual conversions.

**What happens to my reports when the weights are updated?**\
The next daily rebuild recalculates algorithmic credit for your whole history. Conversion counts, revenue totals and the other attribution models stay the same; only the split between channels changes.

**Why do past numbers sometimes change slightly when the weights haven't?**\
Each daily rebuild uses your latest journey data. Late-arriving data and new identity matches can complete older journeys, which can shift past credit slightly between channels.

**Can I use my own weights?**\
Yes. Send your weights to [support@lifesight.io](mailto:support@lifesight.io), and see [How to set up custom attribution weights](https://docs.lifesight.io/docs/custom-attribution-weights).

**Why isn't algorithmic attribution available in my workspace yet?**\
It's switched on 14 to 30 days after setup, once there's enough journey data to estimate the weights. If you still don't see it after that, contact [support@lifesight.io](mailto:support@lifesight.io).

***

**Related:** [Single-Touch Attribution](https://docs.lifesight.io/docs/single-touch-attribution) · [Multi-Touch Attribution](https://docs.lifesight.io/docs/multi-touch-attribution) · [View-Through Modeling](https://docs.lifesight.io/docs/view-through-attribution) · [Causal Attribution](https://docs.lifesight.io/docs/causal-attribution)
