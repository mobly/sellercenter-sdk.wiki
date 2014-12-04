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

$product = new \SellerCenter\SDK\Product\Product();
$product->setSellerSku('ABC123MOB');
$product->setQuantity(500);

try {
    header('Content-Type: application/xml');
    echo $client->inventory($product);
} catch (\SellerCenter\SDK\Common\Exception\SdkException $e) {
    header('Content-Type: text/plain');
    echo $e->getTraceAsString();
}
```

## Serialized request ##

```
#!xml

<Request>
    <Product>
        <SellerSku>ABC123MOB</SellerSku>
        <Quantity>500</Quantity>
    </Product>
</Request>
```