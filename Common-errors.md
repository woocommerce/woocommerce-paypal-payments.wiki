These errors have been reported over time and may have occurred for different users for various reasons.
The error message may be the same for two different users, but the cause of it can be quite different. The cause often cannot be determined by the error alone. 

Please [get in touch with the support team](https://woocommerce.com/wp-admin/post.php?post=8738362&action=edit#get-help) when it is not clear how the error you experience could be resolved.

# Something went wrong. Please try again or choose another payment source.
This generic error can be caused by various factors, including but not limited to:

* negative PayPal API responses (e.g. currency not supported or invalid characters)
* potential plugin/theme conflicts
* REST endpoint blocked
* other web server configuration

These kinds of errors may be caused by a compatibility issue with a third-party plugin, an invalid plugin configuration, or temporary service disruptions at PayPal.

Usually, following [advanced troubleshooting steps](https://woocommerce.com/document/woocommerce-paypal-payments/#advanced-troubleshooting) helps to isolate the cause of the problem.

# Could not retrieve order.
This error usually occurs when the [smart button replacement](https://woocommerce.com/document/woocommerce-paypal-payments/#paypal-on-checkout-page) on the Checkout page fails, and a buyer attempts a payment by clicking the regular “Place order” button. 

When the “Place order” button is visible and clicked (not counting [express checkouts](https://woocommerce.com/document/woocommerce-paypal-payments/#paypal-on-non-checkout-pages)), this error occurs, and a failed order is created.
PayPal Payments requires the PayPal smart buttons to process payments.

This behavior could be caused by different factors, either on your site, or the buyer’s device/browser.
The first factor to understand is if this behavior can be reproduced consistently on your Checkout page. If yes, there may be a JavaScript error in the browser console (F12) preventing the JavaScript from being executed.
When the PayPal smart buttons are loading for you, the problem may have been on the user side.

Potential causes for this error include, but are not limited to: 
* JavaScript errors on the Checkout page
* plugin/theme conflicts, e.g.caching or security plugins
* unsupported browser (e.g. old mobile Safari versions or IE11)
* disabled JavaScript in the browser (PayPal requires JavaScript to work)

When this error occurs only sporadically, the most likely solution is to use a modern browser for the payment, like Chrome or Firefox.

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
