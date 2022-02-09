### Add advanced credit and debit card (ACDC) countries

`woocommerce_paypal_payments_supported_country_currency_matrix` - To filter supported countries and their currencies.
`woocommerce_paypal_payments_supported_country_card_matrix` - To filter supported countries and their cards.

Here is the example of how the filters can be used to allow ACDC for Singapore.
```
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