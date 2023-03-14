### Adding modules and accessing the plugin container
To access the container from the outside, add your module using a filter provided below. 

Inside your module, you will be able to access and extend or modify the container. 
This is a simplified example:

//composer.json
```json
{
  "name": "vendor_name/test-plugin",
  "description": "description",
  "minimum-stability": "stable",
  "require": {
    "dhii/module-interface": "0.3.x-dev"
  }
}
```
//your-plugin.php
```php
$module = new class implements Dhii\Modular\Module\ModuleInterface{
	public function setup(): ServiceProviderInterface
	{
		return new ServiceProvider(
			[], //place here your services you want to add to container,
                        [] // place here your extensions to replace existing container services (see links below for more details).
		);
	}
	
	public function run(ContainerInterface $c): void
	{
                //here you can get the container instance and do something with it.
		add_action('admin_notices', function() use ($c){
			$c->get('admin-notices.renderer')->render();
		});
	}
};

add_filter('woocommerce_paypal_payments_modules', function($modules) use ($module) {
	array_push($modules, $module);
	
	return $modules;
});
```
See https://github.com/container-interop/service-provider and  https://github.com/Dhii/module-interface for more details.

### Change button placement via render hooks
The default smart button placement can be modified with these available render hooks:
* `woocommerce_paypal_payments_checkout_button_renderer_hook`
* `woocommerce_paypal_payments_checkout_dcc_renderer_hook`
* `woocommerce_paypal_payments_pay_order_dcc_renderer_hook`
* `woocommerce_paypal_payments_proceed_to_checkout_button_renderer_hook`
* `woocommerce_paypal_payments_mini_cart_button_renderer_hook`
* `woocommerce_paypal_payments_single_product_renderer_hook`

Example filter to display the smart buttons on the single product page below the `add to cart` button:
```php
add_filter('woocommerce_paypal_payments_single_product_renderer_hook', function() {
    return 'woocommerce_after_add_to_cart_button';
});
```
Depending on the theme, this may need custom CSS to add a margin to the `#ppc-button-ppcp-gateway` div.

