These errors have been reported over time and may have occurred for different users for various reasons.
The error message may be the same for two different users, but the cause of it can be quite different. The cause often cannot be determined by the error alone. 

Please [get in touch with the support team](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help) when it is not clear how the error you experience could be resolved.

# INSTRUMENT_DECLINED

The error `INSTRUMENT_DECLINED` is returned by PayPal with the message:

> The instrument presented was either declined by the processor or bank, or it can't be used for this payment.

**This is a payment decline, not a store misconfiguration.** PayPal, the buyer's card issuer, or the processing bank refused the funding instrument the buyer selected. The decision is made outside of WooCommerce and outside of the plugin, so it cannot be resolved by changing plugin settings, downgrading the plugin, or reconnecting the PayPal account.

Common reasons on the buyer's side include insufficient funds or credit limit, an expired or blocked card, bank-side fraud-prevention rules, a card type or currency the issuer does not allow for this transaction, or a Pay Later application that was not approved.

## How the plugin handles the decline

`INSTRUMENT_DECLINED` is treated as a **recoverable** error. The buyer is sent back to PayPal to select a different funding source. The decline is recorded as an order note.

## What merchants can do

1. **Check the order notes.** Confirm the recorded reason is really `INSTRUMENT_DECLINED` and not a different error.
2. **Collect the Debug ID.** Go to **WooCommerce → Status → Logs** and open the latest `woocommerce-paypal-payments` log. Each failed request contains a PayPal Debug ID. PayPal support cannot investigate a decline without it. **Debug IDs expire after roughly 48 hours**, so collect them while the failures are recent.
3. **Contact [PayPal Merchant Technical Support](https://www.paypal.com/smarthelp/contact-us/)** with the Debug IDs, the affected transaction dates and the payment method used. Only PayPal can see the processor and issuer response behind the decline.
4. **Advise the buyer** to complete the order with a different payment method, or to contact their bank or card issuer if the decline repeats.

## What to expect from the investigation

In many cases PayPal will confirm that the transaction was declined by the card issuer or by risk-review rules, and no further action is available to the merchant. That is a legitimate outcome rather than an unfinished investigation. Declines are a normal part of card processing, and a low background rate of `INSTRUMENT_DECLINED` is expected on any store.

Escalate to us via [support](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help) if the decline rate rises sharply without a matching change in traffic, if declines are concentrated on a single payment method (for example only Pay Later), or if PayPal confirms the transaction was approved on their side while the WooCommerce order still shows as **Failed**.

# PAYMENT_DENIED

The error `PAYMENT_DENIED` means PayPal refused the payment. Like [`INSTRUMENT_DECLINED`](#instrument_declined), this is a decision made on PayPal's side and cannot be resolved through plugin settings.

The difference is where the block usually sits. `INSTRUMENT_DECLINED` typically points at the funding instrument (card, bank, credit line). `PAYMENT_DENIED` is more often tied to the state of the buyer's PayPal account or to PayPal's own risk review.

Per [PayPal's guidance](https://www.paypal.com/us/cshelp/article/why-did-i-get-the-payment_denied-api-response-or-my-customers-card-declined--ts1061), typical causes are:

* the payment was declined by the bank, card issuer or PayPal
* the card is expired, or the billing address is outdated
* the buyer's PayPal account is limited
* the buyer still needs to confirm their identity, email address or card with PayPal

## What merchants can do

Most causes are on the buyer's side and only the buyer can clear them. Ask the buyer to check their PayPal account for pending confirmations or limitations, or to contact [PayPal Customer Support](https://www.paypal.com/us/smarthelp/contact-us).

**PayPal will not share the reason for a denial with the merchant.** Consumer privacy rules prevent it, so a support request from the merchant side will usually not produce a cause. Collect the Debug ID from **WooCommerce → Status → Logs** (source `woocommerce-paypal-payments`) and contact [PayPal Merchant Technical Support](https://www.paypal.com/smarthelp/contact-us/) only if the denials are widespread rather than tied to individual buyers. Debug IDs expire after roughly 48 hours.
# Something went wrong. Please try again or choose another payment source.
This generic error can be caused by various factors, including but not limited to:

* negative PayPal API responses (e.g. currency not supported or invalid characters)
* potential plugin/theme conflicts
* REST endpoint blocked
* other web server configuration

These kinds of errors may be caused by a compatibility issue with a third-party plugin, an invalid plugin configuration, or temporary service disruptions at PayPal.

Usually, following [advanced troubleshooting steps](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Advanced-Troubleshooting) helps to isolate the cause of the problem.

# The payee does not have a PayPal account.
This error can occur either when the API credentials are invalid, or the merchant’s PayPal account is not verified.

In some cases, disconnecting and reconnecting the account using the [onboarding wizard](https://woocommerce.com/document/woocommerce-paypal-payments/#connect-paypal-account) may be sufficient to resolve the error. Other times, the merchant may need to reach out to the [PayPal Merchant Support](https://www.paypal.com/smarthelp/contact-us/) to clarify the account verification status before payments can be received.

# DUPLICATE_INVOICE_ID
The error `DUPLICATE_INVOICE_ID` error is a security feature from PayPal to prevent accidental double payments.

PayPal Payments automatically sets an "invoice prefix" and then sends the WooCommerce order numbers in the pattern "invoice prefix + ordernumber" to PayPal.
When the prefix is set to `cfbdg-` and the order number is `123`, PayPal Payments sends the invoice ID `cfbdg-123` to PayPal.

Under certain circumstances, PayPal Payments may send an invoice ID that already exists at PayPal and the transaction would fail.
This can happen, for example, when an older backup from the website is restored, as the most recent WooCommerce orders may not exist anymore after the restore. As soon as WooCommerce attempts to create a new order with the number `123` and the same invoice prefix, PayPal would throw this error to prevent accidental double payments because there is already a payment at PayPal with the same invoice ID.

This feature can be disabled at PayPal, though the recommendation is to keep it enabled. Please ensure that every site using PayPal Payments with your account has a unique invoice prefix.

But to disable this feature at PayPal, follow these steps:

1. Log in to your Business PayPal account (https://www.paypal.com/businessmanage/preferences/payments)
2. Go to the Payments Preferences section
3. Under the "Block accidental payments:" section, select the option "No, allow multiple payments per invoice ID"

With this feature disabled, PayPal no longer throws an error when an invoice number that already exists in the system is submitted.


# Custom field not validated when clicking the PayPal button
Imagine you added custom code to your checkout page, which verifies if certain conditions are met when clicking “Place order”. The hook `woocommerce_checkout_process` is frequently used for validating that the condition is met. If the conditions are not met, it does not allow the order to be placed and displays an error message. Here is an example code snippet to add a checkbox to the checkout page and validate it:
```php
/**
 * Add a checkbox field to the checkout
 **/
add_action( 'woocommerce_review_order_before_submit', function() {
    woocommerce_form_field( 'custom_checkbox', array(
        'type'          => 'checkbox',
        'required'      => true,
        'label'         => 'This checkbox must be checked to proceed with the payment.',
    )); 
}, 9 );

/**
 * Validate the checkbox on the checkout when clicking "Place order" button
 **/
add_action( 'woocommerce_checkout_process', function() {
    if ( ! isset( $_POST['custom_checkbox'] ) ) {
        wc_add_notice( __( 'Please acknowledge the required checkbox.' ), 'error' );
    }
});

```

**Q:** What happens? This code works with most payment methods, but the PayPal popup window opens despite the box not being checked. The validation step does not happen before the payment process starts.

**A:** The hook `woocommerce_checkout_process` is called only after creating the PayPal order (when closing the popup), so it would not be considered when _clicking_ the PayPal button.

To solve this problem, you can use the hook `woocommerce_after_checkout_validation` because [validate_checkout](https://github.com/woocommerce/woocommerce/blob/1e94d3fc180783fd17ae096e84b87dda21dfc5e4/plugins/woocommerce/includes/class-wc-checkout.php#L849) is called after clicking the smart button but before loading the popup window.
```php
/**
 * Validate the checkbox field on the checkout when clicking "Place order" button & the PayPal smart buttons
 **/
add_action( 'woocommerce_after_checkout_validation', function() {
    if ( ! isset( $_POST['custom_checkbox'] ) ) {
        wc_add_notice( __( 'Please acknowledge the required checkbox.' ), 'error' );
    }
});

```

Alternatively, enabling the [basic validation](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Actions-and-Filters#checkout-form-field-validation-before-creating-the-paypal-order) can help validate custom fields.




# Known issue: Fatal error when updating via .zip file upload

When updating from version 2.x or 3.x to 4.x by manually uploading the `.zip` file through **Plugins → Add New → Upload Plugin** or via Dashboard → Updates, WordPress may display a fatal error at the bottom of the "Update completed" page and send an automated email to the site administrator with the subject "Your site is experiencing a technical issue". The mail may contain error details like these, but the actual error message may vary:
```php
PHP Fatal error: Uncaught TypeError: WooCommerce\PayPalCommerce\Settings\Endpoint\RefreshFeatureStatusEndpoint::__construct(): Argument #1 ($cache) must be of type WooCommerce\PayPalCommerce\ApiClient\Helper\Cache, WooCommerce\PayPalCommerce\WcGateway\Settings\Settings given, called in .../modules/ppcp-settings/services.php on line 175 and defined in .../modules/ppcp-settings/src/Endpoint/RefreshFeatureStatusEndpoint.php:51
``` 

**This error is harmless and can be ignored.** It is a one-time occurrence caused by the old plugin code clashing with new files during the upload process on `update.php` & `update-core.php` admin pages. It will not appear again after the update completes, and it has no effect on plugin functionality or site stability.

**This error does not occur during:**
* Auto-updates
* Updates via the Plugins page ("Update now" link)

It occurs only when the plugin is updated via Dashboard → Updates, or the `.zip` file is manually uploaded while an older version of the plugin is already active. 

**This error does occur during:**
* Updates via Dashboard → Updates
* Manual `.zip` file upload on Plugins → Add Plugin → Upload Plugin

The error can be avoided by first deactivating the PayPal Payments plugin before updating to version 4.x via Dashboard or manual `.zip` file upload.

# Gateway activation email from WooCommerce after updating to 4.x

When updating from 2.x or 3.x to 4.x, merchants who previously had APMs (Alternative Payment Methods) enabled (opt-out by default) will have separate APM gateways automatically enabled. This may trigger multiple WooCommerce emails with a title like "_Payment gateway 'Przelewy24 (via PayPal)' enabled_".

This is expected. Legacy APM smart buttons are no longer supported in the new UI and have been converted to individual WooCommerce gateways with dedicated controls. **No new payment methods are being activated; only the visibility of previously enabled ones changes.**
Some users may not have been aware that PayPal Payments enables multiple payment methods beyond PayPal by default. APMs like iDEAL, Bancontact, or Przelewy24 were always part of the default configuration for merchants in supported countries, but their visibility was quite limited both in the admin UI and on the Checkout page.

### **Legacy behavior**

* APMs appeared as additional buttons inside the PayPal button stack
* Visibility was controlled by the buyer's IP address (e.g. Dutch IP for iDEAL)
* Not always listed as separate gateways in WooCommerce settings

### **New UI behavior**

* APMs are individual WooCommerce payment gateways
* Visibility is determined by the buyer's billing country
* Shown as separate entries in WooCommerce settings (more visible to merchants and eligible buyers)