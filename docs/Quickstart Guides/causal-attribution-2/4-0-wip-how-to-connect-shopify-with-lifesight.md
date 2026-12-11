---
title: Shopify
excerpt: >-
  Brings your Shopify orders and revenue into Lifesight, so every model and test
  measures against the sales your store actually recorded.
deprecated: false
hidden: true
metadata:
  robots: noindex
---
Connect your Shopify store to Lifesight with one approval and measure on revenue counted the way your business counts it. Lifesight loads three years of orders and customers, then reads new and changed orders every hour. MMM, experiments, attribution, dashboards and Ask all work from the same numbers.

_\[Image: Shopify in Data > Integrations. Screenshot needed once Shopify is live in PRD]_

## What Lifesight brings in from your store

| Data                       | What you get                                                                                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Order and customer history | The last three years, counted from the date each order was processed                                                                         |
| Ongoing updates            | New and changed orders every hour. Refunds, edits and cancellations update the day the order was placed.                                     |
| Location                   | Store, shipping or billing address, down to postcode and US DMA (Designated Market Area, a TV market region) where address data is available |
| Product and sales channel  | The products in each order and the channel it was sold through                                                                               |
| Customer segment           | New or returning, and lifetime value band, as of the order                                                                                   |
| Currency                   | Amounts in your workspace's reporting currency, converted on the order's date                                                                |
| Storefront events          | 13 storefront and checkout events from the Lifesight Web Pixel, for attribution                                                              |

Deleted orders are removed when Shopify sends its delete notice, and daily checks catch anything an hourly read missed.

## Before you start

- **Access:** you need permission to install apps on the store. If you can't install apps, for example as an agency, you can send the approval link to the store owner.
- **One store per workspace:** each workspace connects to one Shopify store.
- **Permissions:** Lifesight asks for nine permissions, each explained before you approve. Eight are read-only: orders, orders older than 60 days, customers, products, store locations, markets, customer merges and storefront events. One adds the Lifesight Web Pixel. Lifesight never changes your orders, products or customers.

## Connect your Shopify store

1. Go to **Data > Integrations** and pick **Shopify**.
2. Enter your store's address.
3. Approve Lifesight in Shopify. The approval screen lists each permission in plain words. Can't install apps on the store? Copy the approval link and send it to the store owner.
4. Back in Lifesight, your store shows as connected.

Three years of orders and customers load in the background. After that, new and changed orders arrive every hour.

_\[Image: Shopify approval screen. Screenshot needed once Shopify is live in PRD]_

## Turn on the Lifesight Web Pixel for attribution

The Lifesight Web Pixel records storefront and checkout visits so attribution can tie them to orders. It runs inside Shopify's own pixel framework, so you don't add any code to your theme. It never changes your revenue numbers.

To turn it on, open your store's page in Lifesight and switch on the **Lifesight Web Pixel**. You can turn it off from the same place.

## Count revenue the way your business does

One settings panel decides what your numbers mean across Lifesight. The defaults work on day one, so you only change what your business counts differently.

- **Revenue:** gross and net revenue from total or subtotal price, with deductions for shipping, taxes and refunds. New customer gross and net revenue are included.
- **Location:** which address sets an order's location: store, shipping or billing.
- **Products:** how products are grouped.
- **Sales channels:** which channels count, such as your online store.
- **Attribution:** which orders count for attribution, for example web orders only.
- **Customer segments:** new or returning customers, and lifetime value bands.
- **Exclusions:** which orders to leave out. Test and cancelled orders are left out by default.

**Defaults that keep net revenue accurate**

- A fully refunded order counts as zero.
- Refunded shipping is never taken off twice.
- The panel won't accept deduction choices that would double count.

When you change a definition, Lifesight restates all three years of history. Nothing is fetched from Shopify again.

_\[Image: Shopify settings panel. Screenshot needed once Shopify is live in PRD]_

## Use your Shopify numbers across Lifesight

Orders, gross revenue, net revenue and new customer revenue appear as KPI fields on the **Model Schema** page. From there, they feed MMM, experiments, attribution, dashboards and Ask, so every team works from the same revenue.

## Frequently Asked Questions

### How far back does Lifesight read my store?

Three years of orders and customers, counted from the date each order was processed. Older orders are not loaded.

### How fresh is the data?

New and changed orders arrive every hour. A refund, edit or cancellation updates the order's own day. Daily checks catch anything an hourly read missed, deleted orders included.

### What does Lifesight ask permission for, and does it change my store?

Nine permissions, each explained before you approve. Eight read orders, orders older than 60 days, customers, products, store locations, markets, customer merges and storefront events. One adds the Lifesight Web Pixel. Lifesight never changes your orders, products or customers.

### Do we need to add code to our theme?

No. The Lifesight Web Pixel runs inside Shopify's own pixel framework. You turn it on or off from your store's page in Lifesight.

### Can I connect more than one store?

Each workspace connects to one Shopify store.

### I'm an agency. Can I connect a client's store?

Yes. Start the connection in Lifesight, copy the approval link and send it to the store owner. Once they approve, the store shows as connected in your workspace.

### Why doesn't my net revenue match Shopify's Net sales report?

Shopify's Net sales report leaves tax out, while Lifesight's default net revenue keeps it in. To count revenue the same way, add taxes as a deduction in the revenue settings.

### If I change how revenue is defined, do I need to reconnect?

No. Lifesight restates all three years of history with your new definition. Nothing is fetched from Shopify again.

### What happens to customers' personal data?

Email addresses and phone numbers are hashed (turned into a code that can't be read back) before they are stored. Addresses and IP addresses are kept for location. Lifesight acts on Shopify's customer data and deletion requests.

<br />
