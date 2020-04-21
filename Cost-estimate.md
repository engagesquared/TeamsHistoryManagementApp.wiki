## Assumptions

The estimate below assumes:
* 1000 users in the tenant
* 5 history export per user per month


We ignore:
* Operations associated with app installations, as that happens only once per chat/team

## SKU recommendations

The recommended SKUs for a production environment are:
* App Service: Standard (S1)

## Estimated load

**Number of messages sent**: 1000 users * 5 messages/month = 5000 messages

**Data storage**: 1 GB max    
* Messages are on the order of KBs

**Data storage operations**:
* Bot conversations state
    * (2 read/message * 5 messages per export * 5000 exports) = 50000 reads
    * (2 write/message * 5 messages per export * 5000 messages) = 50000 writes

## Estimated cost

**IMPORTANT:** This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 15 August 2019, for the West US 2 region.

Use the [Azure Pricing Calculator](https://azure.com/e/c3bb51eeb3284a399ac2e9034883fcfa) to model different service tiers and usage patterns.

Resource                                    | Tier          | Load              | Monthly price
---                                         | ---           | ---               | --- 
Storage account (File Storage)              | Standard_LRS  | < 1GB data, 100 000 operations | $0.06 + $0.04 = $0.10
Bot Channels Registration                   | F0            | N/A               | Free
App Service Plan                            | S1            | 744 hours         | $74.40
App Service (Bot)                     | -             |                   | (charged to App Service Plan) 
Application Insights                        | -             | < 5GB data        | (free up to 5 GB)
**Total**                                   |               |                   | **$74.50**
