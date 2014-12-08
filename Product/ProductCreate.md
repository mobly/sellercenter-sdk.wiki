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
$product->setParentSku('XYZ999MOB');
$product->setStatus('active');
$product->setName('Product New Name');
$product->setVariation('ABC123MOB-5656');
$product->setPrimaryCategory(123);
$product->setCategories('123, 432, 765');
$product->setDescription('Here we send the big description of the product');
$product->setBrand('Correct Brand Name');
$product->setPrice(123.99);
$product->setSalePrice(99.99);
$product->setSaleStartDate(new DateTime());
$endDate = new DateTime();
$endDate->add(DateInterval::createFromDateString('30 days'));
$product->setSaleEndDate($endDate);
$product->setTaxClass('default');
$product->setShipmentType('dropshipping');
$product->setProductId('789000042781');
$product->setCondition('new');
$product->setProductData(new \SellerCenter\SDK\Product\AttributeCollection());
$product->getProductData()->add(new \SellerCenter\SDK\Product\Attribute('attribute_one', 'first_value'));
$product->getProductData()->add(new \SellerCenter\SDK\Product\Attribute('attribute_two', 'second_value'));
$product->getProductData()->add(new \SellerCenter\SDK\Product\Attribute('attribute_third', 'third_value'));
$product->setQuantity(500);

try {
    header('Content-Type: application/xml');
    echo $client->productCreate($product);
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
        <ParentSku>XYZ999MOB</ParentSku>
        <Status>active</Status>
        <Name>Product New Name</Name>
        <Variation>ABC123MOB-5656</Variation>
        <PrimaryCategory>123</PrimaryCategory>
        <Categories>123, 432, 765</Categories>
        <Description>Here we send the big description of the product</Description>
        <Brand>Correct Brand Name</Brand>
        <Price>123.99</Price>
        <SalePrice>99.99</SalePrice>
        <SaleFromDate>2014-12-04T11:18:25-0200</SaleFromDate>
        <SaleToDate>2015-01-03T11:18:25-0200</SaleToDate>
        <TaxClass>default</TaxClass>
        <ShipmentType>dropshipping</ShipmentType>
        <ProductId>789000042781</ProductId>
        <Condition>new</Condition>
        <ProductData>
            <attribute_one>first_value</attribute_one>
            <attribute_two>second_value</attribute_two>
            <attribute_third>third_value</attribute_third>
        </ProductData>
        <Quantity>500</Quantity>
    </Product>
</Request>
```