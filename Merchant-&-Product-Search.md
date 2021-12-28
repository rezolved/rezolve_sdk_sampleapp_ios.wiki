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
    case .success(let result):
        {
            // Current state
            print(result.page)
            print(result.total)
            print(result.merchants)

            result.merchants.forEach {
                // Base information
                print($0.id)
                print($0.priority)
                print($0.name)
                print($0.tagline)
                print($0.distance)

                // Assets
                print($0.banner)
                print($0.bannerThumbs)
                print($0.logo)
                print($0.logoThumbs)

                // Extra information
                print($0.contactInformation?.email)
                print($0.contactInformation?.name)
                print($0.contactInformation?.phone)

                // List of Stores
                if let stores = $0.stores {
                    stores.forEach {
                        print($0.id)
                        print($0.name)
                        print($0.location)
                    }
                }

                // List of Terms & Conditions
                $0.termsAndConditions.forEach {
                    print($0.id)
                    print($0.storeId)
                    print($0.name)
                    print($0.content)
                    print($0.checkboxText)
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
    case .success(let result):
        {
            // Current state
            print(result.page)
            print(result.total)
            print(result.products)

            result.products.forEach {
                // Base information
                print($0.id)
                print($0.merchantId)
                print($0.merchantName)
                print($0.categoryId)
                print($0.categoryName)
                print($0.price)
                print($0.isAct)
                print($0.isVirtual)
                print($0.hasRequiredOptions)

                // Assets
                print($0.image)
                print($0.thumbs)
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```