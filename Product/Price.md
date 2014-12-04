# Sample request #


```
#!php

<?php

require_once 'vendor/autoload.php';

$config = [
    'store' => 'mobly',
    'environment' => 'staging',
    'service' => 'product'
];
$factory = new \SellerCenter\SDK\Common\ClientFactory();
/* @var SellerCenter\SDK\Product\ProductClient $client */
$client = $factory->create($config);

$price = new \SellerCenter\SDK\Product\Price();
$price->setSellerSku('ABC123MOB');
$price->setPrice(123.99);
$price->setSalePrice(99.99);
$price->setSaleStartDate(new DateTime());
$endDate = new DateTime();
$endDate->add(DateInterval::createFromDateString('30 days'));
$price->setSaleEndDate($endDate);

try {
    header('Content-Type: application/xml');
    echo $client->price($price);
} catch (\SellerCenter\SDK\Common\Exception\SdkException $e) {
    header('Content-Type: text/plain');
    echo $e->getTraceAsString();
}
```

## Serialized request ##


```
#!xml

<Request>
    <Price>
        <SellerSku>ABC123MOB</SellerSku>
        <Price>123.99</Price>
        <SalePrice>99.99</SalePrice>
        <SaleFromDate>2014-12-04T10:44:48-0200</SaleFromDate>
        <SaleToDate>2015-01-03T10:44:48-0200</SaleToDate>
    </Price>
</Request>
```