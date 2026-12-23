---
title: Measure Digital Campaigns
deprecated: false
hidden: false
metadata:
  description: >-
    Learn how to measure store visits from digital campaigns in Lifesight.
    Create a visits tracker, choose partners and places, and add your click
    tracker.
  robots: index
---
# Creating a Visits Tracker

Our Measurement module works using a pixel based implementation in your respective DSP or ad network. To begin, you will need to complete the “Add Measurement” process that will then generate the pixel (tag) to be implemented. This will allow the tool to generate reports that you can use to attribute your campaigns to offline store visits as well as optimize your campaigns.

- [ ] Click on the Create measurement button displayed on the right corner of the visits list page.

![](https://files.readme.io/575c213ed9abdd80be20942f0ec6b94c8c293fcf6ef30b4e4d7f9e28aa450c5c-image.png)

- You can measure visitors to brand stores through digital campaigns.
- You can measure visitors to brand stores from your OOH/DOOH campaigns.

The Add Measurement wizard involves 4 Steps. You will need to enter several pieces of information to complete this process. Please prepare the information before you begin so you can easily generate the pixel and implement them.

You will require the following information:

- [ ] Flight – How long you will be running your campaign. You may also specify your preferred attribution window
- [ ] Partners – Which Delivery Partners you will be running your campaigns on.
- [ ] Budgets – How much you are spending on each Partners
- [ ] Places – Where you want to attribute your campaigns to.
- [ ] Competitors - You can add max 3 brands as competition.
  <br />
  # **Step 1 - Campaign name and Flight**

<Image src="https://files.readme.io/ee9d16c47f5cf4c400c6bee268771cdb3a9c97ead2572f291b7cda9e922e7c04-image.png" border={true} framed={true} />


- [ ] Campaign Name: Enter a meaningful name to represent your campaign (i.e. Summer Campaign, New Year Promo, Holiday Campaign, etc.)
- [ ] Campaign Flight: You can set campaign flight dates by selecting the campaign start and end dates accordingly.
- [ ] Attribution Flight: Set the attribution start and end date if you want to manually set the attribution window. If you don’t wish to set the attribution date manually, the system will automatically set the attribution window.
- [ ] Override Checkbox: If you need to override the default attribution period, you can check the Override checkbox to set your own attribution start and end date.

# **Step 2 - Select Media Partner, Partner Budget & Impressions**

Select Channels : Choose from a list of Channels that you are running your digital campaign on.

<Image src="https://files.readme.io/5dd17813d65cd8a162c838c63427c3c8705dc510a5c821f632ee85d8b208e8f6-image.png" framed={true} />

Partner Budget: Mention partner wise planned budget. Mentioning exact budgets would help in determining correct partner wise Cost per Visit  (CPV).

Partner Impressions: Based on the campaign booked activity please add estimated impressions/contacts as per the media plan.

![](https://files.readme.io/1436a282770c00314c07942c0c254cea9eca2dfcc414c655afe5e81342a1b527-image.png)

Enable Conversion Data: In case you want to enable the In-flight optimization feature for Facebook, TTD or Google Marketing Platform ( Display and Video 360), you can enable conversion data to send daily footfall data directly to these partner platforms.

# **Step 3 - Select Places**

![](https://files.readme.io/f3fa3fd248f53b2634bae4c48edf3444838de7052da763687194d3aacac94d4d-image.png)

In Step 3, you have to select the places you want to track for your attribution places (also known as conversion places). This will be the locations you want to attribute your ad views/clicks/engagements to. To add places, you will need to search places either by Brands (i.e. Starbucks, KFC, McDonald's, etc.) OR Categories (i.e. Fast Food, Restaurant, Cinemas, etc) with further filtration available by ‘States’ and ‘Cities’. By default, the search will be limited to the country you operate in.

Search Result: After you click Search, a list of locations will be displayed. In the example above, a search for Adidas in the state of Karnataka with city as Bangalore  was done and there were 16 places found.

Select Places : You can select multiple locations manually by clicking the checkbox from the list of available places.  You can also 'Select All' to do so.

'Remove All' can be used to remove specific checked locations using the button above the list.

# **Step 4 - Select Competitors**

You can select upto three competitor brands to measure your campaign against. The system will automatically pick up the competitor store closest to your attributed brand store.

![](https://files.readme.io/743cefaa384d5ce91528ee4fe441ba8c9574048bee84866a2b81cf95ac6ffcd0-image.png)

Note: This screen is available for check only if adding of attribution places is done by 'brands' search. This feature is not available if places are added by ‘category’ search. Adding competitors will help you evaluate the performance of your own brand against them. This step is optional and you can simply skip it if you don’t wish to add competitors.

Once competitors are done adding, hit ‘Add Measurement’.

The attribution campaign has now been created successfully and this has generated specific pixels (tags) for each of your media partners.

# Step 5 – Copy Tracker

In Step 5, select the ‘Channels’ that you have selected at time of tracker creation from the dropdown menu. Then select the 'Creative' type.

You can now copy the tracking code and paste in your respective selected media partner interface.

![](https://files.readme.io/7b22edf94094a91075f7283a32d050f414ebabec3a846a26214487ecb50faa85-image.png)

The trackers will look similar to the above figure.

Please note that trackers are media partner specific with macros embedded in them for value substitution. Macro parameters in trackers will change basis the media partner used.

# Step 6 - Add landing page to click tracker

As shown below, replace the part after “\&redirect=” from the click tracker with an encoded landing page URL.

Example:

Click tracker before adding the landing page

```
https://pixel.ad.lifesight.io/pixel/event/D2KJ2M?event=CLICK&channel=gmp&cv=[cv]&cachebuster=${CACHEBUSTER}&cid=${CAMPAIGN_ID}&crid=${CREATIVE_ID}&db_redirect=NO&app=${SOURCE_URL_ENC}&redirect=[urlencoded_redirect_url]
```

Eg: Landing page is [https://www.google.com/](https://www.google.com/)

> You can use an online tool like [https://www.textfixer.com/html/encode-url.php](https://www.textfixer.com/html/encode-url.php) to encode your landing page(s).

In this example, the landing page after encoding is https%3A%2F%2Fwww\.google.com%2F and add the encoded url in the click tracker as below

Click tracker after adding encoded landing page URL:

```
https://pixel.ad.lifesight.io/pixel/event/D2KJ2M?event=CLICK&channel=gmp&cv=[cv]&cachebuster=${CACHEBUSTER}&cid=${CAMPAIGN_ID}&crid=${CREATIVE_ID}&db_redirect=NO&app=${SOURCE_URL_ENC}&redirect=https%3A%2F%2Fwww.google.com%2F
```

Note: Always test, if the click tracker is redirecting to the landing page by firing the tracker in a browser.

# Step 7 - Assign custom values to impression & click trackers

Custom values are used within trackers to track impressions, clicks and visits against custom values such as different creative names or sizes, targeting audiences etc.

As shown below in an example, replace the the \[cv] part of the macro within a tracker, with custom names (Eg. Creative_1 ) that you want to track visits for. Please note there should be no space or special characters in the custom values.

Impression tracker:

```
https://pixel.ad.lifesight.io/pixel/event/D2KJ2M?event=RENDER&channel=gmp&cv=[cv]&cachebuster=${CACHEBUSTER}&cid=${CAMPAIGN_ID}&crid=${CREATIVE_ID}&db_redirect=NO&app=${SOURCE_URL_ENC}
```

After modification:

```
https://pixel.ad.lifesight.io/pixel/event/D2KJ2M?event=RENDER&channel=gmp&cv=Creative_1&cachebuster=${CACHEBUSTER}&cid=${CAMPAIGN_ID}&crid=${CREATIVE_ID}&db_redirect=NO&app=${SOURCE_URL_ENC}
```

Similarly you need to add the same custom name in the click tracker as well:

Click tracker:

```
https://pixel.ad.lifesight.io/pixel/event/D2KJ2M?event=CLICK&channel=gmp&cv=Creative_1&cachebuster=${CACHEBUSTER}&cid=${CAMPAIGN_ID}&crid=${CREATIVE_ID}&db_redirect=NO&app=${SOURCE_URL_ENC}&redirect=https%3A%2F%2Fwww.google.com%2F
```