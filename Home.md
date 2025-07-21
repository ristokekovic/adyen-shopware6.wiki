## ![](https://lh6.googleusercontent.com/yVCs4J-4LyyXgk9dMMz1HAQglZsbwyBuEGor6J2GeVLC0bSevxehWYINfKsqV2VcZsqvd6U2CFOUzAw6sJ-LyFP2OWJEZ8D9AcsGt9ReneFqrA0fGIYMXheMwkXNJd2VoKmNnCk8jWDgA-9mwcR2Ihk)

# Supported versions

Adyen Shopware 6 integration supports Shopware v6.3.1.1 or later, using PHP 7.0 or later.

# Supported payment methods

## Credit and debit cards

- [Credit/debit cards](https://docs.adyen.com/payment-methods/cards)


## Buy Now Pay Later

- [Oney (3x, 4x, 6x, 10x, 12x)](https://docs.adyen.com/payment-methods/oney)
- [Clearpay](https://docs.adyen.com/payment-methods/clearpay)
- [Klarna Pay Later](https://docs.adyen.com/payment-methods/klarna)
- [Klarna Pay over time](https://docs.adyen.com/payment-methods/klarna)
- [Ratepay](https://docs.adyen.com/payment-methods/ratepay)

## Cash and ATM payment methods

- [Multibanco](https://docs.adyen.com/payment-methods/multibanco)


## Direct Debit

- [SEPA Direct Debit](https://docs.adyen.com/payment-methods/sepa-direct-debit)

## Online payments

- [Blik](https://docs.adyen.com/payment-methods/blik)
- [EPS](https://docs.adyen.com/payment-methods/eps)
- [giropay](https://docs.adyen.com/payment-methods/giropay)
- [iDEAL](https://docs.adyen.com/payment-methods/ideal)
- [Klarna Pay now](https://docs.adyen.com/payment-methods/klarna)
- [MB WAY](https://docs.adyen.com/payment-methods/mb-way)
- [MobilePay](https://docs.adyen.com/payment-methods/mobilepay)
- [Online banking Finland](https://docs.adyen.com/payment-methods/finland-online-banking)
- [Online banking Poland](https://docs.adyen.com/payment-methods/online-banking-poland)
- [Klarna Debit Risk](https://docs.adyen.com/payment-methods/klarna)
- [Trustly](https://docs.adyen.com/payment-methods/trustly)


## Wallets

- [Apple Pay](https://docs.adyen.com/payment-methods/apple-pay)
- [Amazon Pay](https://docs.adyen.com/payment-methods/amazon-pay)
- [Alipay](https://docs.adyen.com/payment-methods/alipay)
- [Bancontact](https://docs.adyen.com/payment-methods/bancontact)
- [Google Pay](https://docs.adyen.com/payment-methods/google-pay)
- [PayPal](https://docs.adyen.com/payment-methods/paypal)
- [Swish](https://docs.adyen.com/payment-methods/swish)
- [Vipps](https://docs.adyen.com/payment-methods/vipps)
- [WeChat Pay](https://docs.adyen.com/payment-methods/wechat-pay)

## Prepaid and gift cards

- [Generic gift cards](https://docs.adyen.com/payment-methods/gift-cards)
- [PaySafeCard](https://docs.adyen.com/payment-methods/paysafecard)


## Mobile

- [TWINT](https://docs.adyen.com/payment-methods/twint)

# Multistore support

Merchants can have more sales channels for one shop in Shopware 6, and the integration supports multiple channels in Shopware 6.

Each channel has its independent configuration, meaning merchants can log in and configure the Adyen payment methods separately for each channel.

The configuration is applied to the “All Sales Channels“ by default.

Merchants can change the channel using the scope selector at the top of the integration configuration page.

![screenshot of the store switcher](https://i.imgur.com/GXsUTRH.png)

# Installation and setup

## Step 1: Install the plugin

You have the following options for installing the plugin:

* [Download from the Shopware Store](github.com/ristokekovic/adyen-shopware6/wiki/Home#option-1-download-from-the-shopware-store): This is the easiest option if you have a [Shopware Account](https://account.shopware.com/front).
* [Install with Composer](https://github.com/ristokekovic/adyen-shopware6/wiki/Home/#option-2-install-with-composer): This is the easiest option if you are working on your local environment.
* [Download from GitHub](https://github.com/ristokekovic/adyen-shopware6/wiki/Home/t#option-3-download-from-github): More advanced option for developers, but makes it easier to install updates to the plugin that we do between releases..

### Option 1: Download from the Shopware Store
To use this option, you need to have a valid [Shopware Account](https://account.shopware.com/front), and a URL with a verified Shopware instance.

1. Purchase the plugin (for 0.00 EUR) from the [Shopware Store](https://store.shopware.com/).
2. Log in to your Shopware back end.
3. Go to Settings > System > Plugins > Licenses.
4. Find the Adyen plugin, and select Download.
5. Go to Settings > System > Plugins.
6. Find the Adyen Payment plugin, and select the action button (...) > Install.
This adds all supported payment methods to your Shopware instance.
7. Turn on the Activate toggle.
8. The plugin is now ready to be configured.

### Option 2: Install with Composer
Adyen's plugin for Shopware 6 is open-source and available on [GitHub](https://github.com/Adyen/adyen-shopware6/tree/master). The GitHub repository is connected to Packagist, so you can include it in your project through [Composer](https://getcomposer.org/):

1. In your command-line tool, go to the root of your Shopware 6 application and run composer require adyen/adyen-shopware6.
2. In your Shopware back end, go to Settings > System > Plugins.
3. Find the Adyen Payment plugin, and turn on the Activate toggle.
The plugin is now ready to be configured.

### Option 3: Download from GitHub
1. Clone the [adyen-shopware6 GitHub repository](https://github.com/Adyen/adyen-shopware6/tree/master).
2. Go to the downloaded folder, and run composer install --no-dev.
3. Copy the entire adyen-shopware6 folder into the custom/plugins folder in the root of your Shopware 6 application.
4. Rename the adyen-shopware6 folder to AdyenPayment, so you now have: custom/plugins/AdyenPayment.
5. In your Shopware back end, go to Settings > System > Plugins.
6. Find the Adyen Payment plugin, and turn on the Activate toggle.
The plugin is now ready to be configured.
