This page lists features in the PayPal plugin that have been deprecated over time.
Deprecated features are no longer recommended for use and may be removed in future versions. 
Developers are advised to transition to newer alternatives as soon as possible.


# Version 2.3.0 (Release Date)
--- 
**Feature name:** Payment vaulted checker functionality 

**Purpose:** Checks if the buyer has a saved payment token before capturing subscription payments (WooCommerce Subscriptions & PayPal Vaulting).

**Issue/PR:** [#1711](https://github.com/woocommerce/woocommerce-paypal-payments/pull/1711)

**Reason for Deprecation:** Compatibility issues. In some cases was causing subscription payments to fail despite payment token being present.

**Alternative:** No alternative. This functionality was moved into a separate module from where it can still be enabled with a filter.

`add_filter('woocommerce.deprecated-flags.woocommerce_paypal_payments.saved_payment_checker_enabled', '__return_true');`

OR

`putenv( 'PCP_SAVED_PAYMENT_CHECKER_ENABLED=1' );`

**Documentation:** 
<details>
  <summary>Click to reveal feature documentation</summary>

When using the payment token checker, the configured `Intent` setting, will be disregarded for subscription products, which will be handled with payment authorizations. When the customer completes the subscription payment, the payment is first authorized, and a WooCommerce order is created in the “On-hold” status. If the intent Capture is configured, the authorized payment may be captured automatically within three minutes. During this time, a webhook should be received, which confirms whether or not the payment method was successfully saved in the PayPal Vault.

The subscription payment is automatically captured if the intent is configured with Capture and the payment method was successfully saved in the PayPal Vault. The payment authorization can be captured manually while waiting for the webhook confirmation, but this is not recommended.
If the intent is configured with Capture and the payment method could not be saved in the PayPal Vault, the behavior is determined with the Subscription capture behavior if Vault fails setting.


#### Subscription capture behavior if Vault fails
Saving a payment method in the Vault [may fail under certain circumstances](https://woocommerce.com/document/woocommerce-paypal-payments/#troubleshooting-vaulting). The Subscription capture behavior if Vault fails option determines how these failure scenarios are handled.
The default configuration prevents subscription payments when the payment method was not saved in the Vault.


* **Void authorization & fail the order/subscription (default):**
The authorized subscription payment is voided, and the order is set to Failed. This configuration prevents subscription signups and payments without a saved payment method.
In this case, subscription orders would fail with the message “Could not process order because it was not possible to save the payment on PayPal. Order status changed from On hold to Failed.“
* **Capture authorized payment & set subscription to Manual Renewal:**
The authorized subscription payment is captured, and the subscription activates but is set to [Manual Renewal](https://woocommerce.com/document/subscriptions/renewal-process/#section-4). The failure to save the payment method is logged in an order note, and the payment confirmation mail for the customer includes additional information.
The customer has to manually confirm the renewal payment until a new payment method was saved in the Vault. Once a payment method was saved in the Vault, the subscription payment method could be changed to automatically renew via PayPal Payments.
* **Capture authorized payment & disregard missing payment method:**
The authorized subscription payment is captured, and the subscription activates. The failure to save the payment method is disregarded, and WooCommerce Subscriptions will attempt to renew the subscription at the scheduled date. If no payment method was saved in the Vault by the time of the renewal, the automatic renewal payment would fail due to the lack of a saved payment method. Automatic subscription renewal payments require a payment method saved in the Vault.

</details>

---