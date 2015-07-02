# Product / ProductCreate

## Sample request


```php
$config = [
    'store' => 'mobly',
    'environment' => 'staging',
];

/* @var SellerCenter\SDK\Product\ProductClient $client */
$client = \SellerCenter\SDK\Sdk::getProduct($config);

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
$product->getProductData()->add(new \SellerCenter\SDK\Product\Attribute('AttributeOne', 'first value'));
$product->getProductData()->add(new \SellerCenter\SDK\Product\Attribute('AttributeTwo', 'second value'));
$product->getProductData()->add(new \SellerCenter\SDK\Product\Attribute('AttributeThird', 'third value'));
$product->setQuantity(500);

try {
    $result = $client->productCreate($product);
} catch (\SellerCenter\SDK\Common\Exception\SdkException $e) {
    header('Content-Type: text/plain');
    echo $e->getTraceAsString();
}
```

## Serialized request


```xml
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
        <SaleStartDate>2014-12-04T11:18:25-0200</SaleStartDate>
        <SaleEndDate>2015-01-03T11:18:25-0200</SaleEndDate>
        <TaxClass>default</TaxClass>
        <ShipmentType>dropshipping</ShipmentType>
        <ProductId>789000042781</ProductId>
        <Condition>new</Condition>
        <ProductData>
            <AttributeOne>first value</AttributeOne>
            <AttributeTwo>second value</AttributeTwo>
            <AttributeThird>third value</AttributeThird>
        </ProductData>
        <Quantity>500</Quantity>
    </Product>
</Request>
```
