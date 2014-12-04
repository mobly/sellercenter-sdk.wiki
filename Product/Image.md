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

$image = new \SellerCenter\SDK\Product\ProductImage();
$image->setSellerSku('ABC123MOB');
$image->setImages(new \SellerCenter\SDK\Product\ImageUriCollection());
$image->getImages()->add(new \SellerCenter\SDK\Product\ImageUri('http://www.mobly.com.br/prod-1.jpg'));
$image->getImages()->add(new \SellerCenter\SDK\Product\ImageUri('http://www.mobly.com.br/prod-2.jpg'));
$image->getImages()->add(new \SellerCenter\SDK\Product\ImageUri('http://www.mobly.com.br/prod-3.jpg'));

try {
    header('Content-Type: application/xml');
    echo $client->image($image);
} catch (\SellerCenter\SDK\Common\Exception\SdkException $e) {
    header('Content-Type: text/plain');
    echo $e->getTraceAsString();
}
```

## Serialized request ##

```
#!xml

<Request>
    <ProductImage>
        <SellerSku>ABC123MOB</SellerSku>
        <Images>
            <Image>http://www.mobly.com.br/prod-1.jpg</Image>
            <Image>http://www.mobly.com.br/prod-2.jpg</Image>
            <Image>http://www.mobly.com.br/prod-3.jpg</Image>
        </Images>
    </ProductImage>
</Request>
```