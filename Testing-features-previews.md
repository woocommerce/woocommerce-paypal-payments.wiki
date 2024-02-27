# What is the purpose of feature previews?

The WooCommerce PayPal Payments development team is dedicated to continuously integrating the latest features from PayPal. These Feature Previews are our way of letting you experience new features and provide invaluable feedback before they're incorporated into future updates. They are **opt-in** and require manual activation.

### **Disclaimer** 

**Please be aware that feature previews may not be fully developed or tested and could contain bugs or other issues. Their improvement and finalization will be based on our feature roadmap and your feedback.**

**We strongly recommend** testing these features in a staging environment first to ensure they align with your expectations. If you do choose to use them in a production environment, please proceed with caution and closely monitor the plugin's activity.

For instructions on testing these features, see below. If you encounter any issues or have questions during testing, please [reach out to our support team directly](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help).

The current PayPal Payments (pre-release) version includes the following feature previews for testing:
* **[Hosted Card Fields](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Testing-features-previews/#how-to-test-hosted-card-fields)** (already launched in selected regions
* **[Pay Later messaging Configurator](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Testing-features-previews/#how-to-test-the-pay-later-messaging-configurator)**

[Feedback](https://woocommerce.com/document/woocommerce-paypal-payments/#feedback) about new features is always appreciated by the development team.

***
Recently released features:
* [**PayPal Subscriptions**](https://woo.com/document/woocommerce-paypal-payments/#paypal-subscriptions) (automatic subscription renewal payments without requiring [Vault approval](https://woocommerce.com/document/woocommerce-paypal-payments/#get-vaulting-approval))
* [**Apple Pay**](https://woo.com/document/woocommerce-paypal-payments/#apple-pay) 
* [**Google Pay**](https://woo.com/document/woocommerce-paypal-payments/#google-pay)


***


## How to test Hosted Card Fields

### The Purpose of the Hosted Card Fields
PayPal continues to enhance their card field integrations to provide merchants with the latest features. The new [Hosted Card Fields](https://developer.paypal.com/beta/hosted-card-fields/integrate-direct-merchants/) offer [several benefits](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Testing-features-previews/#benefits-of-hosted-card-fields) over the old [Hosted Fields](https://developer.paypal.com/docs/checkout/advanced/sdk/v1/) and are available for testing following update 2.4.2.
You must be enabled for [Advanced Debit and Credit Card payments](https://woo.com/document/woocommerce-paypal-payments/#paypal-card-processing-acdc) to use this feature.

### Required preparations
#### Site requirements: 
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugin in any recent version
* [WooCommerce PayPal Payments](https://github.com/woocommerce/woocommerce-paypal-payments/releases) plugin version **2.4.2-rc1** or higher 
* [Advanced Card Processing supported](https://developer.paypal.com/docs/checkout/advanced/#link-eligibility) store location

#### Enabling Hosted Card Fields
The Hosted Card Fields integration is an opt-in feature that can be enabled through a code snippet or a small plugin.

* To activate the Hosted Card Fields, you can [**download and install this plugin**](https://drive.google.com/uc?export=download&id=1ThR6p29AUYivFzpbDZnVr3EljLtxUyTj). Activate this plugin to enable the Hosted Card Fields feature in PayPal Payments version **2.4.2-rc1** or higher:

[![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/fe91f104-1c91-49d5-8c77-2980b40e8684)](https://drive.google.com/uc?export=download&id=1ThR6p29AUYivFzpbDZnVr3EljLtxUyTj)


### Already integrated
* available for all supported Advanced Card Processing regions
* optional Cardholder Name field
* regular card payments
* 3D Secure card payments

### In development (for the official release)
* Vaulting & subscription support
* Save card without purchase
* Compatibility improvements for the "Place order" button behavior


### Screenshots

#### (Old) **Hosted Fields**:

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/44cffa3e-5b6e-44ab-94de-6eee84dccb97)
![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/86989622-7d1a-4b53-a783-6296c680b4df)



#### (New) **Hosted Card Fields**:

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/5c97a04c-ff4e-4db3-8e0b-cbd303103b3f)
![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/1529b80f-79d9-461e-bf89-c5a9ca35c072)

(Optional) **Cardholder Name field**:

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/5ed994a0-0ef6-426b-9b5b-60abec875097)

### Benefits of Hosted Card Fields

* Resolves `Hosted Fields payment is already in progress.` message that may occur during payments with classic Hosted Fields when the fields were re-rendered after an AJAX reload
* Modern look out of the box (no longer copies the default theme style)
* Card field data persists through AJAX reloads
* Automatically validates fields & highlights invalid data

![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/cf1b77a6-516f-4a0f-8520-c669dfc4c05c)



***



## How to test the Pay Later Configurator

### The Purpose of the Pay Later Configurator
PayPal continues to enhance its Pay Later offerings to provide merchants with the latest conversion-enhancing features. The PayPal Pay Later Configurator is a javascript module primarily responsible for handling the PayPal Buy Now Pay Later upstream messaging configuration flow on PayPal's partner
platforms.

### Required preparations
#### Site requirements: 
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) plugin in any recent version
* A special [WooCommerce PayPal Payments](https://drive.google.com/uc?export=download&id=1lS7GhozjAiDU5duL8itUpt4QudfVklyt) plugin version
* [Pay Later supported](https://woo.com/document/woocommerce-paypal-payments/#pay-later) store location

#### Enabling the Pay Later Configurator
The Pay Later Configurator is an opt-in feature that can be enabled with a special plugin version.

* To activate the Pay Later Configurator, [**download and install this special PayPal Payments plugin version**](https://drive.google.com/uc?export=download&id=1lS7GhozjAiDU5duL8itUpt4QudfVklyt). 
* This version can replace your existing PayPal Payments plugin. [How to manually install a plugin via WordPress Admin](https://wordpress.org/documentation/article/manage-plugins/#upload-via-wordpress-admin)

Using this plugin version, the Pay Later settings tab in the PayPal Payments configuration presents the new Pay Later Configurator to control the messaging presentment:
![image](https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/3184d6a9-c587-4361-af14-7b469b3b1000)