[This page](https://premmerce.com/woocommerce-hooks-guide/) lists all available WooCommerce hooks. Some themes or page builders may not provide all default hooks, which can result in the buttons not rendering.

### Add advanced credit and debit card (ACDC) countries
PayPal Payments enables the Advanced Card Processing for the officially supported countries/currencies as listed here: https://developer.paypal.com/docs/checkout/advanced/#link-eligibility

The filters below extend the supported country and currency list from within the plugin. Whether or not the PayPal account is operating from an supported or unsupported region, PayPal must first approve [the application for advanced card payments](https://woocommerce.com/document/woocommerce-paypal-payments/#paypal-card-processing-acdc).

`woocommerce_paypal_payments_supported_country_currency_matrix` - To filter supported countries and their currencies.

`woocommerce_paypal_payments_supported_country_card_matrix` - To filter supported countries and their cards.

Here is the example of how the filters can be used to allow ACDC for Singapore.
```php
add_filter('woocommerce_paypal_payments_supported_country_currency_matrix', static function(array $countries): array {

    $countries['SG'] = [
        'AUD',
        'CAD',
        'CHF',
        'CZK',
        'DKK',
        'EUR',
        'GBP',
        'HKD',
        'HUF',
        'JPY',
        'NOK',
        'NZD',
        'PLN',
        'SEK',
        'SGD',
        'USD',
    ];

    return $countries;
});

add_filter('woocommerce_paypal_payments_supported_country_card_matrix', static function(array $countries): array {

    $countries['SG'] = [
        'mastercard' => [],
        'visa'       => [],
        'amex'       => array( 'AUD' ),
    ];

    return $countries;
});
```

### Modify the order creation request body data

`apply_filters( 'ppcp_create_order_request_body_data', array $data )`
Filters the order creation request body data.

**Parameters**

**$data**. (array) The order creation request body data.

**More Information**

The filter will allow to modify the request body data before it is sent to PayPal. The structured data is created in regards of how PayPal API expects it so if after modification it contains the incorrect parts then the error message will be shown.

**Example**

Filter is used to modify the **Brand Name**  to be _New Brand Name_

```php
add_filter('ppcp_create_order_request_body_data', static function (array $data): array {
    $data['application_context']['brand_name'] = 'New Brand Name';
    return $data;
});
```
Result:

<img width="714" alt="Screen Shot 2022-03-16 at 15 58 19" src="https://user-images.githubusercontent.com/11319597/158586603-678e148b-938e-4fa6-981d-4aad8e2dbdb1.png">


### Basic Checkout form field validation before creating the PayPal order
PayPal Payments [version 1.9.0](https://github.com/woocommerce/woocommerce-paypal-payments/releases/tag/1.9.0) added a basic form field validation to improve the behavior outlined in [#513](https://github.com/woocommerce/woocommerce-paypal-payments/issues/513).
Update 2.0 disabled the basic validation by default in favor of a different validation behavior. Use this filter to enable the basic validation if the regular validation does not catch all custom fields:
```php
add_filter( 'woocommerce_paypal_payments_basic_checkout_validation_enabled', '__return_true' );
```

This basic validation will prevent the user from attempting the payment by throwing an error similar to WooCommerce when not all fields are filled (e.g. terms checkbox). 

In PayPal Payments version 1.9.0 - 1.9.5, the feature is enabled by default and can be disabled with this filter:
```php
add_filter( 'woocommerce_paypal_payments_basic_checkout_validation_enabled', '__return_false' );
```

In PayPal Payments version 2.0, an early server-side checkout validation has been implemented. The validation is triggered in a non-standard way and may cause issues on some sites. To disable the early checkout validation, use this filter:
```php
add_filter( 'woocommerce_paypal_payments_early_wc_checkout_validation_enabled', '__return_false' );
```

### Disable smart buttons on the single product page for specific products 

The `woocommerce_paypal_payments_product_supports_payment_request_button` hook can be used to hide the smart buttons on specific product pages. In the example below, the buttons are hidden for subscription-type products:

```php
function ppcp_remove_single_product_buttons( $enable_button, $product ){
    if ( $product->is_type( 'subscription' ) ) {
       $enable_button = false;
    }
    return $enable_button;
}
add_action( 'woocommerce_paypal_payments_product_supports_payment_request_button', 'ppcp_remove_single_product_buttons', 10, 2 );
```
The Cart, Mini Cart, and Checkout buttons are not affected by this filter.

### Adding a gateway icon

While PayPal Payments does not provide a default payment gateway icon, you can add one with a filter like the one below.
Exchange the `img src` for any icon URL you prefer. 
```php
function woocommerce_paypal_payments_gateway_icon( $icon, $id ) {
    if ( $id === 'ppcp-gateway' ) {
        return '<img src="' . esc_url( plugins_url( 'woocommerce-paypal-payments/modules/ppcp-wc-gateway/assets/images/paypal.png', ) ) . '" > ';
	}
		if ( $id === 'ppcp-pay-upon-invoice-gateway' ) {
       return '<img src="' . esc_url( plugins_url( 'woocommerce-paypal-payments/modules/ppcp-wc-gateway/assets/images/paypal.png', ) ) . '" > ';
    } else {
        return $icon;
    }
}
add_filter( 'woocommerce_gateway_icon', 'woocommerce_paypal_payments_gateway_icon', 10, 2 );
```
The `ppcp-pay-upon-invoice-gateway` is only relevant for merchants from Germany.

The Advanced Card Processing feature already provides a selection of default credit card icons depending on the eligibility.


### Add custom Tracking Carrier/Status

PayPal Payments offers a Tracking integration to send shipment data to PayPal.
These filters can add a new carrier and a new shipping status:
```php

add_filter('woocommerce_paypal_payments_tracking_carriers', static function(array $carriers): array {
    $carriers['DE']['items']['custom'] = 'Custom';
    return $carriers;
});

add_filter('woocommerce_paypal_payments_tracking_statuses', static function(array $statuses): array {
    $statuses['custom'] = 'Custom';
    return $statuses;
});
```

### Modify tracking data before creating/updating in PayPal

**Parameters**

**$data**. (array) The tracking data. (_transaction_id_, _status_, _tracking_number_, _carrier_)

Please note: Status can only be changed to the [values PayPal allows](https://developer.paypal.com/docs/tracking/reference/shipping-status/)

Please note: Carrier can only be changed to the [values PayPal allows](https://developer.paypal.com/docs/tracking/reference/carriers/)

**$order_id**. (int) The WooCommerce Order ID.

**More Information**

The filter will allow to modify the tracking data before it is sent to PayPal. The structured data is created in regards of how PayPal API expects it so if after modification it contains the incorrect parts then the error message will be shown.

**Example**

Filter is used to modify the **Status**  to be _DELIVERED_ when adding for first time.

```php
add_filter('woocommerce_paypal_payments_tracking_data_before_sending', static function(array $data, int $order_id){
    $data['status'] = "DELIVERED";
    return $data;
}, 10, 2);
```

Filter is used to modify the **Status**  to be _DELIVERED_ when updating the existing tracking.

```php
add_filter('woocommerce_paypal_payments_tracking_data_before_update', static function(array $data, int $order_id){
    $data['status'] = "DELIVERED";
    return $data;
}, 10, 2);
```

### Action: before/after tracking is added/updated

**Parameters**

**$order_id**. (int) The WooCommerce Order ID.

**$data**. (array) The tracking data. (_transaction_id_, _status_, _tracking_number_, _carrier_)

**More Information**

The action will allow to hook when tracking information is about to be added/updated or after it is added/updated.

**Example**

Before:

```php
add_action('woocommerce_paypal_payments_before_tracking_is_added', static function(int $order_id, array $data){
    ///do whatever is needed
}, 10, 2);
```

```php
add_action('woocommerce_paypal_payments_before_tracking_is_updated', static function(int $order_id, array $data){
    ///do whatever is needed
}, 10, 2);
```

After:

```php
add_action('woocommerce_paypal_payments_after_tracking_is_added', static function(int $order_id, array $data){
    ///do whatever is needed
}, 10, 2);
```

```php
add_action('woocommerce_paypal_payments_after_tracking_is_updated', static function(int $order_id, array $data){
    ///do whatever is needed
}, 10, 2);
```

### Disable PayPal Checkout Gateway migration layer (PPEC Helper)

PayPal Payments [automatically takes over subscriptions](https://woocommerce.com/document/woocommerce-paypal-payments/#paypal-checkout-gateway-migration-layer) from the PayPal Checkout plugin.

Add this filter to disable the subscription migration functionality:

```php
add_filter('woocommerce_paypal_payments_process_legacy_subscriptions', static function(){
return false;
});
```
### Disable item breakdown being sent to PayPal

By default, PayPal Payments sends the items breakdown to PayPal so the purchased items can be seen in the PayPal order. Enbabling this filter will turn off the functionality and leave the PayPal order with no items.
```php
add_filter( 'ppcp_ditch_items_breakdown', '__return_true' );
```

### Disable PayPal fee & payout display in WooCommerce order

By default, PayPal Payments displays the PayPal fees and PayPal payout amounts in the WooCommerce order:

![image](https://user-images.githubusercontent.com/70433191/225009249-771bdcb7-5771-4e42-8b90-286b5a92648f.png) 


Use this filter to turn off the fee & payout display:
```php
add_filter( 'woocommerce_paypal_payments_show_fees_on_order_admin_page', '__return_false' );
```
![image](https://user-images.githubusercontent.com/70433191/225009274-73519ea8-1f93-4be0-bbdc-9fd8aa6a4e19.png)