---
title: Import CSV files
deprecated: false
hidden: false
metadata:
  robots: index
---
### Uploading a new AdLog file:

1. Click Data Sources sub-tab.
2. Click the **Import CSV** connector card.&#x20;

   ![](https://files.readme.io/92bc767e2f3f557983e9cebdbf1ff375b87bd9708b2a11ee51c70792aa471df4-image.png)

3) What happens next depends on whether the workspace already has CSVs:
   1. **First CSV upload:&#x20;**&#x49;f no CSV has been uploaded yet (Visits or otherwise), the upload popup opens directly.
   2. **CSVs already uploaded:&#x20;**&#x59;ou are taken to the list of imported CSVs. Click Add CSV to open the same popup.

**List of uploaded CSVs:**

![](https://files.readme.io/5f341f6f3397051d358d0427dc88264e7280d5b4ed03720797e95e661fcfa027-image.png)

**Modal for CSV ingestion:**

![](https://files.readme.io/3caeed09cf0720cb087fe2682f32ee1ad56d644c1736dafc6dc9cb5bcd001f55-image.png)

4. **File naming:&#x20;**&#x46;ile names must not contain spaces. Valid characters are `A-Z, a-z, 0-9 and underscore (_)`&#x20;
5. **Required columns:&#x20;**&#x59;our CSV must contain all of the following columns, spelled exactly as shown. If any column is missing or named differently, the import will fail.<br />

   | Column Name            |
   | ---------------------- |
   | oohid                  |
   | latitude               |
   | longitude              |
   | radius                 |
   | ad_start_time_utc      |
   | ad_play_time           |
   | ad_duration_in_seconds |
   | creative               |
   | lineid                 |
6. **Mapping identifiers:&#x20;**
   1. Columns that match the expected names are mapped to the Lifesight schema automatically, and their status updates to Mapped.
   2. Optionally, enable the Primary toggle for the identifier you want to use as the primary key.
7. **Importing:**
   1. Click **Import**. On a successful upload you are redirected to the CSV list page.
   2. The integration status will show `PROCESSING`.
   3. Once the status changes to `READY`, it means the visits analysis is successful and the insights are ready

<br />

<br />

<Callout icon="📘" theme="info">
  CSVs ingested for the Visits use case show a Visits tag next to the integration name.
</Callout>
