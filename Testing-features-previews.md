# What is the purpose of feature previews?
The WooCommerce PayPal Payments development team is constantly expanding the functionality of the WooCommerce PayPal Payments plugin with the latest features that PayPal offers.

The **[2.1.0](https://github.com/woocommerce/woocommerce-paypal-payments/releases/tag/2.1.0)** update introduces two new feature previews for testing:
* **[Already released in version 2.2.0]**  Express Cart/Checkout buttons for WooCommerce Blocks
* **PayPal Subscriptions enabling automatic payments without requiring [Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval), (also known as [Reference Transactions](https://woocommerce.com/document/paypal-reference-transactions/))**

These features must be manually enabled before they can be used. Enabling these features allows you to test them and provide early feedback before they are available to everyone by default in a future update.

**Disclaimer: The feature previews are not yet fully developed/tested and may have bugs or issues. They will be improved based on the feature roadmap and user feedback.
Please try out these features in a separate staging environment to ensure everything works according to your expectations before considering to deploy them in a production environment. We advise you to proceed with caution and closely monitor the plugin activity when using the feature previews in a production environment.**

Please follow the instructions below to test these features, and if you encounter any potential issues or questions while testing, please [contact the support team directly](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help).


* [How to test WooCommerce Blocks with PayPal Payments](#how-to-test-woocommerce-blocks-with-paypal-payments)

* [How to test PayPal Subscriptions with PayPal Payments](#how-to-test-paypal-subscriptions-with-paypal-payments)

[Early feedback](https://woocommerce.com/document/woocommerce-paypal-payments/#feedback) about new features is always appreciated by the development team.


***



## How to test WooCommerce Blocks with PayPal Payments

### The purpose of the Blocks integration
WooCommerce Cart & Checkout Blocks will eventually be the default Checkout experience in WooCommerce. As WooCommerce Blocks continue development, support for popular payment providers like PayPal is in high demand. This feature preview offers an initial integration with the Blocks Cart & Express Checkout options for testing. Further functionalities, including a PayPal gateway, card payments, and [Alternative Payment Methods (APMs)](https://woocommerce.com/document/woocommerce-paypal-payments/#alternative-payment-methods), are currently under development.

### Recommended preparations
#### Recommended WooCommerce setup: 
[Update your existing Cart & Checkout pages to use Blocks](https://woocommerce.com/document/using-the-new-block-based-checkout/), or create and set dedicated Block pages as the default Cart & Checkout page in the WooCommerce Advanced settings tab:

  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/aa0043ae-db92-4119-9a13-65338d75f37a" target="_blank">    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/aa0043ae-db92-4119-9a13-65338d75f37a" alt="Default Cart & Checkout pages" width="500"/>
  </a>﻿

This will ensure the express checkout process from the single product page or Mini Cart forwards buyers to the Block Checkout page.

#### Recommended PayPal account setup: 
Based on your shop configuration and preferences, you might consider enabling:
* [Billing Address retrieval](https://woocommerce.com/document/woocommerce-paypal-payments/#retrieve-buyer-billing-shipping-address) for your PayPal merchant account.
 	* By default, this is disabled and must be enabled via the [PayPal Merchant Support](https://www.paypal.com/smarthelp/contact-us/). 
 	* This must be enabled when the setting to require final payment confirmation on the Checkout page is disabled.

* [Phone Number retrieval](https://woocommerce.com/document/woocommerce-paypal-payments/#retrieve-buyer-phone-number) for your PayPal merchant account. 
 	* By default, this is disabled and must be enabled in the [PayPal account settings](https://www.paypal.com/businessmanage/preferences/website).
 	* This should be enabled when the phone number field in the Block Checkout is required.

###  Required Preparations
#### Site Requirements: 
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugin version **7.5.1** or higher
* [WooCommerce Blocks feature plugin](https://wordpress.org/plugins/woo-gutenberg-products-block/)  version **9.8.2** or higher (**this plugin must be active, regardles of the Blocks version in WC core**)
* [WooCommerce PayPal Payments](https://github.com/woocommerce/woocommerce-paypal-payments/releases) plugin version **2.1.0-rc1** or higher 

#### Enabling Express Block features: 
Currently, the Blocks features are opt-in and can be enabled through a code snippet or a small plugin.
* **Option 1**: Add `add_filter( 'woocommerce_paypal_payments_blocks_enabled', '__return_true' );` to a plugin like [Code Snippets](https://wordpress.org/plugins/code-snippets/), Adding it to the `functions.php` file of the active (child) theme probably won't work as the theme is loaded too late.

* **Option 2**: Add `putenv( 'PCP_BLOCKS_ENABLED=1' );` to the `wp-config.php` file

* **Option 3**: Alternatively, you can [**download and install this plugin**](https://drive.google.com/uc?export=download&id=1hEYbD_HE4Z6ACPijJGirm11RCjP30_97). Activate this plugin to enable the Blocks features in PayPal Payments version **2.1.0-rc1** or higher:

[![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/e8d2b47e-5e08-4fc3-91e5-d8a09b195ab6)](https://drive.google.com/uc?export=download&id=1hEYbD_HE4Z6ACPijJGirm11RCjP30_97)



#### Enable Block Button locations

Once the Express Block features are enabled, the buttons must be set for the new location to enable the **PayPal** and **Venmo** buttons on Block Cart/Express Checkout locations:
* Navigate to the **Standard Payments** tab in the plugin settings
* Select the `Block Cart` and `Block Express Checkout` options in the **Smart Button Locations** setting:
  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/036ddc6b-36c0-4249-b58e-d0b4510e9a39" target="_blank">
    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/036ddc6b-36c0-4249-b58e-d0b4510e9a39" alt="Block Cart" width="900"/>
  </a>

The **Pay Later** button must be enabled separately for the new locations:
* Navigate to the **Pay Later** settings tab in the plugin settings
* Select the `Block Cart` and `Block Express Checkout` options in the **Pay Later Button Locations** setting:
  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/e1712aee-6248-4337-a705-fef4720901a4" target="_blank">
    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/e1712aee-6248-4337-a705-fef4720901a4" alt="Block Cart" width="900"/>
  </a>

### Functionality breakdown

* Includes **Block Cart** smart buttons

  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/7ba7ab6e-804b-42c0-8870-ac9aa2401a3b" target="_blank">
    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/7ba7ab6e-804b-42c0-8870-ac9aa2401a3b" alt="Block Cart" width="500"/>
  </a>

* Includes **Block Express Checkout** smart buttons 

  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/461d744d-3500-4492-ac5b-0c267be5627a" target="_blank">
    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/461d744d-3500-4492-ac5b-0c267be5627a" alt="Express Checkout" width="500"/>
  </a>


* Supported payment methods for Block Cart & Block Express Checkout include: 
 	* **PayPal**
 	* **Pay Later** 
 	* **Venmo**
 	* More [Alternative Payment Methods](https://developer.paypal.com/docs/checkout/apm/) (APMs) will be supported in a future update
* Final payment confirmation on the Checkout page for payments from Block pages is enabled by default
  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/0429f54e-e103-42e8-9143-c2e2e85e8220" target="_blank">    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/0429f54e-e103-42e8-9143-c2e2e85e8220" alt="Final payment confirmation" width="600"/>
  </a>﻿

 	* Final payment confirmation on the Checkout page for payments from Block pages can be optionally disabled 
  <a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/193a1dd7-e57b-4b83-ae80-299a3ee98fa0" target="_blank">    <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/193a1dd7-e57b-4b83-ae80-299a3ee98fa0" alt="Final payment confirmation setting" width="900"/>
  </a>﻿
 	* If the final payment confirmation on the Checkout page for payments from Block pages is disabled, shipping options are synchronized with PayPal
* Express payments from single product page, (shortcode) Cart & Mini Cart **always** require final payment confirmation on the Checkout page

### Unsupported Functionalities (as of now)
* PayPal Block Checkout gateway with smart buttons (will come later)
* Vaulting is **not yet** supported
* Subscriptions are **not yet** supported
* Alternative Payment Methods (incl. OXXO & Pay upon Invoice)
* Advanced Card Processing

### Express Block buyer experience
The buyer experience on the Block Cart page and Block Express Checkout section closely mirrors the process of making [regular payments](https://woocommerce.com/document/woocommerce-paypal-payments/#paypal-on-non-checkout-pages) from non-Checkout pages. The main differences are the new button location at the top of the Block Checkout page and an option to disable the final payment confirmation on the Checkout page for payments from the Block pages.
A regular PayPal gateway with the PayPal smart buttons will be available in a future update.
1. Buyer adds a product to their Cart
2. Buyer clicks the PayPal button on the Block Cart page or the Block Express Checkout location
3. The PayPal popup opens and the buyer logs in with their PayPal account
4. Buyer selects a payment method and shipping address from their PayPal account and closes the popup with the "Continue to review order" button
5. Buyer is redirected to the Checkout page for the final payment confirmation where all other payment methods are hidden
6. Buyer completes the payment with the "Place order" button from your Checkout page

The `Require final confirmation on checkout` setting can be disabled to skip steps **5** and **6**.
In that case, the available shipping options will be synchronized to the PayPal popup window, depending on which shipping address the buyer selects from their PayPal account. This process of synchronizing the shipping can result in longer loading times than usual, depending on the performance of the web server. The payment will be finalized in the PayPal popup and upon completion, the buyer is immediately redirected to the `order-received` page.

For the best possible compatibility and a reliable payment experience the `Require final confirmation on checkout` setting is recommended to remain enabled. Disabling this feature may offer a simplified payment process e.g. when your store only sells virtual products without shipping. But in such cases, the [Billing Address retrieval](https://woocommerce.com/document/woocommerce-paypal-payments/#retrieve-buyer-billing-shipping-address) may be required for express payments to be successful.

### Blocks FAQ

#### **Why isn't there a PayPal gateway on the Block Checkout page?**

The **regular payment gateway** on the Block page with the PayPal smart buttons is still in development. The express buttons were implemented as a first step to get feedback about Block features while the development of additional features continues. 

#### **Can I complete payments initiated from non-Block pages on the Block Checkout page?**

Yes. While there is no regular PayPal payment gateway on the Block Checkout page, a PayPal gateway will load when the buyer has already initiated the PayPal payment process from a different page (or the Express Block Checkout location).

#### **What does the `Require final confirmation on checkout` setting do?**

This setting decides if your buyers must confirm the payment from the Block Cart & Block Express Checkout on the Checkout page. This feature is recommended to remain enabled for the best possible compatibility. 

If the `Require final confirmation on checkout` setting is disabled: 

* The final confirmation on the Checkout page will be skipped to complete the payment process within the PayPal popup window. 
* The [Billing Address retrieval](https://woocommerce.com/document/woocommerce-paypal-payments/#retrieve-buyer-billing-shipping-address) must be enabled for your PayPal merchant account to populate the required billing fields successfully.
* If your store provides shipping options, these will be synchronized with PayPal to calculate the correct totals before confirming the payment, as seen below:

[![PayPal shipping callback](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/0ebc0348-46cc-4439-92b2-5f1fdffb8f13)](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/8b80afab-ee32-4af0-87eb-9c40fd7e7986 "PayPal shipping callback")

#### **What other Blocks-related functionality can be expected?**

The development team is working on additional features to eventually provide feature parity with the shortcode Checkout page. Additional in-development features include, but are not limited to: PayPal gateway with smart buttons, Advanced Card Processing, Alternative payments methods (including Pay upon Invoice & OXXO), Subscription-support, Pay Later messaging Block for flexible positioning, & more

*** 

## How to test PayPal Subscriptions with PayPal Payments

### The Purpose of the PayPal Subscriptions Integration
Recurring revenue provides a steady income stream. Traditionally, automatic PayPal renewal payments were exclusive to PayPal business accounts with advanced permissions ([Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval)). This new feature enables casual sellers and smaller businesses to sell subscription products via PayPal with automated recurring renewal payments reliably and without requiring advanced permissions.

### Required preparations
#### Site requirements: 
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugin in any recent version
* [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) plugin in any recent version
* [WooCommerce PayPal Payments](https://github.com/woocommerce/woocommerce-paypal-payments/releases) plugin version **2.1.0-rc1** or higher 

#### Enabling PayPal Subscriptions Features
The PayPal Subscriptions integration is currently an opt-in feature and can be enabled through a code snippet or a small plugin.

* **Option 1**: Add `add_filter( 'ppcp_flag_subscriptions_api', '__return_true' );` to a plugin like [Code Snippets](https://wordpress.org/plugins/code-snippets/), Adding it to the `functions.php` file of the active (child) theme probably won't work as the theme is loaded too late.

* **Option 2**: Add `putenv( 'PPCP_FLAG_SUBSCRIPTIONS_API=1' );` to the `wp-config.php` file

* **Option 3**: Alternatively, you can [**download and install this plugin**](https://drive.google.com/uc?export=download&id=1hPaIWiCUhPbkvF6pRtuyejQywFmb3Zjn). Activate this plugin to enable the PayPal Subscriptions feature in PayPal Payments version **2.1.0-rc1** or higher:

[![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/cee37937-99a2-48f2-9ab7-5d9441f95822)](https://drive.google.com/uc?export=download&id=1hPaIWiCUhPbkvF6pRtuyejQywFmb3Zjn)


#### Enabling PayPal Subscriptions Mode

After activating the WooCommerce Subscriptions plugin and PayPal Subscriptions features, navigate to the **Standard Payments** tab in the plugin settings and set the `Subscriptions Mode` to `PayPal Subscriptions`.

You can optionally enable the Vaulting feature if the connected PayPal merchant has [Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval). However, it might be more advantageous to set the `Subscriptions Mode` to `PayPal Vaulting` for more flexible subscription payment processing. 


### Functionality Breakdown

* The new integration separates the Vaulting and Subscription functionalities. This allows you to choose between using PayPal Subscriptions, PayPal Vaulting, or disabling PayPal altogether for Subscriptions.
* The feature implements PayPal Subscription plans to bill customers at regular intervals. These plans:
	* Consist of a product and a plan
	* Must be created and linked from the product edit page in WooCommerce
* Subscription plans come with fixed billing cycles
* Note: Subscribers are required to have a PayPal account to use this feature


### Supported Functionalities
* Automated recurring PayPal payments on a **fixed billing schedule** without requiring advanced permissions
* Pre-defined subscription duration/expiration
* Recurring total amounts can be adjusted
* Free trials and sign-up fees
* Subscriptions can be temporarily suspended and canceled

### Unsupported Functionalities (as of now)
* Multiple products & subscriptions with different billing intervals in the same cart
* Synchronized or prorated subscription payments
* [All Products for Subscriptions plugin](https://woocommerce.com/products/all-products-for-woocommerce-subscriptions/) (or similar third-party subscription plans)
* Billing date modifications
	* Billing cycle on WooCommerce products cannot be changed as long as a PayPal subscription plan is linked
	* Existing subscription plan can be unlinked from the product to modify billing cycles and create a new subscription plan with the updated billing cycle
* Upgrading/Downgrading (subscription switching)

### How to set up PayPal Subscriptions

1. Enable the PayPal Subscriptions features by following the instructions mentioned in **[Required preparations](#required-preparations)**
2. Navigate to the **Standard Payments** tab in the PayPal Payments settings
3. Set the `Subscriptions Mode` setting to `PayPal Subscriptions`
4. Navigate to Products > All Products
5. Create a new product or edit an existing one
6. Make sure the product type is set to **Simple Subscription** or **Variable Subscription**
7. Make sure the `Connect to PayPal` checkbox is checked and a `Plan Name` is specified
![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/9c75b19e-ed60-4480-b569-a7cd028c6e73)
8. Click **Publish** or **Update** to save the product and create the PayPal Subscription product & plan
9. The PayPal Subscription product & plan is linked from the product and can now be purchased 
![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/865fc8df-e5f8-4006-a6b0-9dbc8b350688)

**Note:** As long as the subscription product is linked to a PayPal product and plan, certain attributes like billing interval cannot be changed.

### PayPal Subscriptions buyer experience
The buyer experience for PayPal Subscriptions closely mirrors the process of making [regular payments](https://woocommerce.com/document/woocommerce-paypal-payments/#customer-experience). The main difference is that the buyer can see more details about the subscription and update it within the PayPal system.
1. Buyer visits a subscription product with a linked PayPal Subscription plan
2. Buyer clicks the PayPal button, e.g. on the single product page
3. The PayPal popup opens and the buyer logs in with their PayPal account (guest subscription payments without a PayPal account are not possible)
	* The payment details in the top right corner of the PayPal popup contain the details of the subscription the buyer is about to create
5. Buyer selects a payment method and shipping address from their PayPal account and closes the popup with the "Continue to review order" button
6. Buyer is redirected to the Checkout page for the final payment confirmation where all other payment methods are hidden
7. Buyer completes the subscription payment by clicking the "Place order" button on the Checkout page

* The payment process can also be started from the Checkout page like any regular payment
* The subscription in the **My account** section contains a link to the PayPal Subscription from where the buyer can see the subscription details within their PayPal account
* Buyers can temporarily suspend or cancel active PayPal Subscriptions, either from the **My account** section or the PayPal system

### PayPal Subscriptions FAQ

#### **What is "PayPal Vaulting"?**

Vaulting is a feature offered by PayPal that allows merchants to securely store customers' payment information for future transactions. This feature is useful for subscription-based services as it allows for automatic recurring payments on a flexible billing schedule. Note that using this feature requires advanced permissions from PayPal. You can learn more about Vaulting [here](https://woocommerce.com/document/woocommerce-paypal-payments/#vaulting-saving-a-payment-method).

**Please note:** The Vaulting feature previosuly was shared between the PayPal and Advanced Card Processing gateways. While this opt-in feature preview is enabled, the Vaulting feature for the PayPal and Advanced Card Processing gateways are separated. This means Vaulting could be enabled for Advanced Card Processing while it is disabled for PayPal.

#### **What are "PayPal Subscriptions"?**

PayPal Subscriptions is a feature offered by PayPal that allows PayPal account holders to set up subscriptions plans with fixed billing cycles. This feature is particularly useful when offering subscription-based services when you don't qualify for ([Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval)). Unlike Vaulting, this feature does not require advanced permissions from PayPal because PayPal manages the billing schedule for you. You can learn more about how PayPal Payments works with subscriptions [here](https://woocommerce.com/document/woocommerce-paypal-payments/#subscriptions-faq).

#### **What is the `Subscriptions Mode` setting for?**

Previously, the subscriptions functionality in the PayPal Payments was coupled to the Vaulting feature. To enable subscription-compatibility, the Vaulting feature has to be enabled.
In this feature preview, Vaulting and subscription-compatibility are now two separate options.
The Vaulting feature can be enabled while PayPal Subscriptions are used to process subscriptions products. PayPal could also be entirely disabled for subscriptions while Vaulting is enabled as the `Subscriptions Mode` setting essentially separates these features.

#### **Why is this feature more limited compared to PayPal Vaulting?**

PayPal Vaulting requires a PayPal **business** account and advanced permissions ([Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval)) which is not always easy to get approved for.
PayPal Subscriptions can be set up by **any PayPal account** holder, whether personal or business, with no special requirements. Only PayPal Payments and the [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) plugins are required. While this feature is more limited than Vaulting, it offers more transparency about billing schedules and is easily accessible to any PayPal account holder.

#### **Do PayPal Subscriptions replace Vaulting?**

No. Paypal Subscriptions are a complementary feature that is geared primarily toward users who do not qualify for Vaulting. Without Vault approval, recurring transactions via PayPal would not be possible otherwise. The PayPal Subscriptions feature is intended primarily for casual sellers or smaller businesses with recurring payment products that don't qualify for Vault approval.

#### **Can I use PayPal Subscriptions and Vaulting at the same time?**

Yes. If the `Subscriptions Mode` setting is configured with `PayPal Subscriptions` and the Vaulting feature is enabled, any subscription-type product linked to an active PayPal Subscription plan will be managed by PayPal and won't use payment methods saved in the Vault. In that case, only non-subscription type products can be purchased with payment methods saved in the Vault.

#### **How can a buyer view their subscription at PayPal?**

The subscription in the my-account section contains a link to the PayPal dashboard from where the buyer can see the subscription details at PayPal.
![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/1626e106-11b7-4f9c-b7ea-c2cbab2d8477)
