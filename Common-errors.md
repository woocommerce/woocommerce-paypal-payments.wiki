These errors have been reported over time and may have occurred for different users for various reasons.
The error message may be the same for two different users, but the cause of it can be quite different. The cause often cannot be determined by the error alone. 

Please [get in touch with the support team](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help) when it is not clear how the error you experience could be resolved.

# Something went wrong. Please try again or choose another payment source.
This generic error can be caused by various factors, including but not limited to:

* negative PayPal API responses (e.g. currency not supported or invalid characters)
* potential plugin/theme conflicts
* REST endpoint blocked
* other web server configuration

These kinds of errors may be caused by a compatibility issue with a third-party plugin, an invalid plugin configuration, or temporary service disruptions at PayPal.

Usually, following [advanced troubleshooting steps](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Advanced-Troubleshooting) helps to isolate the cause of the problem.

# Could not retrieve order.

The error message `Could not retrieve order` may manifest due to various reasons. However, a common cause is a malfunction of the [smart button replacement on the Checkout page](https://woocommerce.com/document/woocommerce-paypal-payments/#paypal-on-checkout-page), which can inadvertently lead the buyer to use the traditional "Place order" button. This issue arises because PayPal Payments is designed to process orders through the PayPal smart buttons, creating a failed order scenario if the regular "Place order" button is used instead.

When the PayPal buttons are enabled on a specific page, such as the Checkout page, the plugin loads the `button.js` file. This script is responsible for a range of tasks, including concealing the standard "Place order" button, displaying a loading spinner, and initiating the PayPal button script.

Occasionally, the `button.js` might not be correctly enqueued due to various factors, such as [caching or minification conflicts](https://woocommerce.com/document/woocommerce-paypal-payments/#faq-paypal-smart-buttons-not-loading). The button.js should not be cached, minified, or delivered via CDN to avoid such problems. Similarly, issues like passing invalid data to PayPal (like an [unsupported currency](https://woocommerce.com/document/woocommerce-paypal-payments/#faq-which-currencies-are-supported)) can prevent the proper loading of the PayPal buttons. 
If the "Place order" button is present on the PayPal gateway and a buyer clicks it, it triggers the `Could not retrieve order` error. Technically, the "Place order" button isn't designed to work under such conditions.

To troubleshoot and rectify this issue, follow these steps:

* From the Network tab in the browser console, verify the `button.js` script is loaded
* The `button.js` script should result in the PayPal script `js?client-id=` loading:
<a href="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/937b4801-cdab-4ba8-bc30-65ce1c9df451" target="_blank">
  <img src="https://github.com/woocommerce/woocommerce-paypal-payments/assets/70433191/937b4801-cdab-4ba8-bc30-65ce1c9df451" width="800" height="auto">
</a>


* When the PayPal button script loads, verify if the PayPal smart buttons are visible on your Checkout page.
* If they are, test if the error occurs when clicking the PayPal button or completing a PayPal payment.
* If the regular "Place order" button appears instead of the PayPal button, there might be an error on your site causing this issue.

Potential causes to investigate include:

* JavaScript console errors present on the Checkout page.
* Conflicts with other plugins or themes, particularly those involving caching, minification, or security plugins.
* Utilization of an unsupported browser, such as outdated mobile Safari versions or IE11.
* Disabled JavaScript in the browser (as PayPal requires JavaScript for operation).
* For sporadic error occurrences, suggest to buyers the use of modern browsers like Chrome or Firefox.

Things to try if the above information did not help:

* remove/add any entry to the Hide Funding Source(s) setting in the Standard Payments tab and save the settings, visit Checkout again
* change any button style setting (e.g. Layout or Color)

By following these steps, you should generally be able to figure out the cause of the error and deploy an appropriate solution.

Should you still face difficulties in diagnosing the issue, please [contact our support team](https://woocommerce.com/document/woocommerce-paypal-payments/#get-help) for further assistance.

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
        'class'         => array('form-row privacy'),
        'label_class'   => array('woocommerce-form__label woocommerce-form__label-for-checkbox checkbox'),
        'input_class'   => array('woocommerce-form__input woocommerce-form__input-checkbox input-checkbox'),
        'required'      => true,
        'label'         => 'This checkbox must be checked to proceed with the payment.',
    )); 
}, 9 );

/**
 * Validate the checkbox on the checkout when clicking "Place order" button & the PayPal smart buttons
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
 * Validate the checkbox field on the checkout when clicking "Place order" button
 **/
add_action( 'woocommerce_after_checkout_validation', function() {
    if ( ! isset( $_POST['custom_checkbox'] ) ) {
        wc_add_notice( __( 'Please acknowledge the required checkbox.' ), 'error' );
    }
});

```

Alternatively, enabling the [basic validation](https://github.com/woocommerce/woocommerce-paypal-payments/wiki/Actions-and-Filters#checkout-form-field-validation-before-creating-the-paypal-order) can help validate custom fields.