## apply_filters( 'ppcp_create_order_request_body_data', array $data )
Filters the order creation request body data.

### Parameters

**$data**. (array) The order creation request body data.

### More Information

The filter will allow to modify the request body data before it is sent to PayPal. The structured data is created in regards of how PayPal API expects it so if after modification it contains the incorrect parts then the error message will be shown.

### Example

Filter is used to modify the **Brand Name**  to be _New Brand Name_

```
add_filter('ppcp_create_order_request_body_data', static function (array $data): array {
    $data['application_context']['brand_name'] = 'New Brand Name';
    return $data;
});
```
Result:

<img width="714" alt="Screen Shot 2022-03-16 at 15 58 19" src="https://user-images.githubusercontent.com/11319597/158586603-678e148b-938e-4fa6-981d-4aad8e2dbdb1.png">

