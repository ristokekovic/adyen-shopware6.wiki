This page describes how to build a front end for your headless Shopware 6 integration using either Adyen's pre-built UI solutions or your own UI. Your front end connects to your existing back end that uses Shopware's Store API endpoints.

# Requirements
Before you start building a Shopware 6 Headless integration, [set up the Shopware 6 plugin](https://github.com/ristokekovic/adyen-shopware6/wiki#installation-and-setup).

# Step 1: Get available payment methods

Get the available payment methods, so you can show them in the checkout form.

Make a **POST** [store-api/payment-method ](https://shopware.stoplight.io/docs/store-api/storeapi.json/paths/~1payment-method/post) request to get the available payment methods. Specify:

| Parameter name | Description |
| -------- | ------- |
| page | Search result page. |
| limit | Number of items per result page. |
| filter | List of filters to restrict the search result. |
| sort | Sorting in the search result. |
| post_filter | Filters that applied without affecting aggregations. |
| associations | Used to fetch associations that are not fetched by default. |
| aggregations | Used to perform aggregations on the search result. |
| grouping | Perform groupings over certain fields. |
| onlyAvailable| List only available. |

The response contains an adyenData object for each available payment method.

**Example response for POST /store-api/payment-method**
```
[
    {
        "name": "SEPA direct debit",
        "description": "Direct debit payments",
        "active": true,
        ...
        "extensions": {
            ...
            "adyenData": {
                "type": "sepadirectdebit",
                "paymentMethodConfig": {
                    "name": "SEPA Direct Debit",
                    "type": "sepadirectdebit"
                },
                "apiAlias": "adyen_shopware_struct_adyen_payment_method_data_struct"
            }
        },
        "apiAlias": "payment_method"
    },
    {
        "name": "PayPal",
        "description": "eWallet",
        "active": true,
        ...
        "extensions": {
            ...
            "adyenData": {
                "type": "paypal",
                "paymentMethodConfig": {
                    "configuration": {
                        "merchantId": "MERCHANT_ACCOUNT",
                        "intent": "capture"
                    },
                    "name": "PayPal",
                    "type": "paypal"
                },
                "apiAlias": "adyen_shopware_struct_adyen_payment_method_data_struct"
            }
        },
        "apiAlias": "payment_method"
    }
]
```

In the next step, use information from the `adyenData` objects to show payment methods on your checkout page.

# Step 2: Show available payment methods

Show the available payment methods on your front end and collect the shopper's payment details by [rendering the input fields using our Drop-in or Components](https://docs.adyen.com/plugins/shopware-6/headless-integration/#render-with-dropin-components).

## Render the input fields using our Drop-in or Components

Use one of our [Pre-built UI options](https://docs.adyen.com/online-payments/build-your-integration/sessions-flow?platform=Web).
