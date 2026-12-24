---
title: Tiktok Ads
excerpt: >-
  Bring your TikTok Ads spend, performance, creatives and budgets into
  Lifesight.
deprecated: false
hidden: false
metadata:
  robots: index
---
## What Lifesight brings in

Lifesight follows the TikTok Ads account structure:

- **Account**: your TikTok ad account
- **Campaign**
- **Ad Group**
- **Ad**
- **Creative**: the video an ad uses. A standard ad has one creative, and a Smart+ ad can have several.

| Data             | What it includes                                                                                                                                                                                                                                          |
| :--------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Performance      | Spend, impressions, clicks, purchase revenue and ROAS                                                                                                                                                                                                     |
| Creative results | Reach, frequency, video plays, 2-second and 6-second views, 25%, 50%, 75% and 100% completions, average watch time, likes, comments, shares, follows, profile visits, conversions, purchases, add to carts, checkouts, registrations and form submissions |
| Creative details | Ad format, ad text, call to action, landing page, and the video used in the ad                                                                                                                                                                            |
| Budgets          | Campaign and ad group budgets, budget type, status, schedule, bid strategy and bid                                                                                                                                                                        |
| Cost             | Spend in your account currency, converted to your workspace currency                                                                                                                                                                                      |
| Hierarchy        | Campaign, ad group and ad names and IDs, and the campaign objective                                                                                                                                                                                       |

<Callout icon="📘" theme="info">
  ### Data granularity

  Data is daily, at ad level. The first sync brings in up to two years of spend and performance, and the last 90 days of creative results.
</Callout>

## Before you start

<Callout icon="🚧" theme="warn">
  ### Required access

  Sign in with a TikTok For Business login that has **Admin** or **Operator** access to the ad accounts you want to connect. A login with view-only access can share reports, but TikTok will refuse any budget change sent from Lifesight.
</Callout>

<Callout icon="📘" theme="info">
  ### Lifesight never makes changes on its own

  Syncing only reads your data. Lifesight sends a change to TikTok only when someone in your workspace reviews a budget, bid or status change in **Deploy** and applies it. It never creates or deletes campaigns, ad groups, ads or creatives.
</Callout>

## Permissions to grant

When you connect, TikTok shows a list of permissions for the **Lifesight Marketing API App**, with every box ticked. Lifesight needs the permissions in the first table. The second table lists permissions worth keeping so that you don't have to reconnect as Lifesight adds more insights. You can untick the rest.

### Needed today

| Permission on TikTok's screen                      | What Lifesight uses it for                                                                                                                                                                                                                                                                                                                      | If you untick it                                                                                     |
| :------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| **Read Public User Information**                   | Identifies the TikTok login that granted access. TikTok requires it, so it cannot be unticked.                                                                                                                                                                                                                                                  | Not applicable                                                                                       |
| **Ad account management > Ad account information** | Lists the ad accounts your login can reach, so you can choose them on **Select Accounts**. Lifesight only reads this.                                                                                                                                                                                                                           | Your ad accounts may not appear on Select Accounts.                                                  |
| **Reporting** (keep the whole group)               | Reads daily spend, impressions, clicks, conversions, video and engagement results for every ad. This group is read-only. It also covers the **Ad insight report**, **Creative fatigue insight**, **Media Mix Modeling (MMM) data report**, **GMV Max reports** and **Upgraded Smart+ report**, which Lifesight can draw on as it adds insights. | Nothing syncs.                                                                                       |
| **Ads management > Campaign**                      | Reads campaign names, objective, status and budget. Lets Lifesight update a campaign's budget or status when you apply a change in Deploy.                                                                                                                                                                                                      | Spend still syncs. Campaign budgets are not brought in, and Deploy cannot change campaigns.          |
| **Ads management > Ad group**                      | Reads ad group names, status, budget, schedule and bid strategy. Lets Lifesight update an ad group's budget, bid or status when you apply a change in Deploy.                                                                                                                                                                                   | Spend still syncs. Ad group budgets and bids are not brought in, and Deploy cannot change ad groups. |
| **Ads management > Ad**                            | Reads what each ad is: its format, text, call to action, landing page and the video it uses. Lets Lifesight pause or resume an ad when you apply that change.                                                                                                                                                                                   | Creatives shows results for each ad, but not the creative behind it.                                 |
| **Creative management > Video management**         | Reads the cover image and preview of the videos used in your ads, so Creatives can show each creative. Lifesight does not upload, edit or delete creative assets, and the only option inside is **Read video library**.                                                                                                                         | Creatives shows no thumbnails or previews for video ads.                                             |

