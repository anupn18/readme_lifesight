---
title: Activate Facebook Conversation Feed
deprecated: false
hidden: false
metadata:
  robots: noindex
---
This guide will walk you through the process of activating and setting up Lifesight's real-time footfall measurement solution on Facebook.

Prerequisites:

To activate Lifesight’s Measurement solution on Facebook, we’ll need the following details:

* Ad Account ID
* List of locations/stores to monitor (Recommended at least 10 stores)
* Minimum of 3Mn Ad impressions volume expected
* Dataset ID

Lifesight will run a feasibility check with all the locations provided in order to confirm the required volume needed will be met.​

## **How to setup Footfall Measurement on Facebook**

Below are the steps you need to take to begin measuring in-store visits in real-time:

1. Lifesight will assist in creating the offline data set.

2. Assign an Ad Account to the offline data set, you can do that by the following steps:

Steps to create and link new dataset for offline event set : -

Login to Meta account >> Navigate to the required Ad account where you want to create the dataset.

1. Click connect data sources.
2. Select the offline option from the pop up window.​

![](https://files.readme.io/efca6794f542ef8ed4b4bece662131feb7dda251420fd392c338ff85e0d18cf1-image.png)

​

3. Give the name to the new data set. Click create.<br />

   ![](https://files.readme.io/51fca85e15309d483295e4afa199c8a6b4f873b46dd25de5bba4c907001a6b2a-image.png)

   ​

4) In the next pop up window, select option I don’t have a website. Click continue<br />​

   ![](https://files.readme.io/ee9121c08fc6017f73555b5ee15f0979b63b58a89f6b6916dc15970d816570fe-image.png)
5) Select do it yourself in the setup method popup window. Click next<br />

   ![](https://files.readme.io/7295309d608bc2e29f984aa84f3f13dec75891186a4b84e3877fc8ccbef987f7-image.png)

​6. Select Meta pixel and conversion API option. Click next.<br />

![](https://files.readme.io/10f031c44d02811ab5e6b8e5d5263b5a89b33d736d5023c11035023afb8c3208-image.png)

​​7.Select set up with partner integration. Click next<br />​

![](https://files.readme.io/d0e383f5eceac8383cd6b6d9617640966a78d07dbdc837a2e0785e3c8080ae5e-image.png)

​

8.Don’t choose any partner. Click close button.<br />​

![](https://files.readme.io/fda0b209cdec50f353c61418cb8033c6644a8774e495ab027d190bbeec97a29d-image.png)

​

9.Created data source will be reflecting under data sources for that add account.<br />​

![](https://files.readme.io/242be3439ee2dc75e6fed4cdbad23d5e66da293fe8d5336006bfa12dad819a24-image.png)

​

10.Please make sure the created dataset id is shared with Lifesight business manager.

Lifesight Business manager ID : **270079023746392**<br />​

![](https://files.readme.io/f166cd9153debf771ac4234c0be7f6731ecdf1755d96c9e56ad0cd09a915874c-image.png)

​

Assign the ad account to the created Dataset ID.<br />​

![](https://files.readme.io/dde443cf55a930e0db01b2ece546ce52039f5641ca0cddc9cb8965a122a86566-image.png)

​<br />12. Use the created dataset ID in the Lifesight platform, in the event ID placeholder for that brand campaign.

![](https://files.readme.io/ebd84515c5adcb8ec53f273147da75e74bf5700c7b1030e0e159f9965b77262a-image.png)

&#x200B;**_Note : if you are running 2 regional specific campaign ( e.g.: AU & NZ ), need to create a two separate dataset ID’s with the proper naming convention._**<br />

***

After completing the above steps, notify the Lifesight team to add “**LS Billing”** to the dataset. Once the Lifesight team confirms that “**LS Billing”** has been added, please proceed with the following steps:

**1. Verify Dataset Tagging**: Ensure the dataset is tagged correctly within your campaigns in Ads Manager.

- Go to Campaign -> Adsets -> Ads
- Check the Offline Data set ID is enabled

![](https://files.readme.io/5fa9bac9e4a386779d9670d0dd36a7e674359cc9535805e51d14e8217dbdd475-image.png)

**2. Dataset Selection**: Navigate to **Business Settings > Data Sources > Datasets** and verify that the appropriate dataset is selected.<br />​

**3. Review Permissions**: Go to **Dataset > People** and enable the permissions “Manage Datasets”

![](https://files.readme.io/1f14a1649e24dc97bf57a32b0066c292610cfd7cd93b1e60cb6218f1f9d06cd9-image.png)

4. Save the Datasets

​**Please note: A separate dataset must be created for each campaign individually**

### How to Verify custom events in Meta Events Manager

To review custom events in Meta Events Manager:

![](https://files.readme.io/504f0281ffe1aa6f89adb75cf89d096d1e7420905080b1e41b79c66a508354ed-image.png)

1. Go to **Meta Events Manager.**
2. Click the **Data sources** icon in the left menu of the page.
3. Select the name and ID of your data.
4. Click the **Settings** tab at the top of the page.
5. Scroll down to **Data restrictions**.
6. In the **Manage custom event blocking** section, click **Review**.
7. In the **Action required** tab, select all of the custom events that you want to confirm or block. **Note:** You may not be able to confirm custom events that Meta has detected may contain potentially prohibited information.
8. Click **Next**.
9. Select **Confirm the custom event** or **Block the custom event**.
10. Click **Review**. A message will appear on screen if you've successfully confirmed or blocked custom events.
11. Click **Done**.<br />​

### **Reporting on Facebook**

In order to see the visits, you need to go to [Ads Manager](https://www.facebook.com/ads/manager).

* Select Campaigns, Ads sets or Ads, depending on the results that you want to view.<br />​

* By default, Lifesight will upload the visits as “Other” type.<br />​<br />You can select the Columns drop-down menu and choose **Offline conversions** to see your offline conversion reporting.<br />​

  ![](https://files.readme.io/05c8acd31f2f76230a35f50dfa2c192a42b5a4f225181ff99c4d894fe2e982c7-image.png)

  ​

  ![](https://files.readme.io/a2eb502f7ae2025a960f0ca6bdaa5deb333f9712bdb9ad719eb79aad98c50741-image.png)

* You can adjust your attribution window on the bottom-right corner by selecting **Windows Comparison**.<br />​

* To save this customized selection as a preset for future use, you can tick the **Save as preset box** in the bottom-left corner and enter a name for the preset.

We kindly ask you to setup an automated impressions report to Lifesight ([platformdelivery@lifesight.io](mailto:platformdelivery@lifesight.io)).

Any further questions reach out to : [platformdelivery@lifesight.io](mailto:platformdelivery@lifesight.io)