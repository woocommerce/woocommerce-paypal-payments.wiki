# What is the purpose of feature previews?

The WooCommerce PayPal Payments development team is dedicated to continuously integrating the latest features from PayPal. These Feature Previews are our way of letting you experience new features and provide invaluable feedback before they're incorporated into future updates. They are **opt-in** and require manual activation.

### **Disclaimer** 

**Please be aware that feature previews may not be fully developed or tested and could contain bugs or other issues. Their improvement and finalization will be based on our feature roadmap and your feedback.**

**We strongly recommend** testing these features in a staging environment first to ensure they align with your expectations. If you do choose to use them in a production environment, please proceed with caution and closely monitor the plugin's activity.

For instructions on testing these features, see below. If you encounter any issues or have questions during testing, please [reach out to our support team directly](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help).

The current PayPal Payments (pre-release) version includes the following feature previews for testing:
* **There are currently no feature previews available**

Recently released features:
* [**PayPal Subscriptions**](https://woo.com/document/woocommerce-paypal-payments/#paypal-subscriptions) (automatic subscription renewal payments without requiring [Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval))
* [**Apple Pay**](https://woo.com/document/woocommerce-paypal-payments/#apple-pay) 
* [**Google Pay**](https://woo.com/document/woocommerce-paypal-payments/#google-pay)

[Feedback](https://woocommerce.com/document/woocommerce-paypal-payments/#feedback) about new features is always appreciated by the development team.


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

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/b6da4655-ce6d-43ce-bc08-e23804242f46)


You can optionally enable the Vaulting feature if the connected PayPal merchant has [Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval). However, if already approved for Reference Transactions, it might be more advantageous to set the `Subscriptions Mode` to `PayPal Vaulting` for more flexible subscription payment processing. 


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

---

## How to Test Apple Pay with PayPal Payments

### The Purpose of the Apple Pay Integration
Apple Pay offers a convenient and secure payment method for many users on iOS devices. Historically, integrating Apple Pay required a direct relationship with Apple and often involved complex developer tasks. This new feature simplifies the integration, allowing even small businesses to offer Apple Pay as a payment option via PayPal.

### Required Preparations
#### Site requirements:
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugin in any recent version
* [WooCommerce PayPal Payments](https://github.com/woocommerce/woocommerce-paypal-payments/releases) plugin version **2.3.0-rc2** or higher 
* WooCommerce store location must be set to US/UK/CA

### Account Requirements
* US/UK/CA merchants only
* Must sign up for Apple Pay (disconnect account from the plugin, onboard again with Apple Pay option checked)
* Must register all used (sub)domains for Apple Pay at PayPal ([Sandbox Registration](https://www.sandbox.paypal.com/businessmanage/account/payments) / [Live Registration](https://www.paypal.com/businessmanage/account/payments))

### Enabling Apple Pay Features
The Apple Pay integration is an opt-in feature that can be enabled through a code snippet or a small plugin. Here are three ways to enable it:

* **Option 1**: [**Install & activate this plugin**](https://drive.google.com/uc?export=download&id=17u5bSBrS0uhnauQ0m6GWelekouhE_K5f) to enable the **Apple Pay** & **Google Pay** features in PayPal Payments version **2.3.0-rc1** or higher.

[![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/ffe96435-6a9e-4b0c-adad-1464dc999917)](https://drive.google.com/uc?export=download&id=17u5bSBrS0uhnauQ0m6GWelekouhE_K5f)

* **Option 2**: Alternatively, add `add_filter( 'woocommerce.feature-flags.woocommerce_paypal_payments.applepay_enabled', '__return_true' );` to a plugin like [Code Snippets](https://wordpress.org/plugins/code-snippets/). Adding it to the `functions.php` file of the active (child) theme probably will **not** work as the theme is loaded too late.

* **Option 3**: Alternatively, add `putenv( 'PCP_APPLEPAY_ENABLED=1' );` to the `wp-config.php` file


### Setup instructions for Apple Pay
* After activating Google Pay features with any of the abovementioned options, navigate to the `Standard Payments` tab
* Check `Enable Apple Pay button` and save the settings

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/429c6c89-51ff-4a84-81e3-6af6ef473bde)

* The Apple Pay button will automatically appear in all enabled **Smart Button Locations** below the PayPal button

**Note:** The Apple Pay button will only be visible on [supported devices](https://support.apple.com/en-us/HT208531) with the Safari browser.

**Important:** You need to register ([Sandbox Registration](https://www.sandbox.paypal.com/businessmanage/account/payments) / [Live Registration](https://www.paypal.com/businessmanage/account/payments)) any domain names in your sandbox and production environment that will show an Apple Pay button. 
The Apple Pay payment method won’t work if the domain isn’t registered. There is no option to override this.

### Testing instructions for Apple Pay (PayPal Sandbox)
* Create an Apple developer sandbox account or log into your existing one
* On your website, navigate to any page with the Apple Pay button, e.g. Checkout page
* Fill in all required form fields
* Choose the PayPal gateway
* Click on the Apple Pay button
* In the Apple Pay payment sheet, select your payment method and confirm the payment

* The payment should complete and redirect you to the order-received page

### Apple Pay FAQ

#### **What is Apple Pay?**

Apple Pay is a digital payment system developed by Apple. It allows users to make payments using their iOS and Mac devices using the Safari browser. With Apple Pay, users can link their credit cards, debit cards, and bank accounts for seamless transactions.

#### **Can the Apple Pay button be shown in a separate gateway on the Checkout page?**

For now, the Apple Pay button is only available within the PayPal gateway. The development team is working to make separating all payment buttons into their gateway possible.

#### **Do I need to manually upload the domain verification file to my server?**
No. PayPal Payments automatically ensures that Apple is presented with the domain verification file from `yourdomain.com/.well-known/apple-developer-merchantid-domain-association `
Please ensure that there is no validation file present from a third-party Apple Pay integration as these may use a different file and could result in Apple Pay payments via PayPal failing.

---

## How to Test Google Pay with PayPal Payments

### The Purpose of the Google Pay Integration
Google Pay offers a seamless payment experience for Android and web users. Historically, integrating Google Pay required specific technical configurations. This new feature streamlines the process, enabling businesses of all sizes to offer Google Pay as a payment option through PayPal.

### Required Preparations
#### Site requirements:
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugin in any recent version
* [WooCommerce PayPal Payments](https://github.com/woocommerce/woocommerce-paypal-payments/releases) plugin version **2.3.0-rc2** or higher 
* WooCommerce store location must be set to US/UK/CA

### Account Requirements
* US/UK/CA merchants only
* Must sign up for Google Pay (disconnect account from the plugin, onboard again with Google Pay option checked)

### Enabling Google Pay Features
The Google Pay integration is an opt-in feature that can be enabled through a code snippet or a small plugin. Here are three ways to enable it:

* **Option 1**: [**Install & activate this plugin**](https://drive.google.com/uc?export=download&id=17u5bSBrS0uhnauQ0m6GWelekouhE_K5f) to enable the **Google Pay** & **Apple Pay** features in PayPal Payments version **2.3.0-rc1** or higher.

[![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/ffe96435-6a9e-4b0c-adad-1464dc999917)](https://drive.google.com/uc?export=download&id=17u5bSBrS0uhnauQ0m6GWelekouhE_K5f)

* **Option 2**: Alternatively, add `add_filter( 'woocommerce.feature-flags.woocommerce_paypal_payments.googlepay_enabled', '__return_true' );` to a plugin like [Code Snippets](https://wordpress.org/plugins/code-snippets/). Adding it to the `functions.php` file of the active (child) theme probably will **not** work as the theme is loaded too late.

* **Option 3**: Alternatively, add `putenv( 'PCP_GOOGLEPAY_ENABLED=1' );` to the `wp-config.php` file

### Setup instructions for Google Pay
* After activating Google Pay features with any of the abovementioned options, navigate to the `Standard Payments` tab
* Check `Enable Google Pay button` and save the settings

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/9751e5bd-34c4-4431-acfa-81b57bc6b73f)

* The Google Pay button will automatically appear in all enabled **Smart Button Locations** below the PayPal button

### Testing instructions for Google Pay (PayPal Sandbox)
* Create a Google account or log into your existing one
* Join this group with your Google account: https://developers.google.com/pay/api/web/guides/resources/test-card-suite
* After joining this group, you automatically have access to a set of virtual credit cards that can be used for testing different card issuers
* On your website, navigate to any page with the Google Pay button, e.g. Checkout page
* Fill in all required form fields
* Choose the PayPal gateway
* Click on the Google Pay button
* In the Google Pay popup window, select a test card

<details>
  <summary>Click to reveal test card selection</summary>
<be>

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/b807e1c7-cff9-420d-9d38-c51ba30c7fe4)
</details>

* In the Google Pay popup window, click **Pay**
* The payment should complete and redirect you to the order-received page

### Google Pay FAQ

#### **What is Google Pay?**

Google Pay is a digital payment system developed by Google. It allows users to make payments using their smartphones, tablets, or smartwatches. With Google Pay, users can link their credit cards, debit cards, and bank accounts for seamless transactions.

#### **Can the Google Pay button be shown in a separate gateway on the Checkout page?**

For now, the Google Pay button is only available within the PayPal gateway. The development team is working to make separating all payment buttons into their gateway possible.

#### **What does the "Enable Google Pay shipping callback" setting do?**

This setting is not yet functional. But it will eventually allow the transmission of buyer billing/shipping address data from Google to your store, similar to how the PayPal buttons work on the non-Checkout page.
