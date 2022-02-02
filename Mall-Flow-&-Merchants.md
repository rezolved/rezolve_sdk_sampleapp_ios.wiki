A consumer can enter the **Mall** by clicking on a related navigation option within the mobile app. The Mall showcases active merchants in an attractive layout that is conducive to casual browsing and subsequent purchasing.

Once a **Merchant** is selected, the consumer shifts into **Product/Category** browsing mode. Once a product has been selected, purchasing follows one of the previous examples of **Instant Buy Flow** or **Cart Buy Flow**.

## Get list of Merchants in the Mall
All SDK related **Managers** like `merchantManager` are already initialised for the developer. In order to get a list of **Merchants**, proceed by calling `getMerchants`, providing an implementation of `result` as a parameter. This will return an array of `Merchant` objects. Parse each `Merchant` object separately to get the `id`, `name`, `tagline`, `banner`, `logo`, and all other parameters that are useful in your implementation.

```swift
rezolveSession?.merchantManager.getMerchants { (result: Result<[Merchant], RezolveError>) in
    switch result {
    case .success(let merchants):
        {
            merchants.forEach {
                // Basic information
                let id = $0.id
                let name = $0.name
                let tagline = $0.tagline
                let contactInformation = $0.contactInformation
                let termsAndConditions = $0.termsAndConditions

                // Assets
                let banner = $0.banner
                let logo = $0.logo
                let bannerThumbs = $0.bannerThumbs
                let logoThumbs = $0.logoThumbs
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```

## Get list of Merchant's top-level Categories
Display your subcategories and products as returned by the `getRootCategoryForMerchantWith` call. For subsequent navigation in categories, use `getPaginatedCategoriesAndProducts`.

```swift
let sampleMerchantId = "12"

rezolveSession?.productManager.getRootCategoryForMerchantWith(id: sampleMerchantId) { (result: Result<Category, RezolveError>) in
    switch result {
    case .success(let category):
        {
            // Basic information
            let id = category.id
            let parentId = category.parentId
            let name = category.name
            let hasCategories = category.hasCategories
            let hasProducts = category.hasProducts

            // Assets
            let image = category.image
            let imageThumbs = category.imageThumbs

            // Get subcategories, if any
            if hasCategories {
                category.categories.forEach { subCategory in
                    print(subCategory.id)
                    print(subCategory.parentId)
                    print(subCategory.name)

                    // ...
                }
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```

## Accessing a Subcategory
As the consumer navigates the down the category tree, call `getPaginatedCategoriesAndProducts` to pull a paginated list of subcategories and products for that category.
```swift
let sampleMerchantId = "12"
let sampleCategoryId: Int = 70

let pageNavigationFilters = PageNavigationFilter(
    productsFilter: PageNavigation(count: 100, pageIndex: 1, sortBy: "product", sort: .ascending),
    categoryFilter: PageNavigation(count: 100, pageIndex: 1, sortBy: "category", sort: .ascending)
)

rezolveSession?.productManager.getPaginatedCategoriesAndProducts(merchantId: sampleMerchantId, categoryId: sampleCategoryId, pageNavigationFilters: pageNavigationFilters) { (result: <Category, RezolveError>) in
    switch result {
    case .success(let category):
        {
            // Basic information
            let id = category.id
            let parentId = category.parentId
            let name = category.name
            let hasCategories = category.hasCategories
            let hasProducts = category.hasProducts

            // Assets
            let image = category.image
            let imageThumbs = category.imageThumbs

            // Get subcategories, if any
            if hasCategories {
                category.categories.forEach { subCategory in
                    print(subCategory.id)
                    print(subCategory.parentId)
                    print(subCategory.name)

                    // ...
                }
            }

            // Get display products, if any
            if hasProducts {
                category.products.forEach { displayProduct in
                    print(displayProduct.id)
                    print(displayProduct.name)
                    print(displayProduct.price)

                    // ...
                }
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```