**Campaign**, **Ad group** and **Ad** each open into several options, including a read option (for example **Read Ad Groups**) and a create and update option (for example **Create and update ad groups**). Keep them all ticked. The read option is what brings budgets and creative details into Lifesight. The create and update option is what lets a change you apply in Deploy reach TikTok. With only the read options, Lifesight still shows budgets and creative details, but TikTok refuses those changes. If you do not plan to use Deploy, the minimum is the read option under each of **Campaign**, **Ad group** and **Ad**.

<Callout icon="🚧" theme="warn">
  ### Without Campaign and Ad group, budgets are not brought in

  Lifesight reads budgets through **Ads management > Campaign** and **Ads management > Ad group**. If you leave them unticked, budgets are not brought in and Deploy cannot send budget changes to TikTok. Spend and performance still sync.

  Because part of the sync is skipped, TikTok Ads shows **Partially synced** on the **Integrations** page, and Cockpit may flag it as an error. If you left these permissions out on purpose, you can ignore that. The same happens if you leave out **Ad**, where the creative details are what is skipped.
</Callout>

<Callout icon="📘" theme="info">
  ### Keep the whole Ads management group ticked

  The simplest and safest choice is to leave the whole **Ads management** group ticked instead of picking items inside it. Lifesight uses **Campaign**, **Ad group** and **Ad** from it today. The full group is also the setting confirmed to work for Smart+ campaigns, where Lifesight reads the creatives inside each Smart+ ad, and it includes the recommended items below.
</Callout>

<Callout icon="📘" theme="info">
  ### Geo holdout and scale-up experiments

  Geo experiments need no extra TikTok permission. The ones above already cover them: **Reporting** for results by market, and **Campaign** and **Ad group** for reading or changing where an ad group runs and how much it spends.
</Callout>

### Recommended, to avoid reconnecting later

Lifesight does not read these yet, and would only ever read from them. Keeping them ticked now means new insights can appear without a reconnect.

| Permission on TikTok's screen                     | What it would let Lifesight read                                                                                                                             | If you untick it                                         |
| :------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------- |
| **Ads management > GMV Max**                      | TikTok Shop GMV Max campaigns, which TikTok keeps apart from all other campaigns.                                                                            | No effect today. GMV Max would need a reconnect later.   |
| **Ads management > Search ads**                   | The keyword settings of your TikTok Search Ads campaigns, such as negative keywords.                                                                         | No effect today.                                         |
| **Ads management > Change log**                   | The history of edits made to your campaigns, ad groups and ads in TikTok, such as budget, bid and status changes. This helps explain a shift in performance. | No effect today.                                         |
| **Creative management > Image management**        | The images used in image and carousel ads, so Creatives can show them. The only option inside is **Read image library**.                                     | No effect today. Image ads would stay without a preview. |
| **Creative management > TikTok posts management** | The TikTok post behind an ad that promotes an existing post (Spark Ads), so Creatives can show it. Only the query options are needed.                        | No effect today. These ads would stay without a preview. |
| **Audience management > Read custom audiences**   | The names and sizes of the custom audiences your ad groups target.                                                                                           | No effect today.                                         |

### Not needed

Lifesight does not use these permissions, so you can untick them:

- In **Ad account management**: Terms and agreements, Pangle block list management, Pangle audience packages, Business Center
- In **Audience management**: Create and update custom audiences, Share custom audiences
- **App management**
- **Pixel management**
- **Measurement**
- **Offline events management**

Inside **Ads management**, Lifesight does not use **Split test**, **Account optimization** or **Campaign label (management)** either. They stay ticked when you keep the whole group, which is what we recommend.

## Connecting TikTok Ads

1. Go to **Data > Integrations** and click **Add Integration**.

