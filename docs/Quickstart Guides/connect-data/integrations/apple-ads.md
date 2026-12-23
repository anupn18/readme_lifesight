---
title: Apple Ads
excerpt: Bring your Apple Ads App Store and Apple Maps campaigns into Lifesight.
deprecated: false
hidden: false
metadata:
  description: >-
    Set up the Apple Ads integration, now in beta, to bring App Store and Apple
    Maps campaign data into Lifesight. See the required role, data and
    limitations.
  robots: index
---
<Callout icon="📘" theme="info">
  ### Beta

  Apple Ads is a **beta** integration. The connection steps and the data it brings in may change before it is generally available. If anything looks wrong, contact support with the integration name and what you saw.
</Callout>

Connect Apple Ads to bring your daily spend and performance from App Store and Apple Maps campaigns into Lifesight, alongside your other channels.

## What Lifesight brings in

Lifesight follows the Apple Ads account structure:

- **Account**: your Apple Ads account
- **Campaign**: App Store or Apple Maps campaigns
- **Ad Group**
- **Ad**

| Data               | What it includes                                                                      |
| :----------------- | :------------------------------------------------------------------------------------ |
| Performance        | Impressions, taps, spend                                                              |
| App Store results  | Installs (from taps and from views), new downloads, redownloads, pre-orders           |
| Apple Maps results | Directions, website taps, calls, shares, _Get the App_ taps                           |
| Cost               | Spend in your account currency, converted to your workspace currency                  |
| Hierarchy          | Campaign, ad group and ad names, IDs and status                                       |
| Campaign details   | Campaign type (App Store or Apple Maps), bid strategy, countries, start and end dates |

<Callout icon="📘" theme="info">
  ### Data granularity

  Data is daily, at ad level, for both App Store and Apple Maps campaigns.
</Callout>

<Callout icon="🚧" theme="warn">
  ### Not available from Apple Ads

  Apple Ads does not provide revenue, in-app events or SKAdNetwork data. Bring these in from your mobile measurement partner or App Store Connect.
</Callout>

## Before you start

<Callout icon="🚧" theme="warn">
  ### Required role

  You need an Apple Account that can sign in to [Apple Ads](https://ads.apple.com) with an **Admin** or **Campaign Group Manager** role. Only these roles can grant access to Lifesight.
</Callout>

<Callout icon="📘" theme="info">
  ### Read Only access is enough

  Lifesight only reads your reports and campaign settings. It never creates, changes or deletes anything in Apple Ads.
</Callout>

When Apple asks which level of access to give **Lifesight Software Pte Ltd.**, choose the option in bold:

| Apple Ads option | What it allows                                                              | For Lifesight                                               |
| :--------------- | :-------------------------------------------------------------------------- | :---------------------------------------------------------- |
| **Read Only**    | Read reports and view campaigns for all campaign groups                     | **Choose this.** It is all Lifesight needs.                 |
| Limited Access   | Read reports and manage or view campaigns for selected campaign groups only | Works, but only the selected campaign groups are brought in |
| Read and Write   | Read reports and manage campaigns for all campaign groups                   | Not needed. Lifesight does not make changes.                |

## Connecting Apple Ads

1. Go to **Data > Integrations** and click **Add Integration**.

2. Search for **Apple** and click **Connect** on the **Apple Ads** tile.

   ![](https://files.readme.io/990b2b00b2f6e74e6848ddbb1ac0e5800123b2f8eee4773e75c3fcdc84be03bb-01-add-integration-apple-ads.png)



3. Sign in with the Apple Account that has access to your Apple Ads account. You can enter your email or phone number, or use **Sign in with Passkey**. Complete two-factor authentication if Apple asks for it.<br />

   ![](https://files.readme.io/104019a0993e8d96215346fd70b3fc4a904503854c66c927bc258a4afc0e3d86-02-sign-in-with-apple.png)



4. On the **Grant Access to Lifesight Software Pte Ltd.** page, select your account under **Account Name**, choose **Read Only**, and click **Grant Access**.<br />

   ![](https://files.readme.io/c1c2949b41d54bb0c23e90ac1c559964615afae569228f014496c968303f3e29-03-grant-access-read-only.png)



5. Apple asks you to confirm read only access. Click **Grant**.<br />

   ![](https://files.readme.io/1d0bdfcd4a8c476151ac4e08b61fe498ada7e635cf54c440a3228deee9595637-04-confirm-grant.png)



6. You return to Lifesight, which shows **Connected**. Click **Continue**. To use a different Apple Account, click **Change account**.<br />

   ![](https://files.readme.io/358f3b85caca38245086873d1a8b45ec3d242eaa846cabc6fbe62b8deba24aee-05-authenticated-continue.png)



7. On **Select Accounts**, tick the Apple Ads accounts to bring in. Each account shows its ID, currency, time zone and status. Click **Connect**.<br />

   ![](https://files.readme.io/50579edd8d06330b0ca6bfaa8673517eb973fb51daabb79f3a5813b2372ac835-06-select-accounts.png)



<Callout icon="📘" theme="info">
  ### More than one Apple Ads account?

  If your ad accounts are in the same Apple Ads account, they all appear in step 7 and you can select them together. Connecting more than one Apple Ads account (each with its own sign-in) is not supported yet. If you need to, contact the Lifesight team and we'll help you set it up.
</Callout>

Apple Ads now appears on the **Integrations** page with the status **Syncing**.<br />

![](https://files.readme.io/6dc97796b235feabf803c37f90050ea9e13cbe6f7b9e14cc831a8802b65b1235-07-integration-syncing.png)

<br />

<Callout icon="📘" theme="info">
  ### First sync

  The first sync brings in your history, so it can take a few hours. The status changes to **Healthy** when it finishes.
</Callout>

## After connecting

**Classify the campaigns.** Go to **Data > Data Taxonomy** and assign your Apple Ads campaigns to the right channels and tactics, so they appear correctly in your models.

**Manage access.** You can change or remove Lifesight's access at any time in Apple Ads, under **Account Settings > API**.

<Callout icon="🚧" theme="warn">
  ### Removing access

  If you remove Lifesight's access in Apple Ads, the integration stops syncing. Data already brought in stays in Lifesight. If you switch to **Limited Access**, only the selected campaign groups are brought in from then on.
</Callout>

***

## Troubleshooting

**I don't see any accounts on Select Accounts.**<br />
Check that the Apple Account you signed in with has an Admin or Campaign Group Manager role on the Apple Ads account, and that you clicked **Grant** on Apple's confirmation. Then connect again.

**I have more than one Apple Ads account.**<br />
If your ad accounts are in the same Apple Ads account, select them all on **Select Accounts**. Connecting more than one Apple Ads account (each with its own sign-in) is not supported yet. Contact the Lifesight team and we'll help you bring in the others.

**Some campaigns are missing.**<br />
If you chose **Limited Access**, only the campaign groups you selected are brought in. In Apple Ads, go to **Account Settings > API** and change Lifesight's access to **Read Only**.

**Apple Ads has stopped syncing.**<br />
Lifesight's access may have been removed or changed in Apple Ads. Reconnect from **Data > Integrations**. If the problem continues for more than a day, contact support with the integration name and the time the errors started.

## Next up

- [Google Ads](https://docs.lifesight.io/docs/google-ads)
- [Meta Ads](https://docs.lifesight.io/docs/meta-ads)
- [Microsoft Ads](https://docs.lifesight.io/docs/microsoft-ads)