## ![](https://lh6.googleusercontent.com/yVCs4J-4LyyXgk9dMMz1HAQglZsbwyBuEGor6J2GeVLC0bSevxehWYINfKsqV2VcZsqvd6U2CFOUzAw6sJ-LyFP2OWJEZ8D9AcsGt9ReneFqrA0fGIYMXheMwkXNJd2VoKmNnCk8jWDgA-9mwcR2Ihk)

# Supported versions

Adyen Shopware 6 integration supports Shopware v6.3.1.1 or later, using PHP 7.0 or later.

Please note that versions >= 3.0.0 of this plugin only support Shopware versions >= 6.4. If you are on a lower Shopware version please use version 2.

For Shopware 5 support please see our [Shopware 5 repository](https://github.com/Adyen/adyen-shopware5).

We may be unable to provide support if you are not using the default Shopware checkout. We do not recommend customizing the plugin, because this could make it harder to upgrade and maintain your integration. If you decide to customize, we recommend that you:

* Keep track of the custom code added to your integration.
* Create an issue on [GitHub](https://github.com/Adyen/adyen-shopware6/issues) if you want to suggest a new feature for the plugin.

## Support levels
We provide three levels of support for major versions of the plugin:

* **Level 1**: Full support.
* **Level 2**: High priority bug fixes and security updates.
* **Level 3**: Security updates only.

| Major version | Release date | Level 1 support until | Level 2 support until | Level 3 support until |
| -------- | ------- | ------- | ------- | ------- |
| **V2** | March 2021 | March 2022 | October 2022 | March 2023 |
| **V3** | June 2021 | June 2022 | December 2022 | June 2023 |
| **V4** | July 2024 | July 2025 | January 2026 | July 2025 |
| **V5** | May 2025 | May 2026 | November 2026 | May 2027 |

> When the level 3 support period has ended, security updates will no longer be provided and Adyen support ends. You should [upgrade to a later version](https://docs.adyen.com/plugins/shopware-6/upgrade) or consider the plugin your own custom integration.

# Supported features

| Feature | Support |
-- | --
Cards Integration | [Checkout API (component)](https://docs.adyen.com/online-payments/build-your-integration/sessions-flow/?platform=Web&integration=Components&version=6.18.1) |
LPM Integration | [Checkout API (component)](https://docs.adyen.com/online-payments/build-your-integration/sessions-flow/?platform=Web&integration=Components&version=6.18.1) |
[Pay by link](https://docs.adyen.com/unified-commerce/pay-by-link)  | No
[POS Integration](https://docs.adyen.com/point-of-sale) | No
Express checkout | Yes
Adyen Giving | Yes
[Gift Cards](https://docs.adyen.com/payment-methods/gift-cards)  | Yes
|[**Tokenization**](https://docs.adyen.com/online-payments/tokenization)|  
Tokenize card details for one-off | Yes
Tokenize local payment methods for one-off | No
Subscriptions | No
Card Installments | No
| **Authorization** |
[Sending level 2/3 data](https://docs.adyen.com/payment-methods/cards/send-additional-data-for-cards) | Yes
[3D Secure 1](https://docs.adyen.com/online-payments/3d-secure) | Yes
[3D Secure 2.0](https://docs.adyen.com/online-payments/3d-secure#authentication-flows) | Yes
Order Status updated when in manual review | Yes
Show [risk score](https://docs.adyen.com/risk-management#risk-rules) in order payment information | No
**Payment & order management** || 
[Cancel](https://docs.adyen.com/online-payments/cancel) | Yes
[Full capture](https://docs.adyen.com/online-payments/capture) | Yes
[Partial capture](https://docs.adyen.com/online-payments/capture#partial-capture) | No
[Auto capture](https://docs.adyen.com/online-payments/capture#automatic-capture) | Yes
[Manual capture](https://docs.adyen.com/online-payments/capture#manual-capture) | Yes
[Full Refunds](https://docs.adyen.com/online-payments/refund) | Yes
[Partial Refunds](https://docs.adyen.com/online-payments/refund) | Yes
Refunds Available from the Customer Area only | No
| **Other/Additional** |
[MOTO (mail order, telephone order)](https://docs.adyen.com/point-of-sale/mail-and-telephone-order-moto) | No
Include open invoice data into request | Yes

# Multistore support

Merchants can have more sales channels for one shop in Shopware 6, and the integration supports multiple channels in Shopware 6.

Each channel has its independent configuration, meaning merchants can log in and configure the Adyen payment methods separately for each channel.

The configuration is applied to the “All Sales Channels“ by default.

Merchants can change the channel using the scope selector at the top of the integration configuration page.

![screenshot of the store switcher](https://i.imgur.com/GXsUTRH.png)

# Requirements

Before you begin to integrate, make sure you have followed the [Get started with Adyen guide](https://docs.adyen.com/get-started-with-adyen) to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.

# Installation and setup

## Step 1: Install the plugin

You have the following options for installing the plugin:

* [Download from the Shopware Store](https://github.com/ristokekovic/adyen-shopware6/wiki#option-1-download-from-the-shopware-store): This is the easiest option if you have a [Shopware Account](https://account.shopware.com/front).
* [Install with Composer](https://github.com/ristokekovic/adyen-shopware6/wiki#option-2-install-with-composer): This is the easiest option if you are working on your local environment.
* [Download from GitHub](https://github.com/ristokekovic/adyen-shopware6/wiki#option-3-download-from-github): More advanced option for developers, but makes it easier to install updates to the plugin that we do between releases..

### Option 1: Download from the Shopware Store
To use this option, you need to have a valid [Shopware Account](https://account.shopware.com/front), and a URL with a verified Shopware instance.

1. Purchase the plugin (for **0.00** EUR) from the [Shopware Store](https://store.shopware.com/).
2. Log in to your Shopware back end.
3. Go to **Settings > System > Plugins > Licenses**.
4. Find the Adyen plugin, and select **Download**.
5. Go to **Settings > System > Plugins**.
6. Find the **Adyen Payment** plugin, and select the action button (...) > **Install**.
This adds all supported payment methods to your Shopware instance.
7. Turn on the **Activate** toggle.

The plugin is now ready to be configured.

### Option 2: Install with Composer
Adyen's plugin for Shopware 6 is open-source and available on [GitHub](https://github.com/Adyen/adyen-shopware6/tree/master). The GitHub repository is connected to Packagist, so you can include it in your project through [Composer](https://getcomposer.org/):

1. In your command-line tool, go to the root of your Shopware 6 application and run `composer require adyen/adyen-shopware6`.
2. In your Shopware back end, go to **Settings > System > Plugins**.
3. Find the **Adyen Payment** plugin, and turn on the **Activate** toggle.

The plugin is now ready to be configured.

### Option 3: Download from GitHub
1. Clone the [adyen-shopware6 GitHub repository](https://github.com/Adyen/adyen-shopware6/tree/master).
2. Go to the downloaded folder, and run `composer install --no-dev`.
3. Copy the entire `adyen-shopware6` folder into the **custom/plugins** folder in the root of your Shopware 6 application.
4. Rename the `adyen-shopware6` folder to `AdyenPayment`, so you now have: `custom/plugins/AdyenPayment`.
5. In your Shopware back end, go to **Settings > System > Plugins**.
6. Find the **Adyen Payment** plugin, and turn on the **Activate** toggle.

The plugin is now ready to be configured.

## Step 2: Generate an API key

To authenticate API requests from Shopware, you need to provide an API key. You will need to enter the API key when setting up the Shopware back end in [Step 5](https://docs.adyen.com/plugins/shopware-6/?tab=github_2_3#set-up-shopware).

To generate an API key:

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
2. Go to **Developers > API credentials**, and select the API credential username for your integration, for example** ws@Company.[YourCompanyAccount]**.
3. Under **Server settings > Authentication** select the **API key** tab.
4. Select **Generate API key**.
5. Select the copy icon and store your API key securely in your system.
6. Select **Save changes**.

Make sure that your API credential has the following [permissions](https://docs.adyen.com/development-resources/api-credentials#api-permissions):

* API Clientside Encryption Payments role
* Checkout webservice role

## Step 3: Generate a client key

The plugin needs the client key to show the input fields for card details.

The client key is linked to one or more allowed origins — the domains from which we expect to get your client-side requests. For example, if you are collecting shopper's payment information at: https://example.org/checkout, you would need to link the domain https://example.org as an allowed origin to your client key.

To generate a client key:

1. Log in to your [Customer Area](https://ca-test.adyen.com/).
2. Go to **Developers > API credentials**, and select the credential username for your integration, for example **ws@Company.[YourCompanyAccount]**.
3. Under **Client settings > Authentication** select the **Client key** tab.
4. Select **Generate client key**.
5. Select the copy icon  and store your client key securely in your system.
6. Under **Add allowed origins**, enter your [domains](https://docs.adyen.com/development-resources/client-side-authentication#allowed-origins) and select **Add**.
7. Select **Save changes**.
You now have a client key for your test environment. To get a client key for your live environment, follow the same steps in your [live Customer Area](https://ca-live.adyen.com/).

You will need to copy the test and live client keys and add them in the Shopware back end as described in [Step 5](https://docs.adyen.com/plugins/shopware-6/?tab=github_2_3#set-up-shopware).

## Step 4: Set up webhooks

Adyen uses webhooks to inform your Shopware platform of payment status changes. For more information, refer to [Webhooks](https://docs.adyen.com/development-resources/webhooks). 

To set up webhooks:

1. In your [Customer Area](https://ca-test.adyen.com/), go to **Developers >  Webhooks**.
2. Select **Webhook**.
3. From the list of webhooks, next to **Standard webhook**, select **Add**.
4. Under **General**, configure the following:

| Setting  | Description |
| -------- | ------- |
| Enabled  | Select the toggle to enable or disable the webhook. |
| Version | The webhook version. |
| Description | Your description of the webhook. |
| Merchant accounts | You can apply the webhook to all merchant accounts for a company account, include only specific merchant accounts, or exclude specific merchant accounts for your company account. |

5. Under **Server configuration**, configure the following:

| Setting  | Description |
| -------- | ------- |
| URL | Your website URL followed by **/adyen/notification**. |
| Method | **JSON** |

6. Under Security, configure the following:

| Setting  | Description |
| -------- | ------- |
| Basic authentication | Enter your server's username and password. You need to enter these credentials when you [set up the Shopware back end](https://docs.adyen.com/plugins/shopware-6/?tab=github_2_3#set-up-shopware) later. |
| HMAC Key | [ Generate the HMAC Key](https://docs.adyen.com/development-resources/webhooks/verify-hmac-signatures#enable-hmac-signatures), copy it, and store it securely in your system. You need to enter HMAC key when you [set up the Shopware back end](https://docs.adyen.com/plugins/shopware-6/?tab=github_2_3#set-up-shopware) later. |

7. Select **Save configuration**.

## Step 5: Configure the plugin

1. Log in to the Shopware back end and go to **Settings > System > Plugins**.
2. Find the **Adyen Payment** plugin, and select the action button (...) > **Config**.
3. Fill out the following fields:

_If you have more than one Shopware shop, you need to set up these configurations for each shop._

| Field | Notes | Required field |
| -------- | ------- | ------- |
| Merchant account | Name of your Adyen [merchant account](https://docs.adyen.com/account/account-structure) for which the payments will be processed. | Yes |
| API Key for test | Your [API key](https://docs.adyen.com/plugins/shopware-6/?tab=shopware_store_0_1#set-up-api-key) from Adyen [test Customer Area](https://ca-test.adyen.com/). In the live environment, you can enter a dummy value here. | Yes |
| API Key for live | Your [API key](https://docs.adyen.com/plugins/shopware-6/?tab=shopware_store_0_1#set-up-api-key) from Adyen [live Customer Area](https://ca-live.adyen.com/). In the test environment, you can enter a dummy value here. | Yes |
| Client Key for test | Your [client key](https://docs.adyen.com/plugins/shopware-6/?tab=shopware_store_0_1#generate-a-client-key) from your Adyen [test Customer Area](https://ca-test.adyen.com/). | No |
| Client Key for live | Your [client key](https://docs.adyen.com/plugins/shopware-6/?tab=shopware_store_0_1#generate-a-client-key) from your Adyen [live Customer Area](https://ca-live.adyen.com/). | Yes |
| Environment | Select whether you want to enable live (production) mode or keep using test mode. | Yes |
| Live endpoint URL prefix | The prefix for your live URL. Get it from your Adyen [live Customer Area](https://ca-live.adyen.com/) **> Developers > API URLs > Prefix**. _This field is only required for live (production) mode._ | No |
| Username for standard notifications | The username for basic authentication that you generated in [Step 4](https://github.com/ristokekovic/adyen-shopware6/wiki#step-4-set-up-webhooks). | No |
| Password for standard notifications | The password for basic authentication that you generated in [Step 4](https://github.com/ristokekovic/adyen-shopware6/wiki#step-4-set-up-webhooks). | No |
| HMAC Key for test | The HMAC key that you generated in [Step 4](https://github.com/ristokekovic/adyen-shopware6/wiki#step-4-set-up-webhooks). | No |
| HMAC Key for live | The HMAC key that you generated in [Step 4](https://github.com/ristokekovic/adyen-shopware6/wiki#step-4-set-up-webhooks). | Yes |

## Step 6: Add payment methods

1. Log in to your Shopware back end and go to **Storefront**.
2. Under **Payment and shipping**, add payment methods to show on the checkout page.
3. Select **Save**.
4. [Add the payment methods in your Customer Area](https://docs.adyen.com/plugins/shopware-6/supported-payment-methods#add-payment-methods-to-your-account).
5. Some [payment methods](https://docs.adyen.com/payment-methods) have additional setup instructions which you can find on the payment method page in our documentation. For example, for Apple Pay, you must [use Adyen's Apple Pay certificate](https://docs.adyen.com/payment-methods/apple-pay/web-component?tab=adyen-certificate-live_1).

# Stored payment methods

The plugin allows you to securely store shopper's payment details giving your returning shoppers a faster checkout experience. To enable or disable this functionality:

1. Log in to your Shopware back end and go to **Storefront**.
1. Under **Payment and shipping**, add or remove the **Stored Payment Methods | Adyen Payment** payment method.
1. Select **Save**.

# Updating payment method logos

By default, the Shopware 6 plugin automatically keeps the logos for all your payment methods up to date.

To turn off automatic logo updating, in the Shopware 6 configuration file `platform/src/Core/Framework/Resources/config/packages/shopware.yaml`, set `shopware.media.enable_url_upload_feature` to **false**.

To manually update the logos, go to your Shopware 6 project root directory and run:

```
bin/console adyen:fetch-logos
```

# Donations

With our [Giving](https://docs.adyen.com/online-payments/donations) feature, you can give shoppers the option to donate to a nonprofit after they have placed an order. Make sure that the [nonprofit is onboarded](https://docs.adyen.com/online-payments/donations#choosing-a-nonprofit) at Adyen before you configure this feature.

To configure donations using Giving:

1. In your Shopware environment, go to **Extensions > My Extensions**.
2. In the **Adyen Payments**, click **Configure**.
3. In your plugin configuration panel, scroll down to **Adyen Giving**. Fill out the following fields:

| Field | Description |
| -------- | ------- |
| Enabled | Select **Yes** to enable Giving. |
| Charity merchant account | Adyen merchant account name for the charity. |
| Charity name | Name of the charity shown on the Adyen Giving component. |
| Charity website | Link to the charity website. |
| Donation amounts | Suggested amounts that the shopper can donate using the order currency, separated by commas. The minimum amount is the equivalence of EUR 1 in your selected currency. |
| Charity logo | Logo shown on the Adyen Giving component. |
| Background image | Background image of the Adyen Giving component. |

4. In the [Customer Area](https://ca-test.adyen.com/), go to **Developers > *Additional data**
5. In the **Card** section, select **Variant**.

# Customer data sent from the integration
The integration sends the following Shopware 6 customer data to the Adyen API:

* ID
* First name
* Last name
* Email
* Telephone number
* Birthday
* Billing address
* Shipping address
* Checkout locale
* IP address
* Order items

# Help

We are happy to help and answer any of your questions as quickly as possible, therefore please follow the channels of communication below! :)

If you have encountered issue with Adyen plugin for Shopware 6, you can either:

* [Create a GitHub issue](https://github.com/Adyen/adyen-shopware6/issues/new/choose) for a bug or feature request.
* Contact [Adyen Support team](https://www.adyen.help/hc/en-us/requests/new?ticket_form_id=360000705420) - log into your Adyen Customer Area and raise a ticket: through the Test (https://ca-test.adyen.com/) or Live (https://ca-live.adyen.com/) environments and provide your plugin version and other relevant information, for example screenshots or logs.
Feature	Support
Cards Integration	[Checkout API (component)](https://docs.adyen.com/online-payments/web-components#how-it-works)
LPM Integration	[Checkout API (component)](https://docs.adyen.com/online-payments/web-components#how-it-works)
[Pay by link](https://docs.adyen.com/unified-commerce/pay-by-link)	Yes
[POS Integration](https://docs.adyen.com/point-of-sale)	No
Express checkout	Yes
Adyen Giving	Yes
[Gift Cards](https://docs.adyen.com/payment-methods/gift-cards)	HPP
[Tokenization](https://docs.adyen.com/online-payments/tokenization)	
Tokenize card details for one-off	Yes
Tokenize local payment methods for one-off	Yes
Subscriptions	Yes
Card Installments	Yes
Authorization	
[Sending level 2/3 data](https://docs.adyen.com/payment-methods/cards/send-additional-data-for-cards)	Yes
[3D Secure 1](https://docs.adyen.com/online-payments/3d-secure)	No
[3D Secure 2.0](https://docs.adyen.com/online-payments/3d-secure#authentication-flows)	Yes
Order Status updated when in manual review	Yes
Show[ risk score](https://docs.adyen.com/risk-management#risk-rules) in order payment information	Yes
Payment & order management	
[Cancel](https://docs.adyen.com/online-payments/cancel)	Yes
[Full capture](https://docs.adyen.com/online-payments/capture)	Yes
[Partial capture](https://docs.adyen.com/online-payments/capture#partial-capture)	Yes
[Auto capture](https://docs.adyen.com/online-payments/capture#automatic-capture)	Yes
[Manual capture](https://docs.adyen.com/online-payments/capture#manual-capture)	Yes
[Full Refunds](https://docs.adyen.com/online-payments/refund)	Yes
[Partial Refunds](https://docs.adyen.com/online-payments/refund)	Yes
Refunds Available from the Customer Area only	No
Other/Additional	
[MOTO (mail order, telephone order)](https://docs.adyen.com/get-started-with-adyen/payment-glossary#mail-ordertelephone-order-moto)	No
Include open invoice data into request	Yes