2. Search for **TikTok** and click **Connect** on the **TikTok Ads** tile.<br />

   ![](https://files.readme.io/ad6ffe9042fb836dec7628a2fb75a320e40c296648c36fcad00e674a6fbedd8c-01-add-integration-tiktok-ads.png)



3. On **Connect TikTok Ads**, click **Sign in**. TikTok opens in the same tab. Log in to TikTok For Business if TikTok asks you to.<br />

   ![](https://files.readme.io/f4486d8d5351d1e4316f28cd98c742f6bc77fbb7aad6c66aa7af0da8fb3718a8-02-sign-in-with-tiktok.png)



4. TikTok shows the permissions the **Lifesight Marketing API App** is requesting. Check the login shown at the top. To use a different one, click **Switch account**. The next screenshots show the needed and recommended permissions ticked, and everything else unticked. Under **Ad account management**, keep only **Ad account information** ticked.<br /><br />

   ![](https://files.readme.io/5174bcb66e4a94e8a741ce5d679e18d9d359a57946baf2c19eff98782ba19dfa-03-permissions-ad-account.png)



5. Scroll down. Keep the whole **Ads management**, **Reporting** and **Creative management** groups ticked. Each should show a tick, not a dash. Untick **App management** and **Pixel management**.<br /><br />

   ![](https://files.readme.io/1cc13a76342df7ad8c00d8b95161604675a3ce55252c587d9754fe5a26b02db8-04-permissions-groups.png)



6. Under **Audience management**, keep only **Read custom audiences** ticked if you are granting the recommended permissions. Untick **Measurement** and **Offline events management**.<br /><br />

   ![](https://files.readme.io/b0c6b4491d84abdf0e85984a80b41788dd7b9a347f3a0b8fb640bb19b43da4de-05-permissions-audience-management.png)



7. Click **Confirm**. If TikTok asks you to verify your identity, click **Send Code**, enter the code TikTok emails you, and click **Confirm**.<br />

   ![](https://files.readme.io/d160d24f73174e6001337a5b3667daf005ddaf97b974b4375b5b52f488956b5b-06-verify-identity.png)



8. You return to Lifesight, which shows **Connected**. Click **Continue**. To use a different TikTok login, click **Change account**.<br />

   ![](https://files.readme.io/e7523248a5b81b5fa11d8f95fd1c548b48fad486b3a7a8068489d4a4a20f2d3f-07-authenticated-continue.png)



9. On **Select Accounts**, tick the ad accounts to bring in. Each account shows its name and ID. Click **Connect**.<br />

   ![](https://files.readme.io/049383f09e0d9c3093c2da97832f2f66f8170a68cb610382f2dda81ea0ff470d-08-select-accounts.png)



TikTok Ads now appears on the **Integrations** page with the status **Syncing**.

<Callout icon="📘" theme="info">
  ### First sync

  The first sync brings in your history, so it can take an hour or more. The status changes to **Healthy** when it finishes.
</Callout>

## After connecting

**Classify the campaigns.** Go to **Data > Data Taxonomy** and assign your TikTok campaigns to the right channels and tactics, so they appear correctly in your models.

**Manage access.** You can review or remove Lifesight's access at any time in TikTok For Business, under **User Settings**.

<Callout icon="🚧" theme="warn">
  ### Changing permissions later

  Permissions are set when you connect. To add one you left out, the person who connected TikTok Ads has to reconnect it and tick the permission. Contact the Lifesight team and we'll enable the reconnect for you.
</Callout>

<Callout icon="🚧" theme="warn">
  ### Removing access

  If you remove Lifesight's access in TikTok, the integration stops syncing. Data already brought in stays in Lifesight.
</Callout>

***

## Troubleshooting

**I don't see any accounts on Select Accounts.**<br />
The TikTok login you used has no access to an ad account. Connect again, click **Switch account** on TikTok's permission screen, and choose a login with Admin or Operator access to the ad account.

**Spend is syncing, but budgets or creative details are missing.**<br />
**Ads management** was not granted when TikTok Ads was connected. Reconnect and keep the whole **Ads management** group ticked.

**TikTok Ads shows Partially synced, or Cockpit flags it as an error.**<br />
Part of the sync was skipped because a permission was not granted, most often **Campaign**, **Ad group** or **Ad** under **Ads management**. Spend and performance are not affected. If you left those permissions out on purpose, you can ignore the message. If you want budgets or creative details, reconnect and tick them. If spend also looks out of date, contact support.

**Creatives shows no thumbnails or previews.**<br />
**Creative management > Video management** was not granted. Reconnect and keep it ticked.

**A change I applied in Deploy was refused.**<br />
Either the manage options under **Campaign** and **Ad group** were not granted, or the TikTok login that connected has view-only access to the ad account. Reconnect with a login that has Admin or Operator access and keep every option under **Campaign**, **Ad group** and **Ad** ticked.

**Image ads or ads made from TikTok posts have no preview.**<br />
Lifesight shows previews for video ads only at the moment.

**My TikTok Shop GMV Max spend is missing.**<br />
Lifesight does not bring in GMV Max campaigns yet.

**TikTok Ads has stopped syncing.**<br />
Lifesight's access may have been removed in TikTok, or the login that connected may have lost access to the ad account. Reconnect from **Data > Integrations**. If the problem continues for more than a day, contact support with the integration name and the time the errors started.

## Next up

- [Google Ads](https://docs.lifesight.io/docs/google-ads)
- [Meta Ads](https://docs.lifesight.io/docs/meta-ads)
- [Microsoft Ads](https://docs.lifesight.io/docs/microsoft-ads)
