## Accessing a Product
When the consumer taps on a **Product**, call `getProductDetails` to fetch the product's information tree. At this point, the user can either add the product to their cart, tap **"Buy now"**, or press **"Back"** to return to the **Category** view.

```swift
let sampleMerchantID = "12"
let sampleCategoryID: Int = 70
let sampleProductID = "6"
let sampleProduct = Product(id: sampleProductID)

rezolveSession?.productManager.getProductDetails(merchantId: sampleMerchantID, categoryId: sampleCategoryID, product: sampleProduct) { (result: Result<Product, RezolveError>) in
    switch result {
    case .success(let product):
        {
            print(product.id)
            print(product.merchantId)
            print(product.title)
            print(product.subtitle)
            print(product.price)
            print(product.description)

            product.images.forEach {
                print($0)
            }

            product.options.forEach { option in
                print(option.label)
                print(option.code)
                print(option.extraInfo)

                option.values.forEach { optionValue in
                    print(optionValue.value)
                    print(optionValue.label)
                }
            }

            product.optionAvailable.forEach {
                $0.combination.forEach { variant in
                    print(variant.code)
                    print(variant.value)
                    print(variant.id)
                }
            }

            product.customOptions.forEach {
                print($0.isRequire)
                print($0.optionId)
                print($0.sortOrder)
                print($0.title)
                print($0.optionType)

                $0.values.forEach { value in
                    print(value.sortOrder)
                    print(value.title)
                    print(valueId)
                }

                $0.valuesId.forEach { valueId in
                    print(valueId)
                }

                print($0.value)
            }

            print(product.productPlacement)
        }

    case .failure(let error):
        // Error handling
    }
})
```