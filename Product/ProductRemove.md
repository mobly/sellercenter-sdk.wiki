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

$collection = new \SellerCenter\SDK\Product\ProductCollection();

$product1 = new \SellerCenter\SDK\Product\Product();
$product1->setSellerSku('ABC123MOB');
$collection->add($product1);

$product2 = new \SellerCenter\SDK\Product\Product();
$product2->setSellerSku('ABC456MOB');
$collection->add($product2);

$product3 = new \SellerCenter\SDK\Product\Product();
$product3->setSellerSku('ABC789MOB');
$collection->add($product3);

try {
    header('Content-Type: application/xml');
    echo $client->productRemove($collection);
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
    </Product>
    <Product>
        <SellerSku>ABC456MOB</SellerSku>
    </Product>
    <Product>
        <SellerSku>ABC789MOB</SellerSku>
    </Product>
</Request>
```