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

In some cases, it can be enough to disconnect and reconnect using the [onboarding wizard](https://woocommerce.com/document/woocommerce-paypal-payments/#connect-paypal-account). Other times, the merchant may need to reach out to the [PayPal Merchant Support](https://www.paypal.com/smarthelp/contact-us/) to clarify the account verification status before payments can be received.