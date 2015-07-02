# SellerCenter SDK

Welcome to the SellerCenter SDK repository.

## Sample Requests

Here you can check sample requests for the different API scopes.

### Product

* [Search](Product-GetProducts) - Returns a list of all products
* [Image](Product-Image) - Performs upload of product images
* [ProductCreate](Product-ProductCreate) - Performs product insertions
* [ProductRemove](Product-ProductRemove) - Performs product removals
* [ProductUpdate](Product-ProductUpdate) - Performs product updates
* [GetBrands (currently not available on SDK)](Product-GetBrands) - Returns a list of all product brands
* [GetCategoryTree (currently not available on SDK)](Product-GetCategoryTree) - Returns a list of all product categories

### Feed

* [FeedList](Feed-FeedList) - Performs listing of all feeds
* [FeedOffsetList](Feed-FeedOffsetList) - Performs paged listing of feeds
* [FeedCount](Feed-FeedCount) - Retrieves counters for the existing feeds
* [FeedStatus](Feed-FeedStatus) - Retrieves detailed information about a given feed
* [FeedCancel](Feed-FeedCancel) - Cancels a queued feed

### Order

* [GetOrders](Order-GetOrders) - Returns a list of orders created or updated during a time period
* [GetOrder](Order-GetOrder) - Returns an order using SellerCenter's field **OrderId**
* [GetOrderItems](Order-GetOrderItems) - Returns order items based on the OrderId
* [GetOrderItems](Order-GetMultipleOrderItems) - Returns multiple order items based on the OrderId
* [SetStatusToCanceled](Order-SetStatusToCanceled) - Informs SellerCenter that an item with id **OrderItemId** has been canceled
* [SetStatusToReadyToShip](Order-SetStatusToReadyToShip) - Informs SellerCenter that the item is ready to ship
* [SetStatusToShipped](Order-SetStatusToShipped) - Informs SellerCenter that an item with id **OrderItemId** has been shipped
* [SetStatusToFailedDelivery](Order-SetStatusToFailedDelivery) - informs SellerCenter that an item with identification **OrderItemId** has failed
* [SetStatusToDelivered](Order-SetStatusToDelivered) - Informs SellerCenter that an item with identification **OrderItemId** has been delivered
* [GetFailureReasons](Order-GetFailureReasons) - Returns reasons for *SetToCanceled* and *SetToFailedDelivery* calls
* [GetShipmentProviders](Order-GetShipmentProviders) - Returns all active shipping providers

## Contributing

Follow [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) rules, add the comments where needed, and provide sample explanation in the commit message.

Write unit tests for new features and grant that all tests passes before submiting a pull-request.

* To run unit tests just run `make test` or `vendor/bin/phpunit` from root directory
* To generate code coverage report run `make coverage` (and if you are using Mac OS run `make coverage-show` to open report in your browser)

Preferably before creating a pull request squash your commits into a single commit.
