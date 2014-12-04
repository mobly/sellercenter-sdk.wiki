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
$product1->setName('Product New Name');
$product1->setBrand('Correct Brand Name');
$product1->setQuantity(500);

$product2 = new \SellerCenter\SDK\Product\Product();
$product2->setSellerSku('ABC456MOB');
$product2->setName('New Product-2 Name');

$collection->add($product1);
$collection->add($product2);

try {
    header('Content-Type: application/xml');
    echo $client->productUpdate($collection);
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
        <Name>Product New Name</Name>
        <Brand>Correct Brand Name</Brand>
        <Quantity>500</Quantity>
    </Product>
    <Product>
        <SellerSku>ABC456MOB</SellerSku>
        <Name>New Product-2 Name</Name>
    </Product>
</Request>
```