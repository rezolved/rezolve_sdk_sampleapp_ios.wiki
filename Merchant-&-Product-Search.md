Search is available to aid in the presentation and usability of large malls and/or large product catalogs. You can search for **Merchants**, or for **Products**.

## Merchant Search
Merchant search offers the following features:

- List all Merchants sorted by **Distance**.
- Lookup by Merchant name, and sort results by **Distance**.
- Order results **Ascending** or **Descending**.

> :information_source: In order to get Merchants sorted by **Distance**, each Merchant in your ecosystem must configure at least one "Store" in the **Merchant Portal**, supplying longitude and latitude.

Search for a merchant requires the following parameters:
- [x] **Query string** - *Optional*. Leave it blank to get all **Merchants**. If more than one term is supplied, terms are matched on an AND basis.
- [x] **Order By** - Should merchants be sorted by `.location`.
- [x] **Order** - `.ascending` or `.descending`.
- [x] **Location** - *Optional*. The `latitude` and `longitude` of the consumer phone. Merchant list cannot be sorted by distance without this parameter.
- [x] **Offset** - For pagination, offset is the number of pages of results to skip. Setting this to zero gets the first page of results.
- [x] **Limit** - For pagination, the number of results to return per page.

```swift
let searchData = MerchantSearchData(
    query: nil,
    orderBy: .location,
    order: .ascending,
    deviceInfo: DeviceInfo.current,
    location: RezolveLocation(longitude: -73.9502622, latitude: 40.6726499)
)
let pageOffset: Int = 1
let pageLimit: Int = 50
```

Now we are ready to combine our desired **Query** structure along with the actual API request:

```swift
rezolveSession?.merchantManager.searchForMerchants(using: searchData, page: pageOffset, limit: pageLimit) { (result: Result<MerchantSearchResult, RezolveError>) in
    switch result {
    case .success(let merchantSearchResult):
        {
            // Current state
            let page = merchantSearchResult.page
            let total = merchantSearchResult.total
            let merchants = merchantSearchResult.merchants

            for merchant in merchants {
                // Base information
                let id = merchant.id
                let priority = merchant.priority
                let name = merchant.name
                let tagLine = merchant.tagline
                let distance = merchant.distance

                // Assets
                let banner = merchant.banner
                let bannerThumbs = merchant.bannerThumbs
                let logo = merchant.logo
                let logoThumbs = merchant.logoThumbs

                // Extra information
                let info = merchant.contactInformation
                let infoEmail = info?.email
                let infoName = info?.name
                let infoPhone = info?.phone

                // List of Stores
                if let stores = merchant.stores {
                    for store in stores {
                        let id = store.id
                        let name = store.name
                        let location = store.location
                    }
                }

                // List of Terms & Conditions
                let termsAndConditions = merchant.termsAndConditions

                for item in termsAndConditions {
                    let id = item.id
                    let storeId = item.storeId
                    let name = item.name
                    let content = item.content
                    let checkboxText = item.checkboxText
                }
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```

## Product Search
Product search offers the following features:

- Search **Products** across all **Merchants** in your ecosystem
- Search the **Products** of a single **Merchant** (by specifying a Merchant ID)
- Sort results by search SCORE or PRICE
- Order results **Ascending** or **Descending**.

To search for products you must supply the following parameters:
- [x]  **Query string** - *Optional*. Leave it blank to get all **Products**. If more than one term is supplied, terms are matched on an AND basis.
- [x] **Merchant ID** - *Optional*. If supplied, restricts **Product** search to the specified Merchant.
- [x] **Product Type** - Can be `.products`, `.acts`, or `.all`.
- [x] **Order By** - Should products be sorted by `.price`.
- [x] **Order** - `.ascending` or `.descending`.
- [x] **Location** - *Optional*. The `latitude` and `longitude` of the consumer phone.
- [x] **Offset** - For pagination, offset is the number of pages to skip. Setting this to zero gets the first page of results.
- [x] **Limit** - For pagination, the number of results to return per page.

```swift
let searchData = ProductSearchData(
    query: "book",
    merchantId: "123",
    orderBy: .price,
    order: .descending,
    location: RezolveLocation(longitude: -73.9502622, latitude: 40.6726499),
    includeInResults: .products,
    deviceInfo: DeviceInfo.current
)
let pageOffset: Int = 1
let pageLimit: Int = 50
```

Now we are ready to combine our desired **Query** structure along with the actual API request:

```swift
rezolveSession?.productManager.searchForProducts(using: searchData, page: pageOffset, limit: pageLimit, completionHandler: { (result: Result<ProductSearchResult, RezolveError>) in
    switch result {
    case .success(let productSearchResult):
        {
            // Current state
            let page = productSearchResult.page
            let total = productSearchResult.total
            let products = productSearchResult.products

            for product in products {
                // Base information
                let id = product.id
                let merchantId = product.merchantId
                let merchantName = product.merchantName
                let categoryId = product.categoryId
                let categoryName = product.categoryName
                let price = product.price
                let isAct = product.isAct
                let isVirtual = product.isVirtual
                let hasRequiredOptions = product.hasRequiredOptions

                // Assets
                let image = product.image
                let imageThumbs = product.thumbs
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```