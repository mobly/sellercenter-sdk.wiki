# SellerCenter SDK

Welcome to the SellerCenter SDK repository.

## Sample Requests

Here you can check sample requests for the different API scopes.

### Product

* [Image](Product/Image) - Performs upload of product images
* [Inventory](Product/Inventory) - Performs inventory (stock) updates
* [Price](Product/Price) - Performs price updates, including rebates
* [ProductCreate](Product/ProductCreate) - Performs product insertions
* [ProductRemove](Product/ProductRemove) - Performs product removals
* [ProductUpdate](Product/ProductUpdate) - Performs product updates

### Feed

* [FeedList](Feed/FeedList) - Performs listing of all feeds
* [FeedOffsetList](Feed/FeedOffsetList) - Performs paged listing of feeds
* [FeedCount](Feed/FeedCount) - Retrieves counters for the existing feeds
* [FeedStatus](Feed/FeedStatus) - Retrieves detailed information about a given feed
* [FeedCancel](Feed/FeedCancel) - Cancels a queued feed

## Contributing

Follow [PSR1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md) and [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) rules, add the comments where needed, and provide sample explanation in the commit message.

Write unit tests for new features and grant that all tests passes before submiting a pull-request.

* To run unit tests just run `make test`
* To generate code coverage report run `make` and then `make coverage-show`

Before creating a pull request, squash your commits into a single commit.